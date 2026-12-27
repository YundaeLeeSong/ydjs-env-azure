# ydjs-env-azure

Prepared deployment workspace for reusable **Microsoft Azure** infrastructure
configurations, host provisioning scripts, container templates, and operational
guides.

## Planned Scope

- **Infrastructure and Identity** -- Reusable VNet, Entra ID, Azure Arc hybrid
  connectivity, and resource-group deployment templates.
- **Compute and Container Workloads** -- Standardized Azure VM, AKS, Azure
  Functions, and containerized application deployment configs.
- **Data and AI Integrations** -- Environment blueprints for Azure SQL, Cosmos
  DB, Blob Storage, and Microsoft Foundry model endpoints.
- **Secret Hygiene** -- All environment-specific values and credentials stay in
  gitignored local `.env` files or Azure Key Vault, never committed to source.

## License

See [LICENSE](./LICENSE).

## Cloud Provider Profile

Peer environments -- [AWS][env-aws] | **Azure** | [GCP][env-gcp] | [OCI][env-oci]

- **Key Products** -- Azure VMs, Blob Storage, VNet, Entra ID, Functions, Azure
  SQL, Cosmos DB, AKS, Azure Arc, Microsoft Foundry.
- **Strengths and Best Fit** -- Native Windows Server, Entra ID, and Microsoft
  365 integration, hybrid on-premises governance via Azure Arc, and 70+ global
  regions. Best fit for Microsoft-standardized enterprises, hybrid IT estates,
  and enterprise OpenAI or multi-model AI deployments via Microsoft Foundry.
- **Key Trade-Offs** -- OpenAI cloud compute is no longer strictly exclusive to
  Azure, and certain secondary or sovereign regions still lack multi-AZ
  isolation (while mainstream public regions provide 3+ Availability Zones).

### Quarterly Benchmark Log

| Quarter | Share | YoY Growth (Scope) | Footprint | Pricing Note | Notable Shift |
| --- | --- | --- | --- | --- | --- |
| Q3 2026 | 19% | +48% (`$33.2B` FY27 Q1) | 70+ Regions | `~$0.087/GB` egress, `~$0.02` Blob | Foundry, `$677B` RPO |

Sources -- Synergy Research Group (global share) and official Microsoft
earnings and Azure global infrastructure documentation.

[env-aws]: https://github.com/YundaeLeeSong/ydjs-env-aws#cloud-provider-profile
[env-gcp]: https://github.com/YundaeLeeSong/ydjs-env-gcp#cloud-provider-profile
[env-oci]: https://github.com/YundaeLeeSong/ydjs-env-oci#cloud-provider-profile
