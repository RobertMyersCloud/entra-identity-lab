# Phase 14 - IAM Support Operating Model

## Purpose

Define how IAM support and security operations scenarios will be handled in this lab.

## Support Flow

| Step | Action |
|---|---|
| 1 | Receive issue or alert |
| 2 | Identify user, app, device, or policy involved |
| 3 | Review sign-in and audit evidence |
| 4 | Check MFA and authentication registration readiness |
| 5 | Check Conditional Access posture |
| 6 | Check app assignment or group membership |
| 7 | Check device compliance when relevant |
| 8 | Document findings |
| 9 | Recommend corrective action |
| 10 | Preserve evidence |

## Investigation Evidence Sources

| Source | Evidence |
|---|---|
| Sign-in dashboard | Authentication activity and failures |
| Directory audit dashboard | Identity configuration changes |
| Authentication registration dashboard | MFA, SSPR, and passwordless readiness |
| Directory role assignment dashboard | Privileged role visibility |
| Enterprise app assignment dashboard | App access visibility |
| Conditional Access dashboard | Policy state and controls |
| Device posture dashboard | Managed and compliant device state |

## Analyst Rules

- Start with evidence
- Avoid guessing
- Separate symptoms from root cause
- Document what was checked
- Document what was not changed
- Escalate privileged access issues carefully
- Protect break-glass accounts
- Keep notes clear enough for another analyst to follow

## Result

IAM support operating model is documented.
