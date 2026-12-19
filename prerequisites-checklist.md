# Prerequisites checklist

Work through this before deploying from [Azure/Enterprise-Scale](https://github.com/Azure/Enterprise-Scale). Official steps: [portal accelerator prerequisites](https://azure.github.io/Azure-Landing-Zones/portal/prerequisites/).

## Access

- [ ] The deploying account is a member of the tenant, not a guest
- [ ] A Global Administrator has switched on **Access management for Azure resources** (Microsoft Entra ID > Properties)
- [ ] The deploying identity has the Owner role at tenant root scope `/`
- [ ] You have waited 15 to 30 minutes, then signed out and back in

```bash
az login
az role assignment create --scope '/' --role 'Owner' \
  --assignee-object-id $(az ad signed-in-user show --query id --output tsv) \
  --assignee-principal-type User
```

## Subscriptions

- [ ] Management subscription
- [ ] Connectivity subscription
- [ ] Identity subscription
- [ ] Security subscription
- [ ] Each one is new, empty and used for only one of these roles
- [ ] Optional: subscriptions for the first Corp and Online landing zones

For a proof of concept, a single platform subscription can be used instead.

## Design decisions

- [ ] Management group prefix, up to 10 characters and unique in the tenant
- [ ] Primary region, and whether to use a second region
- [ ] Network topology: hub-spoke with Azure Firewall, hub-spoke with a third-party appliance, Virtual WAN, or none
- [ ] IP ranges that do not overlap with on-premises or other clouds
- [ ] Log retention period (the portal default is 30 days)
- [ ] Email contacts for security alerts and monitoring

## Cost review

- [ ] Defender for Cloud plans
- [ ] Azure Firewall tier (Premium is preselected)
- [ ] DDoS Network Protection
- [ ] Log ingestion and retention
- [ ] Second region resources

## After deployment

- [ ] Remove Owner at `/`, or narrow it to the new management group hierarchy
- [ ] Switch off **Access management for Azure resources**
- [ ] Review the role given to the prerequisite managed identity
- [ ] Review policy compliance and create remediation tasks for existing resources
