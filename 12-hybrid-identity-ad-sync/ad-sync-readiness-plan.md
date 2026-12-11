# Phase 12 - AD Sync Readiness Plan

## Purpose

Define readiness requirements before installing or configuring Microsoft Entra Cloud Sync or Microsoft Entra Connect Sync.

## Readiness Requirements

| Area | Requirement |
|---|---|
| Tenant baseline | Completed |
| User baseline | Completed |
| Group baseline | Completed |
| Device baseline | Completed |
| Source of authority | Must be documented |
| Pilot OU | Must be defined before sync |
| Pilot users | Must be non-privileged |
| Pilot groups | Must be non-privileged |
| Admin accounts | Must remain cloud-only |
| Break-glass accounts | Must remain cloud-only |
| Rollback plan | Required before sync |
| Sync scope | Must be limited |
| Hard matching | Deferred |

## Recommended Pilot OU Structure

| OU | Purpose |
|---|---|
| OU=IdentityLab | Root lab OU |
| OU=PilotUsers,OU=IdentityLab | Non-privileged synced users |
| OU=PilotGroups,OU=IdentityLab | Non-privileged synced groups |
| OU=ExcludedAdmins,OU=IdentityLab | Documentation-only exclusion area |

## Initial Pilot Objects

| Object | Type | Purpose |
|---|---|---|
| ad.test.hr01 | User | HR pilot sync validation |
| ad.test.it01 | User | IT pilot sync validation |
| ad.test.supplychain01 | User | Supply chain pilot sync validation |
| AD-GRP-HR-Pilot | Group | Group sync validation |
| AD-GRP-IT-Pilot | Group | Group sync validation |
| AD-GRP-SupplyChain-Pilot | Group | Group sync validation |

## Accounts Excluded From Sync Pilot

| Account / Group Type | Reason |
|---|---|
| Break-glass accounts | Must remain cloud-only emergency access |
| Primary lab admin | Avoid admin source-of-authority risk |
| PIM pilot admins | Privileged identity risk |
| Conditional Access exclusion groups | Security control risk |
| License groups | Avoid licensing side effects |
| App assignment groups | Avoid application access side effects |

## Sync Tool Decision Point

| Tool | Position |
|---|---|
| Microsoft Entra Cloud Sync | Preferred modern lightweight pilot option |
| Microsoft Entra Connect Sync | Full-feature option for advanced hybrid scenarios |
| No sync tool | Current state |

## Implementation Gate

Do not install or configure sync until the following are complete:

- Source-of-authority plan
- UPN and domain plan
- OU filtering plan
- Pilot object plan
- Rollback plan
- Admin and break-glass exclusion plan

## Result

AD sync readiness requirements are documented before implementation.
