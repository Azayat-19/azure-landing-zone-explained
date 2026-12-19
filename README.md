# Azure landing zone explained

What the [Azure/Enterprise-Scale](https://github.com/Azure/Enterprise-Scale) repository deploys, what each part is for, and which Azure Policy guardrails it puts in place.

[![Preview of the guide](images/preview.png)](https://azayat-19.github.io/azure-landing-zone-explained/)

**[Read the full guide](https://azayat-19.github.io/azure-landing-zone-explained/)** · [Policy assignment reference](docs/policy-assignments.md) · [Prerequisites checklist](docs/prerequisites-checklist.md)

> [!IMPORTANT]
> Microsoft states that the portal accelerator behind the repository's "Deploy to Azure" button is [not intended to be used for production deployments](https://azure.github.io/Azure-Landing-Zones/portal/). For production, use the [Azure landing zones IaC accelerator](https://aka.ms/alz/accelerator) with Bicep or Terraform.

## Management group hierarchy

```mermaid
flowchart TD
    T[Tenant root group] --> R[Your prefix<br/>intermediate root]
    R --> P[Platform]
    R --> L[Landing zones]
    R --> S[Sandboxes]
    R --> D[Decommissioned]
    P --> P1[Management]
    P --> P2[Connectivity]
    P --> P3[Identity]
    P --> P4[Security]
    L --> L1[Corp]
    L --> L2[Online]
    L --> L3[Local]
```

Policy is assigned at the intermediate root and below, never at the tenant root. Every subscription inherits the rules of the groups above it.

## What gets deployed

| Area | Components | Purpose |
|---|---|---|
| Governance | Management groups, custom policies and initiatives, four custom roles | Set rules once and inherit them everywhere |
| Management | Log Analytics workspace, data collection rules, baseline and Service Health alerts | Central visibility across all subscriptions |
| Security | Defender for Cloud plans, Defender for Endpoint, security contacts | Threat protection and posture management |
| Connectivity (optional) | Hub-spoke or Virtual WAN, Azure Firewall, VPN and ExpressRoute gateways, DDoS protection, private DNS | Controlled, inspected network traffic |
| Identity | Dedicated subscription, with an optional network connected to the hub | An isolated home for domain controllers |
| Landing zones | Subscription placement under Corp or Online | Workloads start out governed |

## Guardrails at a glance

| Scope | Examples | Effect |
|---|---|---|
| Intermediate root | Security benchmark, activity and resource logs, no classic resources | Audit, deploy, deny |
| Platform and Landing zones | Key Vault guardrails, backup hardening, patch checks, VM monitoring | Deny, audit, modify, deploy |
| Landing zones | No management ports from the internet, NSG on every subnet, TLS, SQL auditing | Deny, deploy, audit |
| Corp | No public PaaS endpoints, no public IPs on NICs, private DNS integration | Deny, deploy |
| Sandboxes | No cross-subscription peering, no VPN, ExpressRoute or Virtual WAN | Deny |
| Decommissioned | No new resources, daily VM shutdown | Deny, deploy |

See the [full assignment list](docs/policy-assignments.md) for names and template files.

## What it does not do

- Set up Conditional Access, MFA or Privileged Identity Management
- Deploy Microsoft Sentinel, cost budgets or CI/CD pipelines
- Fix existing resources automatically: deploy and modify policies need a remediation task for those

## Repository contents

| Path | Contents |
|---|---|
| [`index.html`](index.html) | Source of the published guide |
| [`docs/policy-assignments.md`](docs/policy-assignments.md) | Policy assignments by management group |
| [`docs/prerequisites-checklist.md`](docs/prerequisites-checklist.md) | Checklist to work through before deploying |

## Sources

- [Azure/Enterprise-Scale](https://github.com/Azure/Enterprise-Scale)
- [Azure landing zones technical documentation](https://aka.ms/alz/techdocs)
- [Cloud Adoption Framework: landing zone design areas](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/design-areas)

Based on the Enterprise-Scale templates as of December 2026. This is an independent summary, not an official Microsoft resource. Spotted something wrong or out of date? Please open an issue.
