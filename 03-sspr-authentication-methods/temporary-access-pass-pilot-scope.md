# Phase 03 - Temporary Access Pass Pilot Scope

## Purpose

Restrict Temporary Access Pass usage to the SSPR pilot group before creating any TAPs.

## Baseline Finding

Temporary Access Pass was enabled and targeted to all_users in the baseline policy export.

## Change Made

Temporary Access Pass was updated to remain enabled but scoped to:

- GRP-SSPR-Pilot-Users

## TAP Settings

| Setting | Value |
|---|---|
| State | Enabled |
| Default lifetime | 60 minutes |
| Minimum lifetime | 60 minutes |
| Maximum lifetime | 480 minutes |
| Default length | 8 |
| Usable once | False |
| Target | GRP-SSPR-Pilot-Users |

## Safety Notes

- No TAP code was created in this step.
- TAP was restricted before testing.
- Break-glass accounts were not included in the SSPR pilot group.
- No passwords, tokens, QR codes, secrets, or TAP codes were committed.

## Evidence Files

- exports/phase-03-sspr-authentication-methods/temporary-access-pass-policy-baseline.json
- exports/phase-03-sspr-authentication-methods/temporary-access-pass-policy-after-pilot-scope.json
- exports/phase-03-sspr-authentication-methods/temporary-access-pass-policy-after-pilot-scope-summary.csv

## Result

Temporary Access Pass policy is enabled and scoped to the pilot group.
