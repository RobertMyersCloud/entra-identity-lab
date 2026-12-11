# Phase 06 - CMP001 Compliance Evaluation Investigation

## Purpose

Investigate why the pilot device became noncompliant after CMP001 was assigned and evaluated.

## Device

| Field | Value |
|---|---|
| Device name | DESKTOP-LAB01 |
| Managed device ID | c1db8f57-4e83-cb7d-f84e-acee964eb7d5 |
| Azure AD device ID | ad4d8e5c-7b93-2f61-fd9c-e6395b730751 |
| Pilot user | test.hr01@contosolab.onmicrosoft.com |

## Policy

| Field | Value |
|---|---|
| Policy name | CMP001 - Windows Pilot Compliance - Password Required |
| Policy ID | 4220f546-bb23-f235-fc93-c83cbd6c034b |
| Platform | Windows 10 and later |
| Device policy state | error |

## Compliance Evaluation Results

| Setting | State | Error |
|---|---|---|
| PasswordMinimumCharacterSetCount | error | -2016281112 / Remediation failed |
| PasswordExpirationDays | compliant | None |
| PasswordPreviousPasswordBlockCount | compliant | None |
| PasswordMinimumLength | compliant | None |
| PasswordMinutesOfInactivityBeforeLock | compliant | None |
| PasswordRequiredToUnlockFromIdle | notApplicable | None |
| PasswordRequired | compliant | None |

## Finding

CMP001 was successfully assigned and evaluated by Intune. The device became noncompliant because the PasswordMinimumCharacterSetCount setting returned a remediation error.

## Decision

Tune CMP001 by changing PasswordMinimumCharacterSetCount from 0 to 1, then resync and re-evaluate the device.

## Evidence Files

- exports/phase-06-intune-compliance-conditional-access/cmp001-pilot-managed-device-before-sync.json
- exports/phase-06-intune-compliance-conditional-access/cmp001-pilot-managed-device-before-sync-summary.csv
- exports/phase-06-intune-compliance-conditional-access/cmp001-pilot-device-sync-request.csv
- exports/phase-06-intune-compliance-conditional-access/cmp001-pilot-managed-device-after-sync.json
- exports/phase-06-intune-compliance-conditional-access/cmp001-pilot-managed-device-after-sync-summary.csv
- exports/phase-06-intune-compliance-conditional-access/cmp001-device-statuses.json
- exports/phase-06-intune-compliance-conditional-access/cmp001-device-statuses-summary.csv
- exports/phase-06-intune-compliance-conditional-access/cmp001-managed-device-compliance-policy-states.json
- exports/phase-06-intune-compliance-conditional-access/cmp001-managed-device-compliance-policy-states-summary.csv
- exports/phase-06-intune-compliance-conditional-access/cmp001-managed-device-policy-state-detail.json
- exports/phase-06-intune-compliance-conditional-access/cmp001-setting-states.json
- exports/phase-06-intune-compliance-conditional-access/cmp001-setting-states-summary.csv

## Safety Notes

- No Conditional Access device-compliance enforcement was enabled.
- No user was blocked.
- No destructive device action was performed.
- The finding was investigated before making a policy change.

## Result

CMP001 evaluation produced a setting-level error that requires policy tuning before compliance-based Conditional Access can be considered.
