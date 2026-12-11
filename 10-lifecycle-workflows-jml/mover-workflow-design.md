# Phase 10 - Mover Workflow Design

## Purpose

Document the planned Mover workflow design for role, department, or access changes.

## Scenario

| Field | Value |
|---|---|
| Scenario | Mover |
| Pilot user | test.supplychain01@contosolab.onmicrosoft.com |
| Current access group | GRP-SupplyChain-Users |
| Possible future access change | Department or role change |
| Automation engine | Microsoft Entra Lifecycle Workflows |
| Execution status | Deferred due to licensing |

## Intended Mover Workflow

| Step | Intended Action |
|---|---|
| 1 | Detect department or job title change |
| 2 | Compare current access against target role |
| 3 | Add required new access group |
| 4 | Flag old access for review before removal |
| 5 | Route risky access changes to approval |
| 6 | Confirm access after change |
| 7 | Log workflow result |

## Controls

- Do not remove access automatically without review
- Review SoD-sensitive access before changes
- Use approval for privileged or sensitive access
- Keep evidence of old access and new access
- Validate group membership after workflow

## Current Phase 10 Decision

Live Mover workflow creation and execution are deferred because Lifecycle Workflows API access requires additional licensing.

## Safety Notes

- No workflow was created.
- No workflow was executed.
- No access was removed.
- No group membership was changed.
- No license was changed.

## Result

Mover workflow design was documented for future implementation after licensing is available.
