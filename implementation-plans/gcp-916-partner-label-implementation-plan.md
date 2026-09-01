# Implementation Plan: GCP Partner Attribution Label on VMs and Disks

**Date:** 2026-08-06
**Jira:** GCP-916 (operator-created resources), GCP-917 (CLI-created resources)
**Label:** `goog-partner-solution: isol_psn_0014m00001h31bnqaq_openshift`

## Context

Google requires the `goog-partner-solution` partner attribution label on all OpenShift-related GCP resources for consumption tracking. The label must flow from the management cluster into `HostedCluster.spec.platform.gcp.resourceLabels`, then propagate through the HyperShift operator to CAPG and onto GCP resources (VMs, disks).

**Validated so far** (on `greg-cluster` in `gbarabas-test`):
- `resourceLabels` on HostedCluster CR propagates to `GCPMachineTemplate.spec.template.spec.additionalLabels` via the HyperShift operator
- CAPG applies `additionalLabels` to newly created VMs and disks (confirmed with third node after scale-up)
- Existing VMs/disks are NOT updated in-place (CAPI template model — new labels only apply on machine creation)
- The CLS Controller continuously reconciles the HostedCluster CR from its template, so manual edits to the CR get overwritten

**Blocker discovered:** The HyperShift CRD has a CEL validation rule that rejects label keys starting with `goog`:
```
api/hypershift/v1beta1/gcp.go:34
+kubebuilder:validation:XValidation:rule="!self.startsWith('goog')",message="Label keys starting with the reserved 'goog' prefix are not allowed"
```
This blocks `goog-partner-solution` at API server admission time, regardless of how the value is injected.

## Part 1: HyperShift API Change (openshift/hypershift)

### 1.1 Relax the CEL validation rule

**File:** `api/hypershift/v1beta1/gcp.go`, line 34

**Current:**
```go
// +kubebuilder:validation:XValidation:rule="!self.startsWith('goog')",message="Label keys starting with the reserved 'goog' prefix are not allowed"
```

**Change to:**
```go
// +kubebuilder:validation:XValidation:rule="!self.startsWith('goog') || self == 'goog-partner-solution'",message="Label keys starting with the reserved 'goog' prefix are not allowed (exception: 'goog-partner-solution')"
```

Update the comment above it (line 27) to explain the exception:
```go
// GCP reserves the 'goog' prefix for system labels, with the exception of
// 'goog-partner-solution' which Google requires for partner attribution tracking.
```

### 1.2 Add envtest CEL validation tests

**File:** `cmd/install/assets/crds/hypershift-operator/tests/hostedclusters.hypershift.openshift.io/techpreview.hostedclusters.gcp.testsuite.yaml`

Add test cases:

```yaml
- name: When GCP resourceLabels key starts with goog it should fail
  initial: |
    <valid HostedCluster base with:>
    resourceLabels:
      - key: googfoo
        value: bar
  expectedError: "Label keys starting with the reserved 'goog' prefix are not allowed"

- name: When GCP resourceLabels key is goog-partner-solution it should succeed
  initial: |
    <valid HostedCluster base with:>
    resourceLabels:
      - key: goog-partner-solution
        value: isol_psn_0014m00001h31bnqaq_openshift
  expectedError: ""
```

### 1.3 Regenerate CRDs

```bash
cd /Users/gbarabas/workspace/openshift/hypershift
make api
make verify
make test-envtest-ocp
```

### 1.4 Create PR

Follow HyperShift conventional commit format:
```
api: allow goog-partner-solution label key in GCP resourceLabels

Google requires the goog-partner-solution label for partner attribution
tracking on all OpenShift-related GCP resources. The existing CEL rule
blocks all keys with the 'goog' prefix. Add an exception for this
specific Google-mandated key.
```

## Part 2: Build and Deploy Custom HyperShift Image

### 2.1 Build the image

```bash
cd /Users/gbarabas/workspace/openshift/hypershift

# Build container image with custom tag
IMG=quay.io/gbarabas/hypershift:partner-label make docker-build

# Push to quay.io
IMG=quay.io/gbarabas/hypershift:partner-label make docker-push
```

Ensure the quay.io repository is public or the management cluster has pull credentials.

### 2.2 Deploy to dev-all-in-one via GitOps branch

On your GitOps branch (e.g., `dev-gbarabas`) in the `gcp-hcp-infra` fork:

**File:** `argocd/config/management-cluster/hypershift/template.yaml`, line 17

```yaml
    kustomize:
      images:
      - quay.io/hypershift/hypershift-operator=quay.io/gbarabas/hypershift:partner-label
```

Then render and push:
```bash
cd argocd && uv run scripts/render.py
git add . && git commit -m "Use custom hypershift with partner label support" && git push
```

ArgoCD will automatically sync the new image to the management cluster.

### 2.3 Verify the updated CRD is active

```bash
# Check the CRD has the updated validation rule
kubectl get crd hostedclusters.hypershift.openshift.io -o json | \
  jq '.spec.versions[].schema.openAPIV3Schema.properties.spec.properties.platform.properties.gcp.properties.resourceLabels.items.properties.key' | \
  grep -A2 "goog"
```

## Part 3: Inject the Label

Two approaches — try both to validate.

### 3A: Manual label injection (quick test)

Patch the HostedCluster CR directly:

```bash
kubectl patch hostedcluster greg-cluster \
  -n clusters-00dd8b65-b3e4-4c06-beb8-e43a16490ca7 \
  --type=merge \
  -p '{"spec":{"platform":{"gcp":{"resourceLabels":[{"key":"goog-partner-solution","value":"isol_psn_0014m00001h31bnqaq_openshift"}]}}}}'
```

**Note:** The CLS Controller will overwrite this on next reconciliation. This is only for quick validation. To make it persistent, use the MutatingAdmissionPolicy (3B) or update the CLS Controller template.

### 3B: MutatingAdmissionPolicy (persistent injection)

Apply to the management cluster:

```yaml
apiVersion: admissionregistration.k8s.io/v1beta1
kind: MutatingAdmissionPolicy
metadata:
  name: hostedcluster-gcp-partner-label
spec:
  failurePolicy: Ignore
  reinvocationPolicy: IfNeeded
  matchConstraints:
    resourceRules:
      - apiGroups:
          - "hypershift.openshift.io"
        apiVersions: ["*"]
        resources: ["hostedclusters"]
        operations: ["CREATE", "UPDATE"]
  matchConditions:
    - name: is-gcp-platform
      expression: >-
        has(object.spec.platform.gcp)
    - name: missing-partner-label
      expression: >-
        !has(object.spec.platform.gcp.resourceLabels)
        || !object.spec.platform.gcp.resourceLabels.exists(l, l.key == "goog-partner-solution")
  mutations:
    - patchType: JSONPatch
      jsonPatch:
        expression: >-
          !has(object.spec.platform.gcp.resourceLabels)
          ? [JSONPatch{op: "add", path: "/spec/platform/gcp/resourceLabels",
              value: [{"key": "goog-partner-solution", "value": "isol_psn_0014m00001h31bnqaq_openshift"}]}]
          : [JSONPatch{op: "add", path: "/spec/platform/gcp/resourceLabels/-",
              value: {"key": "goog-partner-solution", "value": "isol_psn_0014m00001h31bnqaq_openshift"}}]
---
apiVersion: admissionregistration.k8s.io/v1beta1
kind: MutatingAdmissionPolicyBinding
metadata:
  name: hostedcluster-gcp-partner-label
spec:
  policyName: hostedcluster-gcp-partner-label
```

This survives CLS Controller reconciliation — every UPDATE re-injects the label.

### 3C: CLS Controller template (alternative to 3B)

**File:** `cls-controller/deployments/helm-cls-hypershift-client/templates/controllerconfig.yaml` (~line 139)

Add to the GCP platform block:
```yaml
              resourceLabels:
                - key: goog-partner-solution
                  value: "isol_psn_0014m00001h31bnqaq_openshift"
```

This is a single-repo change in `cls-controller`. Simpler than the MutatingAdmissionPolicy but only covers clusters created/managed by the CLS Controller.

## Part 4: Verification Steps

### 4.1 Verify HostedCluster CR has the label

```bash
kubectl get hostedcluster greg-cluster \
  -n clusters-00dd8b65-b3e4-4c06-beb8-e43a16490ca7 \
  -o jsonpath='{.spec.platform.gcp.resourceLabels}'
# Expected: [{"key":"goog-partner-solution","value":"isol_psn_0014m00001h31bnqaq_openshift"}]
```

### 4.2 Verify GCPMachineTemplate has it in additionalLabels

```bash
kubectl get gcpmachinetemplate -n clusters-00dd8b65-b3e4-4c06-beb8-e43a16490ca7-greg-cluster \
  -o jsonpath='{range .items[*]}{.metadata.name}: {.spec.template.spec.additionalLabels}{"\n"}{end}'
# Expected: goog-partner-solution in the map
```

### 4.3 Verify new GCP VMs get the label

Scale the node pool to create a new VM, then check:
```bash
gcloud compute instances list --project=gbarabas-test --filter="name~greg-cluster" \
  --format="table(name,labels)"
```

New VMs should have `goog-partner-solution: isol_psn_0014m00001h31bnqaq_openshift`.

### 4.4 Verify new disks get the label

```bash
gcloud compute disks list --project=gbarabas-test --filter="name~greg-cluster" \
  --format="table(name,labels)"
```

### 4.5 Verify label persists after CLS Controller reconciliation

After applying via MutatingAdmissionPolicy, trigger a CLS Controller reconciliation (e.g., annotate the HostedCluster) and re-check:
```bash
kubectl annotate hostedcluster greg-cluster \
  -n clusters-00dd8b65-b3e4-4c06-beb8-e43a16490ca7 \
  test-trigger=$(date +%s) --overwrite

# Wait a few seconds, then verify label is still present
kubectl get hostedcluster greg-cluster \
  -n clusters-00dd8b65-b3e4-4c06-beb8-e43a16490ca7 \
  -o jsonpath='{.spec.platform.gcp.resourceLabels}'
```

## Out of Scope (tracked separately)

- **PSC forwarding rule and IP address** — need code changes in `psc_endpoint_controller.go` to read `ResourceLabels` (GCP-916)
- **CLI-created resources** (VPC, subnet, firewall) — need code changes in `create_infra.go` (GCP-917)
- **Existing VM/disk backfill** — existing VMs won't get the label without a rollout or manual `gcloud compute instances update --update-labels`
- **GCP Resource Manager Tags** (`red-hat-managed=true`) — separate tagging work (GCP-916)
- **Resources that cannot be labeled** — DNS zones, DNS records, Cloud NAT, WIF pool/provider, Cloud Router, service accounts, IAM bindings (documented in Jira comments on GCP-916/917)
