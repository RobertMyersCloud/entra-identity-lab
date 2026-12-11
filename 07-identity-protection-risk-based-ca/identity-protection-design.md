# Phase 07 - Identity Protection Design

## Design Position

Identity Protection and risk-based Conditional Access must be handled carefully because poor design can block users.

## Risk Types

| Risk Area | Meaning |
|---|---|
| User risk | Probability that a user identity is compromised |
| Sign-in risk | Probability that a specific sign-in attempt is suspicious |
| Risk detections | Signals observed by Microsoft Entra ID Protection |

## Initial Lab Approach

| Area | Decision |
|---|---|
| First step | Baseline inventory only |
| Initial policy state | Report-only |
| Target users | GRP-CA-Pilot-Users |
| Exclusions | GRP-CA-Exclude-BreakGlass |
| Enforcement | Deferred |
| Evidence source | Microsoft Graph and Conditional Access inventory |

## Safety Position

Risk-based Conditional Access will not be enforced until report-only results are captured and reviewed.
