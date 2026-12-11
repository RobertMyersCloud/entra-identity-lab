# Phase 11 - Enterprise Applications and SSO

## Objective

Pilot Microsoft Entra enterprise applications and single sign-on on scoped test groups, without affecting other users.

## Scope

This phase covers:

- Enterprise applications baseline inventory
- App registrations baseline inventory
- Service principals baseline inventory
- SSO design position
- Enterprise app pilot design
- App access group planning
- App role assignment planning
- User and group assignment validation
- Safe access control evidence

## Safety Rules

- Do not grant tenant-wide admin consent to risky permissions
- Do not assign broad groups such as All Users
- Do not modify break-glass accounts
- Do not expose secrets or client secrets
- Do not commit certificates, secrets, tokens, or passwords
- Use pilot users and pilot groups only
- Require assignment for pilot enterprise app access
- Document all app access decisions

## Planned Lab Scenario

| Item | Value |
|---|---|
| Pilot enterprise app | EA001 - Identity Lab Portal |
| Pilot access group | GRP-App-EA001-Users |
| Pilot user | test.it01@contosolab.onmicrosoft.com |
| Access model | Group assignment |
| Assignment requirement | Enabled |
| SSO model | OIDC-style lab app design |
| Secrets | None committed |

## Result

Tenant will have documented enterprise application, SSO, and app assignment governance evidence.
