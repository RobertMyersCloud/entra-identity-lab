# Phase 04 - CA002 Legacy Authentication Testing Position

## Purpose

Document the testing position for CA002, which evaluates blocking legacy authentication in report-only mode.

## Policy

- CA002 - Pilot Block Legacy Authentication - Report Only

## Testing Decision

A live legacy authentication attempt was not intentionally generated during this phase.

## Reason

Legacy authentication testing requires a controlled legacy client scenario. Since this lab is focused on safe Conditional Access rollout, CA002 was validated through policy configuration evidence and updated Conditional Access inventory.

## Current State

| Setting | Value |
|---|---|
| Policy state | Report-only |
| Target group | GRP-CA-Pilot-Users |
| Exclusion group | GRP-CA-Exclude-BreakGlass |
| Client app types | Exchange ActiveSync, other legacy clients |
| Grant control | Block access |

## Safety Notes

- No legacy client was intentionally configured.
- No user was blocked.
- Policy remains report-only.
- Break-glass accounts remain excluded.
- Future validation can use sign-in logs if a legacy authentication event appears.

## Result

CA002 is documented as a report-only legacy authentication control with configuration evidence captured.
