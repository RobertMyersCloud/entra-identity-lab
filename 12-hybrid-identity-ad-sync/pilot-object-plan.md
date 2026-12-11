# Phase 12 - Pilot Object Plan

## Purpose

Define the exact pilot users and groups that would be created in AD DS before any synchronization is enabled.

## Design Position

Pilot objects must be non-privileged, clearly named, and isolated to dedicated pilot OUs.

Existing cloud users will not be hard-matched during this phase.

## Pilot Users

| AD Object | Planned UPN | Target OU | Purpose | Privileged |
|---|---|---|---|---|
| ad.test.hr01 | ad.test.hr01@contosolab.onmicrosoft.com | OU=PilotUsers,OU=IdentityLab | HR sync validation | No |
| ad.test.it01 | ad.test.it01@contosolab.onmicrosoft.com | OU=PilotUsers,OU=IdentityLab | IT sync validation | No |
| ad.test.supplychain01 | ad.test.supplychain01@contosolab.onmicrosoft.com | OU=PilotUsers,OU=IdentityLab | Supply chain sync validation | No |

## Pilot Groups

| AD Group | Target OU | Purpose | Grants Access |
|---|---|---|---|
| AD-GRP-HR-Pilot | OU=PilotGroups,OU=IdentityLab | Group sync validation | No production access |
| AD-GRP-IT-Pilot | OU=PilotGroups,OU=IdentityLab | Group sync validation | No production access |
| AD-GRP-SupplyChain-Pilot | OU=PilotGroups,OU=IdentityLab | Group sync validation | No production access |

## Excluded Cloud Accounts

| Account | Reason |
|---|---|
| lab.admin@contosolab.onmicrosoft.com | Primary lab admin remains cloud-only |
| BG-Admin@contosolab.onmicrosoft.com | Break-glass account remains cloud-only |
| bg-admin-02@contosolab.onmicrosoft.com | Break-glass account remains cloud-only |

## Excluded Cloud Groups

| Group Type | Reason |
|---|---|
| Conditional Access groups | Avoid policy impact |
| License groups | Avoid licensing side effects |
| App assignment groups | Avoid application access changes |
| PIM groups | Avoid privileged access changes |
| Break-glass exclusion groups | Preserve emergency access design |

## Validation Criteria

Pilot sync is not ready unless:

- Pilot users are non-privileged
- Pilot groups grant no production-style access
- Admin and break-glass accounts are excluded
- OU filtering is limited to pilot OUs
- UPN plan is documented
- Rollback plan is documented
- No hard matching is planned

## Result

Pilot object plan is documented before any synchronization is enabled.
