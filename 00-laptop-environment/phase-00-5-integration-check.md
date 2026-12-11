# Phase 00.5 - Workstation Integration Check

## Azure Subscription Connectivity

- Azure subscription connected to lab tenant
- Subscription name: sub-identity-lab-001
- Azure CLI login verified
- Subscription selected as default in Azure CLI
- Azure budget created before resource deployment

## Tenant-Native Admin Connectivity

- Tenant-native admin account created
- Azure CLI connected using tenant-native admin account
- Microsoft Graph PowerShell connected using tenant-native admin account
- Tenant ID verified
- User query verified with Get-MgUser
- Group query tested with Get-MgGroup
- No tenant changes made during Graph PowerShell test

## Raw Microsoft Graph REST Connectivity

- Azure CLI token request for Microsoft Graph completed
- Raw Graph REST call to https://graph.microsoft.com/v1.0/me completed
- Returned signed-in tenant-native admin user
- Access token was removed from the PowerShell session after testing

## Terraform AzureAD Provider Connectivity

- Terraform initialized successfully
- AzureAD provider installed successfully
- Terraform validation passed
- Terraform plan read the current tenant configuration
- No terraform apply was run
- No tenant resources were created or changed

## Safety Notes

- No Azure resources deployed yet
- No Conditional Access policies changed yet
- No tenant security baselines changed yet
- No secrets committed to Git
- No BitLocker recovery keys stored in repo
- RSAT remains deferred until Hybrid AD phase

## Result

The workstation is ready for Hyper-V LabNAT setup and then Phase 1: Tenant Safety Baseline.

## Hyper-V LabNAT Connectivity

- Hyper-V host verified
- Existing Default Switch identified
- LabNAT internal switch created
- LabNAT gateway configured: 10.10.10.1/24
- LabNAT NAT rule created for 10.10.10.0/24
- Future VM network plan:
  - DC01: 10.10.10.10
  - SYNC01: 10.10.10.20
  - CLIENT01: 10.10.10.30

