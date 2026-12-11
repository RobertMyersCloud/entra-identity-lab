# Runbook - Enterprise App Access Troubleshooting

## Purpose

Provide a repeatable process for investigating enterprise application access issues.

## Steps

| Step | Action |
|---|---|
| 1 | Confirm affected user and application |
| 2 | Review enterprise app assignment dashboard |
| 3 | Determine whether assignment is required |
| 4 | Check direct user assignment |
| 5 | Check group assignment and user membership |
| 6 | Review sign-in evidence |
| 7 | Review Conditional Access posture |
| 8 | Review directory audit activity for recent app or group changes |
| 9 | Determine likely cause |
| 10 | Document findings before remediation |

## Common Causes

| Cause | Evidence |
|---|---|
| User not assigned to app | Enterprise app assignment dashboard |
| User missing from assigned group | Group membership review |
| App requires assignment | App assignment required field |
| Conditional Access impact | CA dashboard and sign-in evidence |
| Recent app role assignment change | Directory audit dashboard |
| Consent or permission issue | App audit activity and admin review |

## Safety Rules

- Do not assign broad access without approval
- Do not assign All Users without design approval
- Do not grant admin consent without escalation
- Do not create secrets during support troubleshooting
- Preserve evidence before remediation

## Result

Runbook created for repeatable enterprise app access troubleshooting.
