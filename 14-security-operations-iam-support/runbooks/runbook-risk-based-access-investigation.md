# Runbook - Risk-Based Access Investigation

## Purpose

Provide a repeatable process for investigating risky identity access activity.

## Steps

| Step | Action |
|---|---|
| 1 | Confirm affected user, app, and time |
| 2 | Review sign-in dashboard evidence |
| 3 | Check RiskLevelAggregated and RiskState |
| 4 | Review Conditional Access evaluation and policy posture |
| 5 | Review MFA registration and capability |
| 6 | Review device posture if applicable |
| 7 | Review directory audit activity for recent changes |
| 8 | Determine whether risk is confirmed, explainable, or unresolved |
| 9 | Escalate remediation if needed |
| 10 | Document findings and actions not taken |

## Common Causes

| Cause | Evidence |
|---|---|
| Risky sign-in | RiskLevelAggregated field |
| Risky user state | RiskState field |
| MFA not ready | Authentication registration dashboard |
| Risk-based policy evaluated | Conditional Access dashboard and sign-in evidence |
| Device posture concern | Device posture dashboard |
| Recent admin change | Directory audit dashboard |
| Application access issue | Enterprise app assignment dashboard |

## Safety Rules

- Do not dismiss risk without evidence
- Do not reset passwords without approval or defined process
- Do not disable Conditional Access
- Do not remove MFA requirements
- Do not modify break-glass accounts
- Preserve evidence before remediation

## Result

Runbook created for repeatable risk-based access investigation.
