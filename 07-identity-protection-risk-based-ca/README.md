# Phase 07 - Identity Protection and Risk-Based Conditional Access

## Objective

Pilot Microsoft Entra ID Protection and risk-based Conditional Access on scoped test groups, without affecting other users.

## Scope

This phase covers:

- Identity Protection baseline inventory
- Risky users inventory
- Risk detections inventory
- Existing Conditional Access risk policy inventory
- Pilot group readiness
- Risk-based Conditional Access design
- Report-only risk policy planning
- Optional risk simulation only if safe and controlled

## Safety Rules

- Do not enforce risk-based Conditional Access without report-only validation
- Do not target break-glass accounts
- Do not block users during baseline
- Do not dismiss or confirm risks without documenting the action
- Use pilot groups only
- Keep risk-based policies report-only during validation

## Pilot Groups

| Group | Purpose |
|---|---|
| GRP-CA-Pilot-Users | Pilot user targeting |
| GRP-CA-Exclude-BreakGlass | Emergency account exclusion |
| GRP-PIM-Pilot-Admins | Admin pilot group |

## Planned Risk-Based Policies

| Policy | Initial State | Purpose |
|---|---|---|
| CA005 - Pilot Require MFA for Sign-In Risk - Report Only | Report-only | Evaluate sign-in risk response |
| CA006 - Pilot Require Password Change for User Risk - Report Only | Report-only | Evaluate user risk remediation |

## Result

Tenant will have documented Identity Protection baseline evidence and safe risk-based Conditional Access planning.
