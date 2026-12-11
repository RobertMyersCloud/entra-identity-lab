# Phase 07 - CA006 User Risk Password Change Report-Only Policy

## Purpose

Create a report-only Conditional Access policy to evaluate requiring MFA and password change for high user risk.

## Policy

| Field | Value |
|---|---|
| Policy name | CA006 - Pilot Require Password Change for User Risk - Report Only |
| Policy ID | 397d81ad-4b64-5de3-02ec-b7dd1b4dc486 |
| State | enabledForReportingButNotEnforced |
| Target group | GRP-CA-Pilot-Users |
| Exclusion group | GRP-CA-Exclude-BreakGlass |
| User risk levels | high |
| Grant operator | AND |
| Grant controls | mfa, passwordChange |
| Result | Created |

## Why This Matters

This policy evaluates how Microsoft Entra Conditional Access would respond to high user risk without enforcing remediation or blocking users.

## Evidence Files

- exports/phase-07-identity-protection-risk-based-ca/ca006-pilot-user-risk-password-change-report-only.json
- exports/phase-07-identity-protection-risk-based-ca/ca006-pilot-user-risk-password-change-report-only-summary.csv
- exports/phase-07-identity-protection-risk-based-ca/conditional-access-policies-after-ca006.json
- exports/phase-07-identity-protection-risk-based-ca/conditional-access-policies-after-ca006-summary.csv

## Safety Notes

- Policy is report-only.
- Policy was not enforced.
- Policy targets only GRP-CA-Pilot-Users.
- Break-glass accounts are excluded.
- No user was blocked.
- No password change was forced.
- No risk was dismissed.
- No user was confirmed compromised.

## Result

CA006 was created in report-only mode to evaluate MFA and password change requirements for high user risk.
