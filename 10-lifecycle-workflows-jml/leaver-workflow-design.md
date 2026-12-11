# Phase 10 - Leaver Workflow Design

## Purpose

Document the planned Leaver workflow design for offboarding and contractor access control.

## Scenario

| Field | Value |
|---|---|
| Scenario | Leaver / Contractor offboarding |
| Pilot user | contractor.vendor01@contosolab.onmicrosoft.com |
| Contractor group | GRP-Contractors |
| Access review group | GRP-AccessReview-Pilot |
| Automation engine | Microsoft Entra Lifecycle Workflows |
| Execution status | Deferred due to licensing |

## Intended Leaver Workflow

| Step | Intended Action |
|---|---|
| 1 | Detect contractor end date or offboarding trigger |
| 2 | Confirm account owner and business sponsor |
| 3 | Start access review or approval check |
| 4 | Remove contractor access after approval |
| 5 | Disable account only after validation |
| 6 | Preserve audit evidence |
| 7 | Log workflow result |

## Controls

- Do not delete account immediately
- Do not disable account without documented trigger
- Do not remove access without approval or review
- Preserve audit trail
- Validate contractor group removal after workflow
- Validate account state after workflow

## Current Phase 10 Decision

Live Leaver workflow creation and execution are deferred because Lifecycle Workflows API access requires additional licensing.

## Safety Notes

- No workflow was created.
- No workflow was executed.
- Contractor account was not disabled.
- Contractor account was not deleted.
- Contractor group membership was not changed.
- No access was removed.

## Result

Leaver workflow design was documented for future implementation after licensing is available.
