# PSC (Private Service Connect) Investigation

## Question

How is PSC being created in the customer/consumer GCP project?

## Short Answer

**Gecko does not directly create PSC resources in the customer project.** That responsibility is fully delegated to HyperShift. Gecko's role is to populate the `HostedCluster` CR with the right PSC configuration, and HyperShift reconciles that into actual GCP infrastructure.

## Data Flow

1. **User input** — `spec.platform.gcp.subnet` on the private `Cluster` CR
   - File: `platform-api/api/private/v1/cluster_types.go:59`

2. **HC controller** extracts it as `GCPSubnet` and passes it to the manifest builder
   - File: `controllers/hc/hc_controller.go:115/123/151`

3. **Manifest builder** embeds it in the `HostedCluster` CR:
   ```yaml
   spec:
     platform:
       gcp:
         networkConfig:
           privateServiceConnectSubnet:
             name: <subnet>
         endpointAccess: "Private"   # default
   ```
   - File: `controllers/hc/manifest/manifests.go:383`

4. **HyperShift operator** (external to gecko) reads the `HostedCluster` CR and creates the actual PSC forwarding rules, endpoints, and service attachments in GCP.

## Key Defaults

- `endpointAccess` defaults to `"Private"` (`manifests.go:53-54`), meaning PSC-based connectivity is always on unless overridden to `"PublicAndPrivate"`
- Allowed values: `"Private"` or `"PublicAndPrivate"` (defined in `platform-api/api/private/v1/cluster_types.go`)

## What Is NOT in Gecko

- No GCP Compute API calls for creating PSC endpoints or forwarding rules
- No Terraform for PSC resources (lives in an external infra repo — referenced in `dynamic_selector.go:22` comment as `terraform/modules/management-cluster/region-registration.tf`)
- No consumer/customer-project PSC creation logic of any kind

## PSC Mentioned Elsewhere in Gecko

- `controllers/util/regional/regional.go:72,83` — PSC listed in comments as one of the consumers of the `goog-partner-solution` label read from Secret Manager (alongside placement, storage, load balancers). No resource creation here.

## Next Steps / Open Questions

- To understand how HyperShift actually creates the PSC resources on the customer/consumer side, look in the HyperShift repository
- The PSC subnet passed by gecko goes to `spec.platform.gcp.networkConfig.privateServiceConnectSubnet.name` — HyperShift uses this to set up PSC in the management cluster's GCP project (not necessarily the customer project directly)
