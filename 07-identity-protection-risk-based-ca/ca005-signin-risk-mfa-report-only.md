# Phase 07 - CA005 Sign-In Risk MFA Report-Only Policy

## Purpose

Create a report-only Conditional Access policy to evaluate requiring MFA for medium and high sign-in risk.

## Policy

| Field | Value |
|---|---|
| Policy name | CA005 - Pilot Require MFA for Sign-In Risk - Report Only |
| Policy ID | 16285861-0b6c-572a-c4c6-f9a873293354 |
| State | enabledForReportingButNotEnforced |
| Target group | GRP-CA-Pilot-Users |
| Exclusion group | GRP-CA-Exclude-BreakGlass |
| Sign-in risk levels | medium, high |
| Grant control | Require multifactor authentication |
| Result | Created |

## Why This Matters

This policy evaluates how Microsoft Entra Conditional Access would respond to risky sign-ins without blocking users or enforcing controls.

## Evidence Files

- exports/phase-07-identity-protection-risk-based-ca/ca005-pilot-signin-risk-mfa-report-only.json
- exports/phase-07-identity-protection-risk-based-ca/ca005-pilot-signin-risk-mfa-report-only-summary.csv
- exports/phase-07-identity-protection-risk-based-ca/conditional-access-policies-after-ca005.json
- exports/phase-07-identity-protection-risk-based-ca/conditional-access-policies-after-ca005-summary.csv

## Safety Notes

- Policy is report-only.
- Policy was not enforced.
- Policy targets only GRP-CA-Pilot-Users.
- Break-glass accounts are excluded.
- No user was blocked.
- No risk was dismissed.
- No user was confirmed compromised.

## Result

CA005 was created in report-only mode to evaluate MFA requirements for medium and high sign-in risk.
