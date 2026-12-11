# Phase 10 - Lifecycle Workflows and Joiner Mover Leaver Automation

## Objective

Create a safe Microsoft Entra Lifecycle Workflows lab phase for Joiner, Mover, and Leaver identity lifecycle automation.

## Scope

This phase covers:

- Lifecycle Workflows baseline inventory
- Lifecycle Workflow task definitions baseline
- Custom task extensions baseline
- JML pilot user readiness
- JML group readiness
- Joiner workflow planning
- Mover workflow planning
- Leaver workflow planning
- Safe automation validation

## Safety Rules

- Do not disable users during baseline
- Do not delete users
- Do not remove licenses during baseline
- Do not remove group access during baseline
- Do not trigger workflow execution until workflow behavior is documented
- Use pilot users only
- Keep automation controlled and reversible
- Document every lifecycle decision

## JML Scenarios

| Scenario | Meaning |
|---|---|
| Joiner | New user onboarding and initial access setup |
| Mover | User role, department, or access change |
| Leaver | User offboarding and access removal |

## Pilot Users

| User | Scenario |
|---|---|
| test.hr01@contosolab.onmicrosoft.com | Joiner / HR lifecycle scenario |
| test.supplychain01@contosolab.onmicrosoft.com | Mover lifecycle scenario |
| contractor.vendor01@contosolab.onmicrosoft.com | Leaver / contractor governance scenario |

## Result

Tenant will have documented Lifecycle Workflows baseline evidence and safe JML automation planning.
