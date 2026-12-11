# Phase 03 - Authentication Method Design

## Pilot Groups

| Group | Purpose |
|---|---|
| GRP-SSPR-Pilot-Users | Users selected for SSPR testing |
| GRP-CA-Exclude-BreakGlass | Emergency accounts excluded from lockout testing |
| GRP-CA-Pilot-Users | Conditional Access pilot users |

## Initial SSPR Pilot Users

| User | Purpose |
|---|---|
| test.finance01@contosolab.onmicrosoft.com | Finance user SSPR test |
| test.hr01@contosolab.onmicrosoft.com | HR user SSPR test |
| test.it01@contosolab.onmicrosoft.com | IT user SSPR test |
| test.supplychain01@contosolab.onmicrosoft.com | Supply Chain user SSPR test |

## Authentication Method Approach

- Primary admin uses Microsoft Authenticator
- Break-glass accounts remain separate from daily authentication testing
- Pilot users will register authentication methods before broader rollout
- Temporary Access Pass will be tested later as an admin recovery workflow
- Evidence will be exported before and after configuration

## Safety Decision

Break-glass accounts are not included in SSPR pilot testing.
