# Implementation Plan: goog-partner-solution Label on GCP LB Resources

**Date:** 2026-08-27
**Jira:** GCP-916
**Related PRs:** hypershift#9267 (CEL relaxation for `goog-partner-solution`)
**Related design:** `gcp-916-goog-partner-solution-label-design.md`

---

## Background

Google mandates the `goog-partner-solution` label on all OpenShift-related GCP resources for
Marketplace attribution tracking. PR #9267 already relaxed the CEL validation to allow this key
in `HostedCluster.spec.platform.gcp.resourceLabels`. The label already flows to VMs and disks
via CAPG `AdditionalLabels`.

This plan covers the remaining gap: **load balancer resources** created for each hosted cluster.

---

## Resources Inventory

There are two distinct GCP projects where LB resources are created, managed by two different
cloud controller managers.

### A — Management cluster project (GKE's own CCM)

These are created when HyperShift reconciles `Service{type: LoadBalancer}` objects in the
HCP namespace (e.g. `clusters-greg-12-greg-12`) on the management cluster. GKE's proprietary
CCM picks them up.

Observed resources for `greg-12`:

| GCP Resource | Name | Labelable |
|---|---|---|
| ForwardingRule (External) | `a72c1c6ab04a54914b192fd0f319037f` | ✓ |
| ForwardingRule (Internal) | `k8s2-tcp-qm7llzcs-...-private-rout-bdk9ldt5` | ✓ |
| BackendService (External) | `k8s2-qm7llzcs-...-router-vak2dwu7` | ✓ |
| BackendService (Internal) | `k8s2-qm7llzcs-...-private-router-bdk9ldt5` | ✓ |
| NEG (3 zones each) | `k8s2-qm7llzcs-...-*` | ✓ (separate API) |
| Firewall rules | `k8s2-qm7llzcs-...-*` | ✗ (tags only, no labels) |

The GCP resource names are written back by GKE's CCM as Service annotations:
- `service.kubernetes.io/backend-service` → backend service name
- `service.kubernetes.io/firewall-rule` → firewall rule name
- `cloud.google.com/neg-status` → NEG names per zone

The forwarding rule name is not annotated back by GKE's CCM but can be listed via:
`gcloud compute forwarding-rules list --filter="backendService~<backend-service-name>"`.

**Labeling mechanism:** GKE's CCM is proprietary and does not expose a service annotation for
custom resource labels. Labels must be applied **directly via GCP Compute API** from a HyperShift
reconciler after GKE creates the resources.

### B — Customer project (openshift/cloud-provider-gcp CCM)

These are created when the `gcp-cloud-controller-manager` pod (running in the management cluster's
HCP namespace, watching the hosted cluster via kubeconfig) sees a `Service{type: LoadBalancer}`
in the hosted cluster.

| GCP Resource | Path | Labelable |
|---|---|---|
| ForwardingRule (External) | `gce_loadbalancer_external.go:1099` | ✓ |
| ForwardingRule (Internal) | `gce_loadbalancer_internal.go:189` | ✓ |
| BackendService (Internal) | `gce_loadbalancer_internal.go:850` | ✓ |
| TargetPool (External legacy) | `gce_loadbalancer_external.go:655` | ✗ (GCP API does not support labels on TargetPool) |
| NEG | N/A | **Not created** — `openshift/cloud-provider-gcp` uses instance groups (ILB) and target pools (external LB), not NEGs. Verified: `gcloud compute network-endpoint-groups list --project=<customer-project>` returns empty. |

**Labeling mechanism:** The CCM reads annotations from the `Service` object. A new annotation
is needed in `openshift/cloud-provider-gcp` to pass labels through to the GCP API structs.

---

## Existing Infrastructure to Reuse

Both pieces are already in place in HyperShift:

1. **`gcpResourceLabels(hcp)`** — `control-plane-operator/controllers/gcpprivateserviceconnect/psc_endpoint_controller.go:878`
   Converts `HCP.Spec.Platform.GCP.ResourceLabels []GCPResourceLabel` → `map[string]string`.
   Already used to label PSC Address and ForwardingRule resources. Move to a shared package
   (e.g. `support/gcp/labels.go`) so it can be reused here too.

2. **Management cluster GCP client** — `InitGCPComputeService()` in
   `hypershift-operator/controllers/platform/gcp/privateserviceconnect_controller.go:629`
   Uses ADC/workload identity for the management cluster's GCP project.

3. **Customer project GCP client** — `gcpClientBuilder` in
   `control-plane-operator/controllers/gcpprivateserviceconnect/psc_endpoint_controller.go`
   Uses the `cloud-controller-manager-creds` secret for the customer project.

4. **`goog-partner-solution` CEL exception** — already landed in PR #9267; no API changes needed.

---

## Implementation

### Part 1 — Customer project LBs (openshift/cloud-provider-gcp)

**Repo:** `openshift/cloud-provider-gcp`
**Branch:** new branch off `main`

#### 1a. New annotation — `providers/gce/gce_annotations.go`

```go
// ServiceAnnotationResourceLabels specifies GCP resource labels to apply to GCP resources
// (forwarding rules, backend services) created for this LoadBalancer.
// Format: comma-separated "key=value" pairs, e.g. "goog-partner-solution=foo,env=prod"
// Keys starting with "goog-" are accepted if allowed by the GCP project's org policy.
ServiceAnnotationResourceLabels = "cloud.google.com/load-balancer-resource-labels"

// GetLoadBalancerAnnotationResourceLabels parses the resource labels annotation into a map.
func GetLoadBalancerAnnotationResourceLabels(service *v1.Service) map[string]string {
    val, ok := service.Annotations[ServiceAnnotationResourceLabels]
    if !ok || val == "" {
        return nil
    }
    labels := map[string]string{}
    for _, pair := range strings.Split(val, ",") {
        parts := strings.SplitN(strings.TrimSpace(pair), "=", 2)
        if len(parts) == 2 {
            labels[parts[0]] = parts[1]
        }
    }
    return labels
}
```

#### 1b. Wire into ILBOptions — `providers/gce/gce_annotations.go`

```go
type ILBOptions struct {
    AllowGlobalAccess bool
    SubnetName        string
    ResourceLabels    map[string]string  // new
}

func getILBOptions(svc *v1.Service) ILBOptions {
    return ILBOptions{
        AllowGlobalAccess: GetLoadBalancerAnnotationAllowGlobalAccess(svc),
        SubnetName:        GetLoadBalancerAnnotationSubnet(svc),
        ResourceLabels:    GetLoadBalancerAnnotationResourceLabels(svc),
    }
}
```

#### 1c. Apply labels on ForwardingRule (Internal LB) — `gce_loadbalancer_internal.go:189`

```go
newFwdRule := &compute.ForwardingRule{
    // ... existing fields ...
    Labels: options.ResourceLabels,  // new
}
```

#### 1d. Apply labels on BackendService (Internal LB) — `gce_loadbalancer_internal.go:850`

```go
expectedBS := &compute.BackendService{
    // ... existing fields ...
    Labels: GetLoadBalancerAnnotationResourceLabels(svc),  // new
}
```

#### 1e. Apply labels on ForwardingRule (External LB) — `gce_loadbalancer_external.go:1099`

```go
rule := &compute.ForwardingRule{
    // ... existing fields ...
    Labels: GetLoadBalancerAnnotationResourceLabels(svc),  // new
}
```

#### 1f. Handle label updates (existing resources)

GCP label updates require a `SetLabels` call with a label fingerprint (not a PATCH). The CCM
reconciler must detect label drift and call `SetLabels` separately from resource creation.
Check whether `backendSvcEqual()` and the forwarding rule equality check already cover `Labels`
— if not, add label comparison and a `SetLabels` call in the update path.

---

### Part 2 — Customer project LBs, HyperShift side

Labels need to reach LB services in the hosted cluster so the CCM can read the annotation.

#### 2a. Inject annotation on user-created LB services — mutating webhook

Pattern: `contrib/aws-tag-lb-service-webhook/` — a webhook deployed into the **hosted cluster**
that mutates any `Service{type: LoadBalancer}` on admission to add:

```
cloud.google.com/load-balancer-resource-labels: goog-partner-solution=<value>,...
```

The webhook is a Deployment in the hosted cluster's control plane namespace (or a DaemonSet
in the data plane). Its label map is injected at deploy time as a ConfigMap or env var populated
from `HCP.Spec.Platform.GCP.ResourceLabels`.

This webhook is deployed and managed by HCCO (`hostedclusterconfigoperator`) for GCP clusters,
similar to how the `aws-tag-lb-service-webhook` is deployed.

**Gap:** `aws-tag-lb-service-webhook` is not deployed via HCCO today — it is a standalone
component. A GCP equivalent would need a new HCCO reconciler or a new standalone deployment.
This needs design discussion: should it be a webhook in the hosted cluster, or should HyperShift's
CCM pod itself be extended to set labels without needing the annotation?

---

### Part 3 — Management cluster project LBs

These LB resources are owned by GKE's CCM in the management cluster's GCP project. GKE's CCM
cannot be modified. Labels must be applied by a new HyperShift reconciler that directly calls
the GCP Compute API.

#### 3a. Where labels are applied — Services to watch

HyperShift creates two `Service{type: LoadBalancer}` objects in the HCP namespace:

| Service | File | GKE annotation |
|---|---|---|
| `router` (external) | `control-plane-operator/controllers/hostedcontrolplane/ingress/router.go:76` | — |
| `private-router` (internal) | `control-plane-operator/controllers/hostedcontrolplane/ingress/router.go:51` | `networking.gke.io/load-balancer-type: Internal` |

(The KAS service uses `NodePort` for GCP today — verify `kas/service.go`; if it ever uses
`LoadBalancer` on GCP, it would be a third touch point.)

#### 3b. New reconciler in CPO: `gce_lb_labels_controller.go`

Location: `control-plane-operator/controllers/hostedcontrolplane/` (or a new `gcplb/` package)

Logic:
1. Triggered by the HCP reconcile loop (GCP platform only)
2. For each LB Service in the HCP namespace that has a `service.kubernetes.io/backend-service`
   annotation (written by GKE's CCM when the resource is ready):
   a. Read the backend service name from the annotation
   b. Read the forwarding rule by listing rules filtered by backend service
   c. For each resource, compare existing labels with `gcpResourceLabels(hcp)`
   d. If drift is detected, call `SetLabels` (with fingerprint) on the resource
3. The management cluster GCP client (`InitGCPComputeService()`) is used — it has access to
   the management cluster's GCP project via workload identity/ADC
4. NEG labeling: read NEG names from `cloud.google.com/neg-status` annotation and call
   `compute.NetworkEndpointGroups.SetLabels` for each

#### 3c. Required GCP API permissions for the CPO service account

The CPO's GCP identity (management cluster workload identity) needs:
- `compute.forwardingRules.setLabels` on the management cluster project
- `compute.backendServices.setLabels` on the management cluster project
- `compute.networkEndpointGroups.setLabels` on the management cluster project

These are narrower than `compute.admin` and should be granted via a custom role.

---

## Gaps and Open Questions

| # | Gap | Status |
|---|---|---|
| 1 | **GKE annotation for labels:** GKE's CCM may have a proprietary annotation (e.g. `cloud.google.com/load-balancer-resource-labels`) that applies labels at creation time without needing a separate reconciler. This should be tested first — if it exists and works, Part 3b is not needed. | **Resolved — not supported.** Confirmed via https://docs.cloud.google.com/kubernetes-engine/docs/concepts/service-load-balancer-parameters (2026-08-27): GKE's CCM exposes no annotation for custom GCP resource labels on LB resources. Part 3b (CPO `SetLabels` reconciler) is therefore required. |
| 2 | **Webhook vs CCM extension for customer project:** The webhook approach (Part 2a) injects the annotation on user-created services but adds operational complexity. An alternative is to extend the CCM pod to read labels directly from a mounted ConfigMap (populated from HCP spec) without needing a Service annotation at all. This avoids the webhook but requires a CCM change beyond annotation support. | **Design decision needed** |
| 3 | **Label update path in cloud-provider-gcp:** Creating resources with labels is straightforward. Updating labels on existing resources requires a `SetLabels` call with a GCP label fingerprint. The CCM reconciler's equality checks need to cover labels and trigger updates. | **Must be implemented in Part 1f** |
| 4 | **KAS service on GCP:** Confirm whether `kas/service.go` ever creates a `LoadBalancer` service on GCP. If so, it is a third HyperShift touch point for the management cluster reconciler. | **Verify** |
| 5 | **NEG labeling (management cluster only):** NEGs exist only in the management cluster project (6 NEGs: 2 services × 3 zones), not in the customer project. Confirmed by listing NEGs in `gbarabas-test` (empty) vs management cluster project (6 NEGs found). NEG names are readable from `cloud.google.com/neg-status` annotation. They support labels via `compute.networkEndpointGroups.setLabels`. Decide if NEG labeling is in scope for Part 3b. | **Scope decision** |
| 6 | **Firewall rules:** Cannot be labeled (GCP API uses tags, not labels). Explicitly out of scope. | **Confirmed out of scope** |
| 7 | **TargetPool:** External LB legacy path creates a TargetPool which does not support labels. Clusters using the legacy external LB (without `cloud.google.com/l4-rbs: enabled`) cannot have labeled TargetPools. | **Confirmed limitation** |
| 8 | **CPO GCP identity permissions:** The CPO's workload identity on the management cluster needs `setLabels` permissions on compute resources. This is an infrastructure/IAM change that must be coordinated with the management cluster provisioning (Terraform). | **Needs infrastructure PR** |
| 9 | **Upstream-first requirement for CCM annotation (Part 1):** The annotation and label support in `openshift/cloud-provider-gcp` may need to go through `kubernetes/cloud-provider-gcp` upstream first before being pulled into the OpenShift fork. This affects annotation naming (see below), review timeline, and whether a downstream patch is needed while upstream review is in progress. | **Parked — needs upstream engagement** |

### Open question 9 detail — upstream-first approach

**Why it matters:**
- `kubernetes/cloud-provider-gcp` is the upstream repo; `openshift/cloud-provider-gcp` tracks it
- The CCM image in the OCP payload is built from the OpenShift fork, but changes should originate upstream to avoid long-lived downstream divergence
- Upstream maintainers are Google employees who will have opinions on annotation naming

**Annotation naming implications:**
- `networking.gke.io/` prefix would be **rejected** upstream — it implies GKE-specific functionality; `kubernetes/cloud-provider-gcp` is a generic GCP cloud provider
- `cloud.google.com/` is more likely to be accepted but upstream maintainers may have a different preference
- Worth searching `kubernetes/cloud-provider-gcp` issues/PRs for any prior art on resource label annotations before proposing a name

**Suggested approach:**
1. Search `kubernetes/cloud-provider-gcp` for existing issues or PRs on LB resource labels
2. Open an upstream issue to gauge maintainer appetite before writing code
3. Submit a PR to `kubernetes/cloud-provider-gcp` with the annotation support
4. Carry the patch in `openshift/cloud-provider-gcp` as a downstream-only cherry-pick while upstream review is in progress (standard OpenShift practice for slow upstream cycles)
5. Once upstream merges, drop the downstream patch and sync normally

---

## Recommended Sequencing

1. **Verify gap #1 first** — test whether GKE supports a label annotation on Services. If yes,
   Part 3 simplifies to just setting the annotation in `router.go`, same pattern as the existing
   `networking.gke.io/load-balancer-type` annotation.
2. **Upstream engagement (gap #9)** — search `kubernetes/cloud-provider-gcp` for prior art, open
   an issue, agree on annotation name before writing Part 1 code.
3. **Part 1** — submit to `kubernetes/cloud-provider-gcp`; carry as downstream patch in
   `openshift/cloud-provider-gcp` in parallel.
4. **Part 3b** — CPO reconciler for management cluster LBs (if gap #1 is not resolved by GKE annotation)
5. **Part 2a** — webhook or CCM extension for user-created services in hosted cluster
6. **IAM** — coordinate `setLabels` permission grant with infrastructure team (gap #8)
