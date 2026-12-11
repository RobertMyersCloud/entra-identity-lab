# Phase 04 - Conditional Access Baseline

## Objective

Create a safe Conditional Access baseline using pilot groups, report-only testing, break-glass exclusions, and sign-in evidence before enforcing access controls.

## Scope

This phase covers:

- Conditional Access baseline inventory
- Break-glass exclusion verification
- Pilot user targeting verification
- Report-only Conditional Access testing
- MFA Conditional Access policy design
- Sign-in log evidence
- Controlled policy promotion from report-only to enabled

## Safety Rules

- Do not create tenant-wide blocking policies without testing
- Do not exclude normal admin accounts unless documented
- Always exclude break-glass accounts from risky pilot enforcement
- Start with report-only policies
- Validate sign-in logs before enabling policies
- Export evidence before and after policy changes

## Result

Tenant will have a documented Conditional Access baseline and pilot-tested MFA enforcement approach.
