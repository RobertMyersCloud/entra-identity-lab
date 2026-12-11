# Runbook - Privileged Role Visibility Review

## Purpose

Provide a repeatable process for reviewing privileged role visibility in Microsoft Entra ID.

## Steps

| Step | Action |
|---|---|
| 1 | Confirm review purpose |
| 2 | Identify the role or principal being reviewed |
| 3 | Review directory role assignment dashboard |
| 4 | Confirm role export status |
| 5 | Identify high-impact role assignments |
| 6 | Confirm whether break-glass accounts are involved |
| 7 | Review directory audit activity for recent role changes |
| 8 | Separate visibility findings from remediation recommendations |
| 9 | Escalate any role change request |
| 10 | Document what was checked and what was not changed |

## Common Findings

| Finding | Analyst Response |
|---|---|
| Global Administrator assignment visible | Treat as high-impact privileged evidence |
| Security Administrator assignment visible | Treat as security-sensitive evidence |
| Break-glass account visible | Protect and do not modify without emergency process |
| Unexpected principal visible | Escalate for review |
| Role export error | Troubleshoot export method before reporting |
| Role change requested | Require approval and change control |

## Safety Rules

- Do not remove privileged roles without approval
- Do not modify break-glass accounts
- Do not grant privileged roles casually
- Do not expose sensitive role evidence publicly
- Preserve evidence before remediation

## Result

Runbook created for repeatable privileged role visibility review.
