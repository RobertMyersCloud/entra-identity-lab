# Phase 04 - CA001 Report-Only Sign-In Evidence

## Purpose

Validate that CA001 evaluates pilot user sign-ins in report-only mode before enforcement.

## Test User

- test.it01@contosolab.onmicrosoft.com

## Test Application

- My Apps
- Browser client

## Policy Evaluated

| Setting | Value |
|---|---|
| Policy name | CA001 - Pilot Require MFA - Report Only |
| Policy ID | d571fab1-ef4b-fec6-22e5-525f2ff31bad |
| Policy state | Report-only |
| Target group | GRP-CA-Pilot-Users |
| Exclusion group | GRP-CA-Exclude-BreakGlass |
| Grant control | Require multifactor authentication |

## Evidence Files

- exports/phase-04-conditional-access-baseline/ca001-test-it01-signin-raw.json (raw sign-in record, kept local and not published)
- exports/phase-04-conditional-access-baseline/ca001-test-it01-signin-summary.csv
- exports/phase-04-conditional-access-baseline/ca001-test-it01-signin-evidence.csv

## Observed Results

- test.it01 generated sign-in activity to My Apps
- CA001 appeared in applied Conditional Access policy details
- CA001 returned report-only policy results
- No enforcement occurred because the policy remained report-only

## Safety Notes

- Policy was not enforced
- No users were blocked
- Break-glass accounts remained excluded
- Evidence was captured before enabling policy enforcement

## Result

CA001 report-only sign-in evaluation was validated successfully.
