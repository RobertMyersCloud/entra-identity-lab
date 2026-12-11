# Runbook - Sign-In Failure Investigation

## Purpose

Provide a repeatable process for investigating Microsoft Entra sign-in issues.

## Steps

| Step | Action |
|---|---|
| 1 | Confirm affected user and application |
| 2 | Review sign-in dashboard evidence |
| 3 | Check sign-in status error code and failure reason |
| 4 | Review Conditional Access status |
| 5 | Review MFA and authentication registration readiness |
| 6 | Review device posture if device-based access is involved |
| 7 | Review directory audit events for recent changes |
| 8 | Determine likely cause |
| 9 | Recommend corrective action |
| 10 | Document what was checked and what was not changed |

## Common Causes

| Cause | Evidence |
|---|---|
| Wrong password or stale session | Failed sign-in status |
| MFA registration issue | Authentication registration dashboard |
| Conditional Access impact | Conditional Access status or policy posture |
| App access issue | Enterprise app assignment dashboard |
| Device compliance issue | Device posture dashboard |
| Recent configuration change | Directory audit dashboard |

## Safety Rules

- Do not bypass MFA without approval
- Do not disable Conditional Access as a first step
- Do not remove security controls to solve a user issue
- Do not modify privileged accounts without escalation
- Preserve evidence before remediation

## Result

Runbook created for repeatable IAM sign-in investigation.
