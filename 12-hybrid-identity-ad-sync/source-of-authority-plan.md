# Phase 12 - Source of Authority Plan

## Purpose

Define which identity system is authoritative before enabling any hybrid identity synchronization.

## Current Baseline

| Area | Current State |
|---|---|
| Tenant identity model | Cloud-only |
| On-premises sync enabled | No / blank |
| Last sync time | Blank |
| Cloud users | Existing source of authority is Microsoft Entra ID |
| Cloud groups | Existing source of authority is Microsoft Entra ID |
| Break-glass accounts | Microsoft Entra ID cloud-only |
| Primary lab admin | Microsoft Entra ID cloud-only |

## Source of Authority Decisions

| Identity Category | Source of Authority | Decision |
|---|---|---|
| Break-glass admins | Microsoft Entra ID | Keep cloud-only |
| Primary lab admin | Microsoft Entra ID | Keep cloud-only |
| Existing privileged users | Microsoft Entra ID | Do not sync first |
| Existing cloud pilot users | Microsoft Entra ID today | Do not hard-match during baseline |
| Future AD pilot users | AD DS | Use only controlled pilot accounts |
| Future AD pilot groups | AD DS | Use only controlled pilot groups |
| App assignment groups | Microsoft Entra ID unless specifically designed | Keep cloud-managed unless required |
| License groups | Microsoft Entra ID | Keep cloud-managed |
| Conditional Access groups | Microsoft Entra ID | Keep cloud-managed |
| Break-glass exclusion groups | Microsoft Entra ID | Keep cloud-managed |

## Protected Cloud-Only Accounts

| Account | Position |
|---|---|
| lab.admin@contosolab.onmicrosoft.com | Keep cloud-only admin |
| BG-Admin@contosolab.onmicrosoft.com | Keep cloud-only break-glass |
| bg-admin-02@contosolab.onmicrosoft.com | Keep cloud-only break-glass |

## Pilot Sync Strategy

Phase 12 will not start by syncing existing admin accounts, break-glass accounts, or broad groups.

The safe pilot pattern is:

1. Build or prepare AD DS lab.
2. Create dedicated pilot OU.
3. Create non-privileged AD pilot users.
4. Create non-privileged AD pilot groups.
5. Configure sync scope to pilot OU only.
6. Validate synced objects in Microsoft Entra ID.
7. Do not hard-match existing cloud identities until a formal matching plan exists.

## Hard Match Position

Hard matching is deferred.

No ImmutableId changes will be made during baseline or readiness planning.

## Result

Source-of-authority decisions are documented before synchronization is enabled.
