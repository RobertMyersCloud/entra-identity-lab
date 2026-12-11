# Phase 10 - Joiner Workflow Design

## Purpose

Document the planned Joiner workflow design for onboarding a new user safely.

## Scenario

| Field | Value |
|---|---|
| Scenario | Joiner |
| Pilot user | test.hr01@contosolab.onmicrosoft.com |
| Department | HR |
| Target group | GRP-HR-Users |
| Automation engine | Microsoft Entra Lifecycle Workflows |
| Execution status | Deferred due to licensing |

## Intended Joiner Workflow

| Step | Intended Action |
|---|---|
| 1 | Detect new HR user |
| 2 | Confirm account is enabled |
| 3 | Confirm usage location is set |
| 4 | Add user to HR access group |
| 5 | Apply required licensing through group-based licensing |
| 6 | Send onboarding notification or task |
| 7 | Log workflow result |

## Controls

- Use pilot users first
- Do not grant broad access
- Use group-based access where possible
- Document onboarding trigger
- Validate group membership after workflow
- Validate license assignment after workflow

## Current Phase 10 Decision

Live Joiner workflow creation and execution are deferred because Lifecycle Workflows API access requires additional licensing.

## Safety Notes

- No workflow was created.
- No workflow was executed.
- No user access was changed.
- No license was changed.
- No group membership was changed.

## Result

Joiner workflow design was documented for future implementation after licensing is available.
