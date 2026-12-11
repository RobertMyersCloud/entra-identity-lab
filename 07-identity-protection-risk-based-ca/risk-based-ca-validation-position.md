# Phase 07 - Risk-Based Conditional Access Validation Position

## Purpose

Document the validation position for Phase 07 risk-based Conditional Access policies.

## Identity Protection Baseline

| Area | Result |
|---|---|
| Risky users | No risky users found |
| Risk detections | No risk detections found |
| Existing CA baseline | CA001, CA002, CA003 present before Phase 07 risk policies |

## Policies Created

| Policy | Purpose | State |
|---|---|---|
| CA005 - Pilot Require MFA for Sign-In Risk - Report Only | Evaluate MFA requirement for medium and high sign-in risk | Report-only |
| CA006 - Pilot Require Password Change for User Risk - Report Only | Evaluate MFA and password change for high user risk | Report-only |

## CA005 Summary

| Field | Value |
|---|---|
| Policy ID | 16285861-0b6c-572a-c4c6-f9a873293354 |
| Target group | GRP-CA-Pilot-Users |
| Exclusion group | GRP-CA-Exclude-BreakGlass |
| Sign-in risk levels | medium, high |
| Grant control | mfa |
| State | enabledForReportingButNotEnforced |

## CA006 Summary

| Field | Value |
|---|---|
| Policy ID | 397d81ad-4b64-5de3-02ec-b7dd1b4dc486 |
| Target group | GRP-CA-Pilot-Users |
| Exclusion group | GRP-CA-Exclude-BreakGlass |
| User risk level | high |
| Grant operator | AND |
| Grant controls | mfa, passwordChange |
| State | enabledForReportingButNotEnforced |

## Validation Position

No live risk simulation was performed during this phase.

Reason:

- The Identity Protection baseline showed no current risky users.
- The Identity Protection baseline showed no current risk detections.
- The goal of this phase was safe report-only policy creation and documentation.
- Risk-based Conditional Access enforcement requires report-only review before any enforcement decision.

## Safety Notes

- Both risk-based Conditional Access policies remain report-only.
- No user was blocked.
- No password change was forced.
- No risk was dismissed.
- No user was confirmed compromised.
- Break-glass accounts are excluded.
- No enforced risk-based Conditional Access policy was created.

## Result

Phase 07 established safe report-only Identity Protection and risk-based Conditional Access policy coverage.
