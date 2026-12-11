# Phase 04 - CA002 Pilot Block Legacy Authentication Report-Only

## Purpose

Create a report-only Conditional Access policy to evaluate blocking legacy authentication for pilot users.

## Policy

| Setting | Value |
|---|---|
| Policy name | CA002 - Pilot Block Legacy Authentication - Report Only |
| State | Report-only |
| Target users | GRP-CA-Pilot-Users |
| Excluded users | GRP-CA-Exclude-BreakGlass |
| Cloud apps | All |
| Client app types | Exchange ActiveSync, other legacy clients |
| Grant control | Block access |

## Safety Notes

- Policy was created in report-only mode.
- Break-glass accounts were excluded.
- Policy was scoped to pilot users only.
- No tenant-wide enforcement was enabled.
- No users were blocked by this step.

## Evidence Files

- exports/phase-04-conditional-access-baseline/ca002-pilot-block-legacy-auth-report-only.json
- exports/phase-04-conditional-access-baseline/ca002-pilot-block-legacy-auth-report-only-summary.csv

## Result

CA002 was created as a report-only Conditional Access policy to evaluate blocking legacy authentication.
