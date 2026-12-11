# Phase 08 - PIM Activation Deferred

## Purpose

Document the decision to defer live PIM role activation after successfully creating and validating the Security Reader eligible assignment.

## Eligible Assignment Validated

| Field | Value |
|---|---|
| Pilot user | security.reader01@contosolab.onmicrosoft.com |
| Role | Security Reader |
| Role definition ID | 5d6b6bb7-de71-4623-b4af-96380a352509 |
| Request ID | 71bf2e30-7dfb-9fb8-00d9-c3b02044b3e7 |
| Latest request status | Provisioned |
| Eligible schedule visible | Yes |
| Eligible schedule instance visible | Yes |
| Email notification received | Yes |

## Activation Decision

Live activation was deferred.

## Reason

The purpose of this phase was to validate privileged access governance, eligible assignment creation, and PIM visibility without creating active privileged access.

The eligible assignment was successfully provisioned and validated. Activating the role is not required to prove the core control for this phase.

## Future Activation Test

A future controlled activation test may be performed using the Security Reader pilot account.

Future activation test requirements:

- Sign in as security.reader01@contosolab.onmicrosoft.com
- Confirm the account can access Microsoft Entra admin center
- Activate Security Reader through PIM
- Use a short activation duration
- Provide a clear justification
- Capture activation evidence
- Confirm role becomes active only temporarily
- Confirm role expires or is deactivated
- Do not activate Global Administrator
- Do not modify break-glass accounts

## Safety Notes

- No role was activated.
- No standing active assignment was created.
- No Global Administrator assignment was modified.
- No break-glass assignment was modified.
- No active privileged assignment was removed.
- Security Reader remains the low-risk pilot role.
- Activation is deferred until a separate controlled validation step.

## Result

PIM activation was intentionally deferred after successful eligible assignment validation.
