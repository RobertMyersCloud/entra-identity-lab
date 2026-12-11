# Phase 04 - CA003 Admin Pilot Require MFA Report-Only

## Purpose

Create a report-only Conditional Access policy to evaluate requiring multifactor authentication for admin pilot users.

## Policy

| Setting | Value |
|---|---|
| Policy name | CA003 - Admin Pilot Require MFA - Report Only |
| State | Report-only |
| Target users | GRP-PIM-Pilot-Admins |
| Excluded users | GRP-CA-Exclude-BreakGlass |
| Cloud apps | All |
| Client app types | Browser, mobile apps and desktop clients |
| Grant control | Require multifactor authentication |

## Why This Matters

Admin users are higher-risk accounts. This policy validates MFA coverage for admin pilot users before privileged role testing begins in the PIM phase.

## Safety Notes

- Policy was created in report-only mode.
- Break-glass accounts were excluded.
- Policy was scoped to admin pilot users only.
- No tenant-wide enforcement was enabled.
- No users were blocked by this step.

## Evidence Files

- exports/phase-04-conditional-access-baseline/ca003-admin-pilot-require-mfa-report-only.json
- exports/phase-04-conditional-access-baseline/ca003-admin-pilot-require-mfa-report-only-summary.csv

## Result

CA003 was created as a report-only Conditional Access policy to evaluate MFA for admin pilot users.
