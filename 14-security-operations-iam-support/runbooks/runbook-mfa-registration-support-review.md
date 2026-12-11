# Runbook - MFA Registration Support Review

## Purpose

Provide a repeatable process for reviewing MFA registration and authentication readiness.

## Steps

| Step | Action |
|---|---|
| 1 | Confirm affected user |
| 2 | Review authentication registration dashboard |
| 3 | Confirm MFA registered status |
| 4 | Confirm MFA capable status |
| 5 | Review registered authentication methods |
| 6 | Review SSPR registration and capability |
| 7 | Review passwordless capability if relevant |
| 8 | Check Conditional Access policy posture |
| 9 | Check recent sign-in evidence if the user reports failures |
| 10 | Document findings and recommend action |

## Common Causes

| Cause | Evidence |
|---|---|
| User not registered for MFA | IsMfaRegistered is False |
| User lacks usable MFA method | IsMfaCapable is False |
| SSPR not ready | IsSsprRegistered or IsSsprCapable is False |
| Passwordless not ready | IsPasswordlessCapable is False |
| Conditional Access requires MFA | CA policy dashboard |
| User changed phone or app | Authentication method review or user report |

## Safety Rules

- Do not remove MFA without approval
- Do not bypass MFA as a first response
- Do not disable Conditional Access
- Do not change break-glass authentication methods
- Preserve evidence before remediation

## Result

Runbook created for repeatable MFA registration support review.
