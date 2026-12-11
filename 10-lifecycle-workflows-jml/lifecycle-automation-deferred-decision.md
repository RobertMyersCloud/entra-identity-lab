# Phase 10 - Lifecycle Automation Deferred Decision

## Purpose

Document the decision to defer live Lifecycle Workflows automation while preserving JML design and readiness evidence.

## Decision

Lifecycle Workflows automation is deferred.

## Reason

Microsoft Graph returned 403 Forbidden responses for Lifecycle Workflows endpoints because the tenant does not currently have the required Entra ID Governance licensing for user workflows.

## What Was Still Completed

- Phase 10 started
- JML design position documented
- Lifecycle Workflows API access attempted
- License constraint documented
- JML pilot users inventoried
- JML groups inventoried
- Joiner workflow design documented
- Mover workflow design documented
- Leaver workflow design documented

## Deferred Items

| Item | Reason |
|---|---|
| Create Lifecycle Workflow | License constraint |
| Run Lifecycle Workflow | License constraint |
| Validate workflow execution history | License constraint |
| Disable user through workflow | Deferred for safety and licensing |
| Remove access through workflow | Deferred for safety and licensing |

## Safety Notes

- No user was disabled.
- No user was deleted.
- No license was removed.
- No group membership was changed.
- No workflow was created.
- No workflow was executed.
- No break-glass account was modified.

## Result

The JML automation design is ready to build once a tenant has an Entra ID Governance license.
