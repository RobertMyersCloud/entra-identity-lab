# Phase 00 - Laptop Environment

## Completed

- PowerShell 7 installed and verified
- Git installed and verified
- VS Code installed and verified
- Azure CLI installed and verified
- Terraform installed and verified
- Microsoft Graph PowerShell installed
- Hyper-V enabled and verified
- Lab folder structure created
- Git repository initialized
- Terraform smoke test completed successfully

## Deferred

- RSAT Active Directory Tools
- RSAT Group Policy Management Tools

Reason: RSAT is only needed later for the Hybrid AD / GPO phase.

## Result

Phase 00 workstation build is mostly complete. Remaining checks are Windows security baseline, BitLocker/recovery key, Defender, firewall, and update status.

## Security Baseline Update

- Microsoft Defender verified healthy
- Windows Firewall enabled for Domain, Private, and Public profiles
- BitLocker encryption verified
- BitLocker TPM protector added
- BitLocker Recovery Password protector added
- BitLocker protection resumed and verified as On


## Phase 00 Final Status

Phase 00 is complete.

Final result:
- Workstation tools installed and verified
- Hyper-V enabled and verified
- Git repository initialized and clean
- Microsoft Graph PowerShell installed
- Terraform smoke test completed
- Windows Defender verified healthy
- Windows Firewall enabled
- BitLocker protection enabled
- Recovery password protector rotated after exposure
- RSAT deferred until Hybrid AD phase

