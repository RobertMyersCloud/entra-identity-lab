# Phase 06 - CMP001 Windows Pilot Compliance Policy

## Purpose

Create and assign a pilot Windows compliance policy to validate Intune compliance evaluation for the enrolled pilot device.

## Policy

| Field | Value |
|---|---|
| Policy name | CMP001 - Windows Pilot Compliance - Password Required |
| Policy ID | 4220f546-bb23-f235-fc93-c83cbd6c034b |
| Platform type | Windows 10 and later |
| Assignment target | GRP-Intune-Pilot-Devices |
| Assignment type | Group assignment |
| Policy result | Created |

## Compliance Settings

| Setting | Value |
|---|---|
| Password required | True |
| Password required to unlock from idle | True |
| Inactivity lock | 15 minutes |
| Storage encryption required | False |
| BitLocker required | False |
| Secure Boot required | False |
| Code integrity required | False |

## Assignment

| Field | Value |
|---|---|
| Group name | GRP-Intune-Pilot-Devices |
| Group ID | 1f6a77b1-1d83-6dc9-d817-173fc3132fc1 |
| Assignment ID | 4220f546-bb23-f235-fc93-c83cbd6c034b_1f6a77b1-1d83-6dc9-d817-173fc3132fc1 |

## Evidence Files

- exports/phase-06-intune-compliance-conditional-access/cmp001-windows-pilot-compliance-policy.json
- exports/phase-06-intune-compliance-conditional-access/cmp001-windows-pilot-compliance-policy-summary.csv
- exports/phase-06-intune-compliance-conditional-access/cmp001-windows-pilot-compliance-policy-assignment.json
- exports/phase-06-intune-compliance-conditional-access/cmp001-windows-pilot-compliance-policy-assignments-after.json
- exports/phase-06-intune-compliance-conditional-access/cmp001-windows-pilot-compliance-policy-assignment-summary.csv

## Safety Notes

- Policy was assigned only to GRP-Intune-Pilot-Devices.
- Policy was not assigned tenant-wide.
- Encryption, BitLocker, Secure Boot, and code integrity requirements were not enabled in this first pilot policy.
- No Conditional Access device-compliance enforcement was enabled.
- No wipe, retire, reset, or destructive device action was performed.
- Break-glass accounts were not used.

## Result

CMP001 was created and assigned to the Intune pilot device group for compliance validation.
