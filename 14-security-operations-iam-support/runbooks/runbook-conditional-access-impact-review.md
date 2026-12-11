# Runbook - Conditional Access Impact Review

## Purpose

Provide a repeatable process for reviewing whether Conditional Access is affecting user access.

## Steps

| Step | Action |
|---|---|
| 1 | Confirm affected user, app, and time |
| 2 | Review sign-in dashboard evidence |
| 3 | Review Conditional Access status on the sign-in |
| 4 | Review Conditional Access dashboard summary |
| 5 | Confirm policy state: enabled, report-only, or disabled |
| 6 | Review user/group targeting |
| 7 | Review app targeting |
| 8 | Review grant controls such as MFA or block |
| 9 | Review device posture if applicable |
| 10 | Document findings before any change |

## Common Causes

| Cause | Evidence |
|---|---|
| Policy in report-only mode | CA policy state |
| MFA required | Grant controls and sign-in evidence |
| Legacy authentication blocked | CA policy purpose and sign-in app/client |
| User included by group | CA user/group targeting |
| App included in scope | CA app targeting |
| Device not compliant | Device posture dashboard |
| Risk-based policy evaluated | Sign-in/user risk evidence |

## Safety Rules

- Do not disable CA as a first response
- Do not exclude users without approval
- Do not move report-only policies to enabled without approval
- Do not weaken controls to solve a single ticket
- Preserve evidence before remediation

## Result

Runbook created for repeatable Conditional Access impact review.
