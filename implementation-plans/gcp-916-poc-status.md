# GCP-916 PoC Status

**Status:** PoC complete for all GCP load-balancer resources that expose a supported label API.

**Last validated:** 2026-09-03

## Objective

Apply the HostedCluster `spec.platform.gcp.resourceLabels` value, including
`goog-partner-solution`, to GCP load-balancer forwarding rules without removing existing labels.

## Validated paths

| Path | Result | Evidence |
|---|---|---|
| Customer-project, user-created `Service{type: LoadBalancer}` | Complete | KAS sidecar webhook adds the CCM annotation; the modified GCP CCM applies the label to forwarding rules. Validated previously on `greg-16` and `greg-17`. |
| Customer-project router/private-router Services | Complete | CPO adds the same annotation to router Services; CCM applies forwarding-rule labels. |
| Management-project router/private-router Services | Complete | HO reconciler directly labels the GKE CCM-created regional forwarding rules. |
| PSC address and forwarding rule | Complete | Existing PSC reconciliation applies the HCP labels. |

## Management-project live verification

Project: `dev-mgt-us-c1-gbarabas5cc2`  
Region: `us-central1`

The following GKE CCM-created forwarding rules were observed with:

```text
goog-partner-solution=isol_psn_0014m00001h31bnqaq_openshift
```

| Hosted cluster | Service | Forwarding rule |
|---|---|---|
| `greg-16` | `router` | `ab442fdf7f8ab46ecb97922e4783adc9` |
| `greg-16` | `private-router` | `k8s2-tcp-tabqzmel-clusters-greg-16-greg-1-private-rout-iwp4y46k` |
| `greg-17` | `router` | `a3c6481df676d44ee83b05cd39a6bb3f` |
| `greg-17` | `private-router` | `k8s2-tcp-tabqzmel-clusters-greg-17-greg-1-private-rout-pm069ax9` |

The final PoC image was built by locally cross-compiling Linux/AMD64 binaries and copying them
into an AMD64 image:

```text
quay.io/gbarabasz/hypershift:gcp-916-mgmt-lb-labels-list-rules-fix-20260903
```

## Implementation notes

- The management-project reconciler runs in **HyperShift Operator**, not CPO. HO has the
  management-project workload identity; CPO has customer-project credentials.
- The reconciler watches HostedControlPlanes and `router`/`private-router` Services. It lists
  regional forwarding rules and performs an exact match against the basename of each rule's
  `backendService` URL.
- Labels are merged with the rule's existing labels and written with
  `compute.forwardingRules.setLabels` plus the current label fingerprint.
- `compute.forwardingRules.setLabels` was added to the existing `hypershiftPSCOperator` custom
  role in the dev GitOps configuration.
- Compute's regional ForwardingRules REST API rejects filters on `backendService`; discovery must
  list the regional rules and match locally.

## OpenShift CCM downstream comparison

`openshift/cloud-provider-gcp` is a fork of `kubernetes/cloud-provider-gcp`. Its current
downstream carry set is focused rather than a wholesale CCM redesign. The material OpenShift
customizations are:

| Area | Downstream behavior |
|---|---|
| Packaging and release | OpenShift image/RPM build assets, CI, ART metadata, and ownership configuration. |
| Internal load balancers | OpenShift-only logic reuses eligible existing external instance groups to accommodate GCP ILB restrictions for multi-subnet clusters. |
| Firewall management | `firewall-rules-management` can disable CCM firewall create/update/delete behavior and emit required `gcloud` commands for user-managed firewalls. |
| Other GCE behavior | OSD ILB and master-node exclusion fixes, extra instance-group configuration, and Google application-default credential/universe-domain handling. |

The fork's downstream delta is approximately 28 files and 1,429 additions relative to its common
upstream merge base. The GCP-916 Service annotation and ForwardingRule label support is not in
the current OpenShift `main` branch; it remains a feature-branch change pending upstream/downstream
integration. A CCM design that reads HCP-derived, cluster-wide labels directly would be an
additional downstream behavioral carry. The webhook PoC instead uses a Service annotation so CCM
only needs the narrower annotation-to-ForwardingRule support.

## Confirmed unsupported resources

These resources cannot be labeled because their Compute APIs have neither `labels`/
`labelFingerprint` fields nor a `setLabels` operation:

- BackendServices (regional and global)
- NetworkEndpointGroups
- TargetPools
- Firewall rules

## Before production

1. Commit and push the final management-forwarding-rule discovery correction in HyperShift.
2. Upstream the CCM annotation/forwarding-rule labeling support to
   `kubernetes/cloud-provider-gcp`, carry it in `openshift/cloud-provider-gcp`, and obtain an
   OCP payload containing it.
3. Remove the per-HostedCluster custom CCM image override once the payload includes the CCM
   change.
