# Phase 04 - Completion Checklist

## Phase Objective

Create a safe Conditional Access baseline using pilot groups, report-only testing, break-glass exclusions, and sign-in evidence before enforcement.

## Completed Work

### Baseline Inventory

- Exported initial Conditional Access baseline
- Confirmed no Conditional Access policies existed at baseline
- Exported Conditional Access pilot group membership
- Verified break-glass exclusion group membership
- Verified admin pilot group membership

### CA001 - Pilot Require MFA

- Created CA001 in report-only mode
- Targeted GRP-CA-Pilot-Users
- Excluded GRP-CA-Exclude-BreakGlass
- Required multifactor authentication
- Captured policy JSON and summary evidence
- Generated pilot user sign-in activity
- Captured CA001 report-only sign-in evidence for test.it01

### CA002 - Pilot Block Legacy Authentication

- Created CA002 in report-only mode
- Targeted GRP-CA-Pilot-Users
- Excluded GRP-CA-Exclude-BreakGlass
- Targeted Exchange ActiveSync and other legacy clients
- Configured block access grant control
- Captured policy JSON and summary evidence
- Documented safe testing position for legacy authentication

### CA003 - Admin Pilot Require MFA

- Created CA003 in report-only mode
- Targeted GRP-PIM-Pilot-Admins
- Excluded GRP-CA-Exclude-BreakGlass
- Required multifactor authentication
- Captured policy JSON and summary evidence
- Generated admin pilot sign-in activity
- Captured CA003 report-only sign-in evidence for helpdesk.admin01

## Policies Created

| Policy | State | Target | Control |
|---|---|---|---|
| CA001 - Pilot Require MFA - Report Only | Report-only | GRP-CA-Pilot-Users | MFA |
| CA002 - Pilot Block Legacy Authentication - Report Only | Report-only | GRP-CA-Pilot-Users | Block legacy auth |
| CA003 - Admin Pilot Require MFA - Report Only | Report-only | GRP-PIM-Pilot-Admins | MFA |

## Key Evidence Files

| Evidence | Location |
|---|---|
| Initial CA baseline | exports/phase-04-conditional-access-baseline/conditional-access-policies-baseline-summary.csv |
| CA group baseline | exports/phase-04-conditional-access-baseline/conditional-access-group-membership-baseline.csv |
| CA001 policy summary | exports/phase-04-conditional-access-baseline/ca001-pilot-require-mfa-report-only-summary.csv |
| CA001 sign-in evidence | exports/phase-04-conditional-access-baseline/ca001-test-it01-signin-evidence.csv |
| CA002 policy summary | exports/phase-04-conditional-access-baseline/ca002-pilot-block-legacy-auth-report-only-summary.csv |
| CA003 policy summary | exports/phase-04-conditional-access-baseline/ca003-admin-pilot-require-mfa-report-only-summary.csv |
| CA003 sign-in evidence | exports/phase-04-conditional-access-baseline/ca003-helpdesk-admin01-signin-evidence.csv |
| Final CA inventory | exports/phase-04-conditional-access-baseline/conditional-access-policies-after-ca003-summary.csv |

## Safety Confirmations

- All Conditional Access policies remain report-only
- No policy was enforced
- No user was blocked by Conditional Access
- Break-glass accounts were excluded
- Pilot groups were used before any broad rollout
- Evidence was exported before any future enforcement decision

## Result

Phase 04 Conditional Access baseline validation is complete.
