# Phase 04 - CA003 Report-Only Admin Sign-In Evidence

## Purpose

Validate that CA003 evaluates admin pilot user sign-ins in report-only mode before enforcement.

## Test User

- helpdesk.admin01@contosolab.onmicrosoft.com

## Test Application

- My Apps
- Browser client

## Policy Evaluated

| Setting | Value |
|---|---|
| Policy name | CA003 - Admin Pilot Require MFA - Report Only |
| Policy ID | e32d3051-fa5a-cbfa-2859-c91664f1530b |
| Policy state | Report-only |
| Target group | GRP-PIM-Pilot-Admins |
| Exclusion group | GRP-CA-Exclude-BreakGlass |
| Grant control | Require multifactor authentication |

## Evidence Files

- exports/phase-04-conditional-access-baseline/ca003-helpdesk-admin01-signin-raw.json (raw sign-in record, kept local and not published)
- exports/phase-04-conditional-access-baseline/ca003-helpdesk-admin01-signin-summary.csv
- exports/phase-04-conditional-access-baseline/ca003-helpdesk-admin01-signin-evidence.csv

## Observed Results

- helpdesk.admin01 generated sign-in activity to My Apps
- CA003 appeared in applied Conditional Access policy details
- CA003 returned report-only policy results
- No enforcement occurred because the policy remained report-only

## Safety Notes

- Policy was not enforced
- No users were blocked
- Break-glass accounts remained excluded
- Evidence was captured before enabling policy enforcement

## Result

CA003 report-only admin sign-in evaluation was validated successfully.
