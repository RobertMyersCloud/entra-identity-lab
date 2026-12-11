# Runbook - Device Compliance Access Review

## Purpose

Provide a repeatable process for investigating access issues related to device compliance or device posture.

## Steps

| Step | Action |
|---|---|
| 1 | Confirm affected user, device, and app |
| 2 | Review device posture dashboard |
| 3 | Confirm device is visible in Entra ID |
| 4 | Confirm device managed state |
| 5 | Confirm device compliant state |
| 6 | Confirm device account enabled state |
| 7 | Review Conditional Access dashboard |
| 8 | Review sign-in evidence |
| 9 | Review recent audit activity |
| 10 | Document findings before remediation |

## Common Causes

| Cause | Evidence |
|---|---|
| Device not managed | IsManaged is False |
| Device not compliant | IsCompliant is False |
| Device disabled | AccountEnabled is False |
| Device not in expected trust state | TrustType field |
| CA requires compliant device | Conditional Access dashboard |
| Compliance state delay | Device posture and Intune review |
| User on wrong device | Sign-in and device evidence |

## Safety Rules

- Do not disable Conditional Access as a first response
- Do not mark devices compliant without evidence
- Do not exclude users or devices without approval
- Do not weaken compliance policy for one ticket
- Preserve evidence before remediation

## Result

Runbook created for repeatable device compliance access review.
