# Phase 08 - PIM and Privileged Access

## Objective

Pilot Privileged Identity Management and privileged access governance on scoped test groups, without affecting other users.

## Scope

This phase covers:

- Privileged Identity Management baseline inventory
- Active Microsoft Entra role assignment inventory
- Eligible Microsoft Entra role assignment inventory
- Privileged role definition inventory
- PIM pilot admin group readiness
- Privileged access design
- Eligible role assignment planning
- Activation and validation planning

## Safety Rules

- Do not modify Global Administrator assignments
- Do not remove break-glass access
- Do not make broad privileged role assignments
- Use pilot admin users only
- Prefer eligible assignments over active assignments
- Use least-privileged roles for testing
- Do not activate roles without documenting purpose and duration
- Do not create standing privileged access unless explicitly documented

## Pilot Groups

| Group | Purpose |
|---|---|
| GRP-PIM-Pilot-Admins | PIM pilot admin candidates |
| GRP-CA-Exclude-BreakGlass | Emergency account exclusion group |

## Pilot Admin Accounts

| Account | Intended Purpose |
|---|---|
| helpdesk.admin01@contosolab.onmicrosoft.com | Helpdesk/User Administrator style testing |
| security.reader01@contosolab.onmicrosoft.com | Security Reader style testing |

## Planned Roles

| Role | Reason |
|---|---|
| Security Reader | Low-risk privileged visibility role |
| Helpdesk Administrator | Password/authentication support scenario |
| User Administrator | User lifecycle support scenario, only if needed |

## Result

Tenant will have documented PIM baseline evidence and safe privileged access governance planning.
