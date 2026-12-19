# Policy assignments by management group

Assignments made by the Enterprise-Scale ARM template when the portal's recommended options are accepted. Child groups inherit from their parents. Template files are in [`eslzArm/managementGroupTemplates/policyAssignments`](https://github.com/Azure/Enterprise-Scale/tree/main/eslzArm/managementGroupTemplates/policyAssignments).

**Effects:** Deny blocks a deployment. Audit reports it. Deploy (DeployIfNotExists) and Modify add the missing configuration.

## Intermediate root

| Assignment | What it does | Effect |
|---|---|---|
| `Deploy-ASC-Monitoring` | Microsoft Cloud Security Benchmark | Audit |
| `Deploy-MCSB2-Monitoring` | Microsoft Cloud Security Benchmark v2 | Audit |
| `Deploy-MDFC-Config-H224` | Configures Defender for Cloud plans and security contacts | Deploy |
| `Deploy-MDEndpoints` | Installs the Defender for Endpoint agent | Deploy |
| `Deploy-MDEndpointsAMA` | Configures Defender for Endpoint integration | Deploy |
| `Deploy-MDFC-OssDb` | Threat protection for open-source databases | Deploy |
| `Deploy-MDFC-SqlAtp` | Defender for SQL servers and managed instances | Deploy |
| `Deploy-AzActivity-Log` | Sends activity logs to Log Analytics | Deploy |
| `Deploy-Diag-LogsCat` | Sends resource logs to Log Analytics | Deploy |
| `Deploy-SvcHealth-BuiltIn` | Creates Service Health alerts | Deploy |
| `Deny-Classic-Resources` | Blocks classic resource types | Deny |
| `Deny-UnmanagedDisk` | Blocks VMs without managed disks | Deny |
| `Enforce-ACSB` | Azure Compute Security Baseline for VMs | Audit |
| `Audit-TrustedLaunch` | Reports VMs without Trusted Launch support | Audit |
| `Audit-ZoneResiliency` | Reports resources that are not zone resilient | Audit |
| `Audit-UnusedResources` | Reports unused resources that cost money | Audit |
| `Audit-ResourceRGLocation` | Reports resources in a different region from their resource group | Audit |

## Platform and Landing zones

Assigned separately to both groups unless noted.

| Assignment | What it does | Effect |
|---|---|---|
| `Enforce-GR-KeyVault` | Key Vault guardrails, including soft delete and purge protection | Deny, Audit |
| `Enforce-ASR` | Backup immutability, soft delete and multi-user authorisation | Audit |
| `Enforce-Subnet-Private` | Subnets without default outbound internet access | Audit |
| `Deploy-VM-Monitoring` | Azure Monitor for VMs | Deploy |
| `Deploy-VMSS-Monitoring` | Azure Monitor for scale sets | Deploy |
| `Deploy-vmHybr-Monitoring` | Azure Monitor for Arc-enabled servers | Deploy |
| `Deploy-VM-ChangeTrack` | Change Tracking for VMs | Deploy |
| `Deploy-VMSS-ChangeTrack` | Change Tracking for scale sets | Deploy |
| `Deploy-vmArc-ChangeTrack` | Change Tracking for Arc-enabled servers | Deploy |
| `Deploy-MDFC-DefSQL-AMA` | Defender for SQL on VMs and Arc-enabled servers | Deploy |
| `Enable-AUM-CheckUpdates` | Checks for missing updates every 24 hours | Modify |
| `Deploy-GuestAttest` | Guest attestation on Trusted Launch VMs | Deploy, Modify |
| `DenyAction-DeleteUAMIAMA` | Protects the monitoring identity from deletion (Platform only) | DenyAction |

## Connectivity and Identity

| Scope | Assignment | What it does | Effect |
|---|---|---|---|
| Connectivity | `Enable-DDoS-VNET` | DDoS protection on virtual networks | Modify |
| Identity | `Deny-Public-IP` | Blocks public IP addresses | Deny |
| Identity | `Deny-MgmtPorts-Internet` | Blocks management ports open to the internet | Deny |
| Identity | `Deny-Subnet-Without-Nsg` | Blocks subnets without an NSG | Deny |
| Identity | `Deploy-VM-Backup` | Configures VM backup | Deploy |

## Landing zones

| Assignment | What it does | Effect |
|---|---|---|
| `Deny-MgmtPorts-Internet` | Blocks management ports open to the internet | Deny |
| `Deny-Subnet-Without-Nsg` | Blocks subnets without an NSG | Deny |
| `Deny-IP-forwarding` | Blocks IP forwarding on network interfaces | Deny |
| `Deny-Storage-http` | Requires HTTPS for storage accounts | Deny |
| `Enforce-TLS-SSL-Q225` | TLS across PaaS services | Deny, Deploy, Audit |
| `Deny-Privileged-AKS` | Blocks privileged containers | Deny |
| `Deny-Priv-Esc-AKS` | Blocks container privilege escalation | Deny |
| `Enforce-AKS-HTTPS` | Requires HTTPS ingress for Kubernetes | Deny |
| `Deploy-AzSqlDb-Auditing` | SQL auditing to Log Analytics | Deploy |
| `Deploy-SQL-Threat` | SQL threat detection | Deploy |
| `Deploy-SQL-TDE` | SQL transparent data encryption | Deploy |
| `Deploy-VM-Backup` | Configures VM backup | Deploy |
| `Enable-DDoS-VNET` | DDoS protection on virtual networks | Modify |
| `Audit-AppGW-WAF` | Reports Application Gateways without WAF | Audit |

## Corp

| Assignment | What it does | Effect |
|---|---|---|
| `Deny-Public-Endpoints` | Blocks public endpoints on PaaS services | Deny |
| `Deny-Public-IP-On-NIC` | Blocks public IPs on network interfaces | Deny |
| `Deny-HybridNetworking` | Blocks VPN, ExpressRoute and Virtual WAN resources | Deny |
| `Deploy-Private-DNS-Zones` | Registers private endpoints in central DNS zones | Deploy |
| `Audit-PeDnsZones` | Reports Private Link DNS zones created in Corp | Audit |

## Online, Local, Sandboxes and Decommissioned

| Scope | Assignment | What it does | Effect |
|---|---|---|---|
| Online | None | Inherits from the groups above | |
| Local | `Enforce-ALDO-Services` | Reports services not supported in Azure Local disconnected operations | Audit |
| Sandboxes | `Enforce-ALZ-Sandbox` | Blocks cross-subscription peering and VPN, ExpressRoute or Virtual WAN resources | Deny |
| Decommissioned | `Enforce-ALZ-Decomm` | Blocks new resources and shuts down VMs daily | Deny, Deploy |

## Not listed here

- **Azure Monitor Baseline Alerts:** assigned from the separate [azure-monitor-baseline-alerts](https://github.com/Azure/azure-monitor-baseline-alerts) repository.
- **Optional workload and regulatory initiatives:** customer-managed keys, individual Azure services, and standards such as NIST SP 800-171 and SOC 2.

Several assignments depend on other choices, such as supplying a management subscription, enabling Log Analytics or picking a network topology. Based on the templates as of December 2026.
