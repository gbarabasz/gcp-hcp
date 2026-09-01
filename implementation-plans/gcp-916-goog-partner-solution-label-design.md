# GCP-916: goog-partner-solution label — design alternatives

**Context:** The placement controller needs to read the `goog-partner-solution` GCP Marketplace
attribution label from the `argocd-cluster` Secret Manager secret (field: `meta_common_labels`)
and propagate it to the `HostedCluster` CR `spec.platform.gcp.resourceLabels`.

---

## Alternatives considered

### 1. Runtime SM read (current approach)

The placement controller reads `goog-partner-solution` from the `argocd-cluster` SM secret
at runtime, during the same `fetchEligibleMCs` cycle that reads mc-registration secrets.
The value is cached alongside the MC list (30 s TTL) and returned from `Select()`.

**Pros:**
- Value refreshes automatically without redeployment
- `meta_common_labels` is already a `map[string]string` — extending to multiple labels
  requires no infrastructure changes, only a return-type change in code

**Cons:**
- The `gecko-placement` SA needs an additional `secretmanager.secretAccessor` binding
  for `argocd-cluster` secrets (its existing binding is conditioned to `mc-registration-*` only)
- Permissions are wider than strictly necessary at startup

---

### 2. Injection at deployment time (env var / CLI flag)

The label is read by the ArgoCD/Terraform pipeline and passed to the placement controller
as a CLI flag (`--goog-partner-solution=...`) or environment variable.

**Pros:**
- No SM access needed by the app SA at all
- Visible in the Deployment manifest / ArgoCD diff (auditable)

**Cons:**
- Scales poorly to multiple labels: each new label requires changes to Terraform outputs,
  ArgoCD ApplicationSet generator config, and Helm values — three infrastructure touchpoints
  per label
- Value is frozen until redeploy; no automatic refresh

---

### 3. ConfigMap rendered via Helm from GCP secrets

ArgoCD (via External Secrets Operator or argocd-vault-plugin) reads `meta_common_labels`
from SM at render time using its own SA, renders a `ConfigMap` with the labels as a JSON
file, and mounts it into the container.

**Pros:**
- No SM access needed by the app SA
- Handles multiple labels very naturally: the mounted file is a `map[string]string` JSON blob
- Adding a new label = update Terraform → SM → ArgoCD refresh; zero code changes
- ConfigMap is a standard Kubernetes resource — visible in ArgoCD and `kubectl`
- With ESO's `refreshInterval`, the ConfigMap can update without redeployment

**Cons:**
- Requires External Secrets Operator or argocd-vault-plugin already in the stack;
  introduces a new dependency if absent
- More moving parts in the deployment pipeline

---

## Decision

**Chosen approach: Option 1 — runtime SM read**, with a minimal new IAM binding.

**Reasoning:**
- The code is already written and tested
- The IAM change is small and well-scoped (a single conditional binding, no broader access)
- Option 3 is architecturally superior for multiple labels but requires ESO or
  argocd-vault-plugin which is not yet in the stack — adding that dependency just for this
  label is disproportionate
- Option 2 was ruled out because multiple labels are a realistic near-term requirement
  (other Marketplace attribution labels, cost-centre labels), and its per-label
  infrastructure cost is too high

**Required infrastructure change:** Add a `secretmanager.secretAccessor` conditional binding
on `dev-reg-us-c1-gbarabas988d` for the `gecko-placement` SA, scoped to secrets whose name
starts with `argocd-cluster`. See the IAM section below.

---

## IAM change

### Current state

`gecko-placement@dev-reg-us-c1-gbarabas988d.iam.gserviceaccount.com` has:

| Role | Condition |
|------|-----------|
| `roles/secretmanager.viewer` | None (unconditional) |
| `roles/secretmanager.secretAccessor` | `name.startsWith("mc-registration-")` |

The `viewer` role grants `secrets.list` on all secrets. The `secretAccessor` role grants
`versions.access` only on `mc-registration-*` secrets. `argocd-cluster` does not match,
hence `PermissionDenied` on `versions.access`.

### Proposed change

Add a second `secretAccessor` binding scoped to `argocd-cluster*` secrets.
The existing `mc-registration-secrets-only` binding is left untouched.

```bash
gcloud projects add-iam-policy-binding dev-reg-us-c1-gbarabas988d \
  --member="serviceAccount:gecko-placement@dev-reg-us-c1-gbarabas988d.iam.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor" \
  --condition='title=argocd-cluster-secrets-only,expression=resource.name.extract("/secrets/{name}").startsWith("argocd-cluster"),description=Allows gecko-placement to read argocd-cluster secret versions for goog-partner-solution label'
```

**Note:** This is for dev env verification. The production change should be made in Terraform
(`gcp-hcp-infra`) by adding a second `google_project_iam_binding` or `google_project_iam_member`
resource with the same condition expression.

### After the change

| Role | Condition | Covers |
|------|-----------|--------|
| `roles/secretmanager.viewer` | None | list all secrets |
| `roles/secretmanager.secretAccessor` | `name.startsWith("mc-registration-")` | access mc-registration-* versions |
| `roles/secretmanager.secretAccessor` | `name.startsWith("argocd-cluster")` | access argocd-cluster* versions |
