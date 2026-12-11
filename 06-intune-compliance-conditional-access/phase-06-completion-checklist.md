# Phase 06 - Completion Checklist

## Phase Objective

Create and validate a pilot Intune compliance baseline before using device compliance in Conditional Access.

## Completed Work

### Phase Start

- Created Phase 06 README
- Created compliance design document
- Defined safe pilot approach
- Confirmed compliance-based Conditional Access would not be enforced during validation

### Compliance Baseline

- Exported Intune compliance policy baseline
- Confirmed no Intune compliance policies existed at baseline
- Exported managed device compliance baseline
- Verified DESKTOP-LAB01 existed as an Intune managed device
- Exported GRP-Intune-Pilot-Devices membership
- Confirmed DESKTOP-LAB01 was in the pilot device group

### CMP001 Pilot Compliance Policy

- Created CMP001 - Windows Pilot Compliance - Password Required
- Assigned CMP001 only to GRP-Intune-Pilot-Devices
- Confirmed policy was not assigned tenant-wide
- Confirmed no compliance-based Conditional Access enforcement was enabled

### Compliance Evaluation

- Synced DESKTOP-LAB01
- Captured before-sync compliance evidence
- Captured after-sync compliance evidence
- Observed device moved to noncompliant due to CMP001 setting-level error
- Pulled policy-level device compliance status
- Pulled managed-device compliance policy states
- Pulled setting-level compliance states

### Troubleshooting Finding

- Identified PasswordMinimumCharacterSetCount as the failing setting
- Error observed: -2016281112 / Remediation failed
- Confirmed other CMP001 password settings were compliant or notApplicable
- Documented the investigation before changing the policy

### Policy Tuning

- Tuned CMP001 PasswordMinimumCharacterSetCount from 0 to 1
- Verified updated policy value
- Resynced DESKTOP-LAB01
- Confirmed managed device compliance state became compliant
- Confirmed PasswordMinimumCharacterSetCount became compliant
- Confirmed setting-level validation was clean after tuning

### Conditional Access Planning

- Created compliance-based Conditional Access planning document
- Planned future CA004 report-only policy
- Confirmed no compliance-based Conditional Access enforcement was enabled
- Confirmed future enforcement requires report-only validation first

## Final Device State

| Field | Value |
|---|---|
| Device name | DESKTOP-LAB01 |
| Managed device ID | c1db8f57-4e83-cb7d-f84e-acee964eb7d5 |
| Azure AD device ID | ad4d8e5c-7b93-2f61-fd9c-e6395b730751 |
| Pilot user | test.hr01@contosolab.onmicrosoft.com |
| Compliance policy | CMP001 - Windows Pilot Compliance - Password Required |
| Final compliance state | compliant |
| Management agent | mdm |

## Key Evidence Files

| Evidence | Location |
|---|---|
| Compliance baseline | exports/phase-06-intune-compliance-conditional-access/compliance-policies-baseline-summary.csv |
| Managed device baseline | exports/phase-06-intune-compliance-conditional-access/managed-device-compliance-baseline-summary.csv |
| Pilot device group baseline | exports/phase-06-intune-compliance-conditional-access/pilot-device-group-baseline-summary.csv |
| CMP001 policy evidence | exports/phase-06-intune-compliance-conditional-access/cmp001-windows-pilot-compliance-policy-summary.csv |
| CMP001 assignment evidence | exports/phase-06-intune-compliance-conditional-access/cmp001-windows-pilot-compliance-policy-assignment-summary.csv |
| Compliance investigation | exports/phase-06-intune-compliance-conditional-access/cmp001-setting-states-summary.csv |
| Post-tuning policy evidence | exports/phase-06-intune-compliance-conditional-access/cmp001-policy-after-password-character-set-tuning-summary.csv |
| Post-tuning device evidence | exports/phase-06-intune-compliance-conditional-access/cmp001-post-tuning-managed-device-summary.csv |
| Post-tuning setting evidence | exports/phase-06-intune-compliance-conditional-access/cmp001-post-tuning-setting-states-summary.csv |
| Windows sync screenshot | screenshots/phase-06-intune-compliance-conditional-access/windows-access-work-school-sync-after-cmp001.png |

## Safety Confirmations

- Compliance policy was assigned only to GRP-Intune-Pilot-Devices
- No tenant-wide compliance assignment was created
- No compliance-based Conditional Access policy was enforced
- No user was blocked
- Break-glass accounts were not targeted
- No wipe, retire, reset, lock, or destructive action was performed
- Compliance-based Conditional Access remains planning-only

## Result

Phase 06 Intune Compliance and Conditional Access validation is complete.
