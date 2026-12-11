# Phase 10 - JML Compensating Control Process

## Purpose

Define a compensating Joiner, Mover, and Leaver process when Microsoft Entra Lifecycle Workflows are not available.

## Control Position

Because Lifecycle Workflows are blocked by licensing, JML automation will be handled through a controlled manual or scripted process until licensing is available.

## Process Requirements

Every JML action must include:

- Request source
- Business justification
- Approver
- Target user
- Target group or access
- Action type
- Evidence before change
- Evidence after change
- Date and operator
- Rollback notes

## Joiner Process

| Step | Control |
|---|---|
| 1 | Receive approved onboarding request |
| 2 | Validate user identity and department |
| 3 | Confirm usage location |
| 4 | Add user to approved department group |
| 5 | Apply license through group-based licensing where possible |
| 6 | Validate group membership |
| 7 | Capture evidence |

## Mover Process

| Step | Control |
|---|---|
| 1 | Receive approved role or department change |
| 2 | Capture current access |
| 3 | Identify target access |
| 4 | Add new approved access |
| 5 | Flag old access for review before removal |
| 6 | Validate final access state |
| 7 | Capture evidence |

## Leaver Process

| Step | Control |
|---|---|
| 1 | Receive approved offboarding request |
| 2 | Capture current access |
| 3 | Confirm business owner or sponsor approval |
| 4 | Remove access only after approval |
| 5 | Disable account only after validation |
| 6 | Preserve audit trail |
| 7 | Capture final evidence |

## Pilot Users

| Scenario | Pilot user |
|---|---|
| Joiner | test.hr01@contosolab.onmicrosoft.com |
| Mover | test.supplychain01@contosolab.onmicrosoft.com |
| Leaver / Contractor | contractor.vendor01@contosolab.onmicrosoft.com |

## Guardrails

- No direct changes without approval
- No broad group assignment
- No break-glass modification
- No automatic removal without review
- No account deletion as first action
- Preserve before and after evidence

## Result

A JML compensating control process was defined to support identity lifecycle governance until Lifecycle Workflows licensing is available.
