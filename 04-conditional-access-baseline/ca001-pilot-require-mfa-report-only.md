# Phase 04 - CA001 Pilot Require MFA Report-Only

## Purpose

Create the first Conditional Access policy using a safe report-only pilot approach.

## Policy

| Setting | Value |
|---|---|
| Policy name | CA001 - Pilot Require MFA - Report Only |
| State | Report-only |
| Target users | GRP-CA-Pilot-Users |
| Excluded users | GRP-CA-Exclude-BreakGlass |
| Cloud apps | All |
| Client app types | Browser, mobile apps and desktop clients |
| Grant control | Require multifactor authentication |

## Safety Notes

- Policy was created in report-only mode.
- Break-glass accounts were excluded.
- Policy was scoped to pilot users only.
- No tenant-wide enforcement was enabled.
- No users were blocked by this step.

## Evidence Files

- exports/phase-04-conditional-access-baseline/ca001-pilot-require-mfa-report-only.json
- exports/phase-04-conditional-access-baseline/ca001-pilot-require-mfa-report-only-summary.csv

## Result

CA001 was created as a report-only Conditional Access policy for pilot MFA testing.
