# Phase 08 - Privileged Access Baseline Findings

## Purpose

Document key privileged access findings from the Phase 08 PIM baseline inventory before creating or modifying any privileged role assignments.

## Baseline Summary

| Area | Finding |
|---|---|
| Role definitions | Microsoft Entra role definitions were exported |
| Active role assignments | Active privileged role assignments exist |
| Eligible role assignments | No eligible role assignment schedule instances found |
| PIM pilot group | GRP-PIM-Pilot-Admins is ready |
| Break-glass group | GRP-CA-Exclude-BreakGlass is ready |

## Key Role Definitions Confirmed

| Role | Role Definition ID |
|---|---|
| Global Administrator | 62e90394-69f5-4237-9190-012177145e10 |
| Helpdesk Administrator | 729827e3-9c14-49f7-bb1b-9608f156bbb8 |
| Privileged Role Administrator | e8611ab8-c189-46e8-94e1-60213ab1f814 |
| Security Reader | 5d6b6bb7-de71-4623-b4af-96380a352509 |
| User Administrator | fe930be7-5e62-47db-91af-98c3a49a38b1 |

## Active Assignment Findings

The baseline found active privileged assignments already present in the tenant.

Important observations:

- Break-glass accounts have active Global Administrator access.
- Break-glass accounts have active Privileged Role Administrator access.
- Break-glass accounts have active Security Administrator access.
- lab.admin has active Global Administrator access.
- Lab Owner external account has multiple active administrative role assignments.
- No changes were made to any active assignment during baseline.

## Eligible Assignment Findings

No eligible role assignment schedule instances were found during baseline.

This means the tenant currently has standing privileged access but no documented PIM eligible role assignment schedule instances.

## PIM Pilot Readiness

| Group | Status |
|---|---|
| GRP-PIM-Pilot-Admins | Contains Helpdesk Admin 01 and Security Reader 01 |
| GRP-CA-Exclude-BreakGlass | Contains BG-Admin-01 and bg-admin-02 |

## Design Decision

The first PIM change should be low-risk and eligible, not active.

Recommended first eligible assignment:

| Field | Value |
|---|---|
| Pilot user | security.reader01@contosolab.onmicrosoft.com |
| Role | Security Reader |
| Assignment type | Eligible |
| Reason | Low-risk visibility role for PIM validation |
| Scope | Directory |
| Duration | Permanent eligible assignment for lab validation |
| Activation | Deferred until documented activation test |

## Safety Notes

- No Global Administrator assignment will be modified.
- No break-glass assignment will be modified.
- No active privileged assignment will be removed.
- No role will be activated until activation is documented.
- First PIM change will use a low-risk role.
- First PIM change will use eligible assignment, not standing active assignment.

## Result

Phase 08 baseline findings are documented. Tenant is ready for a controlled Security Reader eligible assignment test.
