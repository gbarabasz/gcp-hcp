# GCP-916: PSC Resource Labels — CPO Development & Testing

**Date:** 2026-09-01
**Branch:** `GCP-916-psc-resource-labels` (fork: `gbarabasz/hypershift`)

---

## Goal

Apply GCP resource labels (specifically `goog-partner-solution`) to PSC resources created in customer GCP projects when a hosted cluster is provisioned. Labels come from `HCP.spec.platform.gcp.resourceLabels`.

---

## Scope

### In scope
- **Customer-side PSC ForwardingRule** (PSC endpoint) — in customer GCP project
- **Customer-side Address** (reserved IP) — in customer GCP project

### Out of scope
- **Management-side ServiceAttachment** — GCP API does not support labels on ServiceAttachments (no `setLabels` method exposed via gcloud or REST)
- **Management-side ILB ForwardingRule** (`k8s2-tcp-...`) — owned by the GCP cloud controller manager, HyperShift must not modify it

---

## Key Bug Found

GCP rejects `Labels` on PSC ForwardingRule **insert**:

```
Invalid value for field 'resource.labels': ''.
Invalid field set in Private Service Connect Forwarding Rule.
This field should not be set.
```

PSC ForwardingRules (those with `Target` pointing to a ServiceAttachment) silently reject labels at creation time. Labels must be applied via a separate `setLabels` API call using the resource's `LabelFingerprint`.

The same limitation does **not** apply to regular (non-PSC) ForwardingRules or to Addresses.

---

## Changes Made

### `control-plane-operator/controllers/gcpprivateserviceconnect/psc_endpoint_controller.go`

Commit: `d6db3cdd37` (rebased SHA on fork)

1. **Removed** `Labels: gcpResourceLabels(hcp)` from the `compute.ForwardingRule` struct in `reconcilePSCEndpoint` — this was the field causing the GCP API error.

2. **Added** `reconcileForwardingRuleLabels()` helper — calls `ForwardingRules.SetLabels` with the current `LabelFingerprint`. Called:
   - After new endpoint creation (using fingerprint from freshly fetched endpoint)
   - On every reconcile of an existing endpoint (drift correction)

3. **Added** `reconcileAddressLabels()` helper — fetches the Address to get its `LabelFingerprint`, then calls `Addresses.SetLabels`. Called:
   - In the existing-address path of `ensureIPAddress` (drift correction)
   - New addresses already had `Labels` on insert which works fine

---

## Dev Testing Infrastructure (temporary)

To test the CPO changes before the branch is merged to main, a temporary CPO override mechanism was set up. **These changes are marked `TODO(GCP-916)` and must be removed before the PR is merged.**

### Temporary changes in this branch

**`hypershift-operator/controlplaneoperator-overrides/overrides.go`**
- Added `GCP *CPOPlatformOverrides` field to `CPOPlatforms` struct
- Added GCP handling in `getOverridesByPlatformAndVersion`

**`hypershift-operator/controlplaneoperator-overrides/assets/overrides.yaml`**
- Added `gcp:` section pointing to the dev CPO image for OCP version `5.0.0-ec.6`

### ArgoCD override (gcp-hcp-infra repo)

**`gbarabasz/gcp-hcp-infra`** branch `dev-gbarabas`:
- `argocd/config/management-cluster/hypershift/dev/gbarabas/us-central1/override.yaml`
- Added `ENABLE_CPO_OVERRIDES: '1'` env var to the hypershift-operator Deployment patch
- Pins the HO image to the dev build

---

## Images Built

| Image | Tag | Contains |
|-------|-----|---------|
| `quay.io/gbarabasz/hypershift` | `61f45c4a49-cpo` | CPO with `setLabels` fix |
| `quay.io/gbarabasz/hypershift` | `090b28f257-gcp-override` | HO with embedded overrides.yaml pointing to `-cpo` image |

Build times (on ARM Mac with QEMU for amd64):
- CPO image: ~17 min
- HO image: ~20–35 min (compiles 5 binaries)
- Push: ~2 min

---

## How CPO Override Resolution Works

The hypershift-operator resolves the CPO image in this order:
1. HostedCluster annotation `hypershift.openshift.io/control-plane-operator-image`
2. CPO overrides (if `ENABLE_CPO_OVERRIDES=1`) — keyed by `platform + OCP version`
3. OCP release payload `hypershift` component
4. Operator's own image

For dev testing, option 2 is used: the HO is built with the GCP override entry embedded, and `ENABLE_CPO_OVERRIDES=1` is set via ArgoCD.

---

## Verification

Greg-16 cluster in `gbarabas-test` GCP project confirmed:

```
gcloud compute forwarding-rules list --project=gbarabas-test --format="table(name,region,labels)"
NAME                                               REGION       LABELS
psc-5758bd3f-6323-49e8-8807-fcd9ed3992a4-endpoint  us-central1  {'goog-partner-solution': 'isol_psn_0014m00001h31bnqaq_openshift'}
```

---

## Management Cluster PSC Resource Topology (for reference)

```
k8s Service: private-router (LoadBalancer, clusters-greg-16-greg-16 ns)
  → GCP ILB ForwardingRule: k8s2-tcp-tabqzmel-...-private-rout-...  [management project]
    → ServiceAttachment: psc-5758bd3f-...                            [management project]
      → PSC ForwardingRule (endpoint): psc-5758bd3f-...-endpoint     [customer project] ✅ labels applied
      → Address (reserved IP): psc-5758bd3f-...-address              [customer project] ✅ labels applied
```

---

## Cleanup Before PR

- Remove `TODO(GCP-916)` blocks from `overrides.go` and `overrides.yaml`
- The ArgoCD gcp-hcp-infra changes are dev-only and stay in `dev-gbarabas` branch only
