# Phase 10 - Completion Checklist

## Phase Objective

Validate Microsoft Entra Lifecycle Workflows and Joiner, Mover, Leaver automation readiness.

## Final Phase Result

Phase 10 ended as a JML design and manual compensating control because live Lifecycle Workflows were blocked by licensing.

## Original Plan

The original plan was to:

- Inventory Lifecycle Workflows
- Inventory Lifecycle Workflow task definitions
- Inventory custom task extensions
- Create or validate safe Joiner, Mover, and Leaver automation

## Blocker Encountered

Microsoft Graph returned 403 Forbidden responses for Lifecycle Workflows endpoints.

## Blocker Summary

| Area | Result |
|---|---|
| Lifecycle Workflows endpoint | 403 Forbidden |
| Task definitions endpoint | 403 Forbidden |
| Custom task extensions endpoint | 403 Forbidden |
| Root cause | Insufficient licensing |
| Required capability | Entra ID Governance licensing for user workflows |
| Workflow created | No |
| Workflow executed | No |

## Scope Adjustment

Because the live Lifecycle Workflows engine was blocked, Phase 10 was adjusted to:

- Document the license blocker
- Preserve JML readiness evidence
- Document Joiner workflow design
- Document Mover workflow design
- Document Leaver workflow design
- Define a manual / scripted compensating control process
- Defer live workflow execution until licensing is available

## Completed Work

### Phase Start

- Created Phase 10 README
- Created JML automation design document
- Defined Joiner, Mover, and Leaver scope
- Defined safety rules

### Baseline and Blocker Evidence

- Attempted Lifecycle Workflows baseline
- Attempted task definitions baseline
- Attempted custom task extensions baseline
- Captured licensing blocker
- Documented 403 Forbidden result
- Documented required Entra ID Governance licensing

### JML Readiness

- Captured pilot user readiness
- Captured group readiness
- Validated Joiner pilot user
- Validated Mover pilot user
- Validated Leaver / contractor pilot user
- Validated HR group readiness
- Validated Supply Chain group readiness
- Validated Contractor group readiness
- Validated Access Review pilot group readiness
- Validated break-glass exclusion group readiness

### JML Design Pack

- Documented Joiner workflow design
- Documented Mover workflow design
- Documented Leaver workflow design
- Documented lifecycle automation deferred decision

### Real-World Blocker Response

- Documented blocker response and scope adjustment
- Documented JML compensating control process
- Documented revised implementation plan
- Deferred live Lifecycle Workflows execution until licensing is available

## Pilot Users

| Scenario | Pilot user |
|---|---|
| Joiner | test.hr01@contosolab.onmicrosoft.com |
| Mover | test.supplychain01@contosolab.onmicrosoft.com |
| Leaver / Contractor | contractor.vendor01@contosolab.onmicrosoft.com |

## Final Safety Confirmations

- No lifecycle workflow was created
- No lifecycle workflow was executed
- No user was disabled
- No user was deleted
- No license was removed
- No group membership was changed
- No contractor access was removed
- No break-glass account was modified

## Key Evidence Files

| Evidence | Location |
|---|---|
| Phase 10 README | 10-lifecycle-workflows-jml/README.md |
| JML automation design | 10-lifecycle-workflows-jml/jml-automation-design.md |
| License constraint | 10-lifecycle-workflows-jml/lifecycle-workflows-license-constraint.md |
| JML readiness baseline | 10-lifecycle-workflows-jml/jml-readiness-baseline-inventory.md |
| Joiner design | 10-lifecycle-workflows-jml/joiner-workflow-design.md |
| Mover design | 10-lifecycle-workflows-jml/mover-workflow-design.md |
| Leaver design | 10-lifecycle-workflows-jml/leaver-workflow-design.md |
| Deferred decision | 10-lifecycle-workflows-jml/lifecycle-automation-deferred-decision.md |
| Blocker response | 10-lifecycle-workflows-jml/blocker-response-and-scope-adjustment.md |
| Compensating control process | 10-lifecycle-workflows-jml/jml-compensating-control-process.md |
| Revised implementation plan | 10-lifecycle-workflows-jml/revised-implementation-plan.md |
| JML user readiness export | exports/phase-10-lifecycle-workflows-jml/jml-pilot-user-readiness-baseline.csv |
| JML group readiness export | exports/phase-10-lifecycle-workflows-jml/jml-group-readiness-baseline.csv |

## Result

Lifecycle Workflows could not be built without an Entra ID Governance license. The JML design and the manual compensating control stand in for it until a licensed tenant is available.
