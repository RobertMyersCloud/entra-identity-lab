# Phase 12 - OU Filtering Plan

## Purpose

Define the organizational unit filtering model before enabling any AD-to-Entra synchronization.

## Design Position

Synchronization should start with the smallest safe scope possible.

The pilot sync scope should include only dedicated lab OUs and non-privileged objects.

## Recommended OU Structure

| OU | Purpose | Sync Position |
|---|---|---|
| OU=IdentityLab | Root lab container | Parent only |
| OU=PilotUsers,OU=IdentityLab | Pilot user accounts | Include |
| OU=PilotGroups,OU=IdentityLab | Pilot groups | Include |
| OU=ExcludedAdmins,OU=IdentityLab | Admin exclusion documentation | Exclude |
| OU=ServiceAccounts,OU=IdentityLab | Service account holding area | Exclude initially |
| OU=Computers,OU=IdentityLab | Computer objects | Exclude initially |

## Initial Sync Scope

| Object Type | Scope |
|---|---|
| Users | Non-privileged pilot users only |
| Groups | Non-privileged pilot groups only |
| Devices | Not included initially |
| Admins | Excluded |
| Break-glass | Excluded |
| Service accounts | Excluded |

## Pilot Objects to Include

| Object | Type | Target OU |
|---|---|---|
| ad.test.hr01 | User | OU=PilotUsers,OU=IdentityLab |
| ad.test.it01 | User | OU=PilotUsers,OU=IdentityLab |
| ad.test.supplychain01 | User | OU=PilotUsers,OU=IdentityLab |
| AD-GRP-HR-Pilot | Group | OU=PilotGroups,OU=IdentityLab |
| AD-GRP-IT-Pilot | Group | OU=PilotGroups,OU=IdentityLab |
| AD-GRP-SupplyChain-Pilot | Group | OU=PilotGroups,OU=IdentityLab |

## Objects to Exclude

| Object Type | Reason |
|---|---|
| Break-glass accounts | Must remain independent emergency access |
| Cloud admin accounts | Avoid source-of-authority risk |
| Privileged users | Avoid privilege sync risk |
| Conditional Access groups | Avoid access policy impact |
| License groups | Avoid licensing side effects |
| App assignment groups | Avoid application access side effects |
| Devices | Hybrid join is a later design decision |
| Service accounts | Require separate credential governance |

## OU Filtering Validation

Before enabling sync, validate:

- Only intended pilot OUs are selected
- Admin OUs are excluded
- Break-glass accounts are not present in selected OUs
- Pilot users are non-privileged
- Pilot groups do not grant production-style access
- Rollback plan exists

## Result

OU filtering plan is documented before synchronization is enabled.
