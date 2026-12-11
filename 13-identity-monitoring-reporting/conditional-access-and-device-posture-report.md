# Phase 13 - Conditional Access and Device Posture Report

## Purpose

Export Microsoft Entra Conditional Access policy posture and device posture into dashboard-ready reporting files.

## Export Status

| Area | Result |
|---|---|
| Conditional Access export | Success |
| Device posture export | Success |
| Conditional Access policies returned | 5 |
| Enabled policies | 0 |
| Report-only policies | 5 |
| Disabled policies | 0 |
| Devices returned | 1 |
| Managed devices | 1 |
| Compliant devices | 1 |

## Conditional Access Posture

The Conditional Access export confirmed that the lab policies are present and operating in report-only mode.

## Policies Observed

| Policy | State |
|---|---|
| CA001 - Pilot Require MFA - Report Only | enabledForReportingButNotEnforced |
| CA002 - Pilot Block Legacy Authentication - Report Only | enabledForReportingButNotEnforced |
| CA003 - Admin Pilot Require MFA - Report Only | enabledForReportingButNotEnforced |
| CA005 - Pilot Require MFA for Sign-In Risk - Report Only | enabledForReportingButNotEnforced |
| CA006 - Pilot Require Password Change for User Risk - Report Only | enabledForReportingButNotEnforced |

## Device Posture

The device posture export confirmed the pilot workstation is visible in Microsoft Entra ID.

## Device Observed

| Device | Operating System | Trust Type | Managed | Compliant | Account Enabled |
|---|---|---|---|---|---|
| DESKTOP-LAB01 | Windows | Workplace | True | True | True |

## Dashboard Files

| File | Purpose |
|---|---|
| exports/phase-13-identity-monitoring-reporting/conditional-access-dashboard-summary.csv | Conditional Access dashboard source |
| exports/phase-13-identity-monitoring-reporting/device-posture-dashboard-summary.csv | Device posture dashboard source |
| exports/phase-13-identity-monitoring-reporting/policy-device-posture-metrics.csv | Summary metrics for executive reporting |

## Dashboard Value

This report supports review of:

- Conditional Access policy coverage
- Report-only versus enabled policy posture
- MFA and risk-based policy visibility
- Device management status
- Device compliance status
- Device trust type
- Executive identity health reporting

## Local Raw Files

Raw Conditional Access and device posture exports were generated locally for analysis only.

They should be treated as sensitive operational evidence and should not be pushed to a public portfolio without review.

## Safety Notes

- This step was read-only.
- No Conditional Access policies were modified.
- No users were modified.
- No groups were modified.
- No devices were modified.
- No compliance policies were modified.
- No secrets were created.
- Device codes, tokens, passwords, and recovery codes were not committed.

## Result

Conditional Access and device posture reporting was captured and converted into dashboard-ready summaries.
