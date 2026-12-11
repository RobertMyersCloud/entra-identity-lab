# Phase 12 - Sync Tool Decision Record

## Purpose

Document the sync tool decision before installing or configuring any hybrid identity synchronization tool.

## Current State

| Area | Value |
|---|---|
| Tenant model | Cloud-only |
| On-premises sync enabled | No / blank |
| Last sync time | Blank |
| Sync agent installed | No |
| Sync configuration created | No |
| Source-of-authority plan | Complete |
| UPN/domain plan | Complete |
| OU filtering plan | Complete |
| Pilot object plan | Complete |
| Rollback plan | Complete |

## Tool Options

| Tool | Description | Phase 12 Position |
|---|---|---|
| Microsoft Entra Cloud Sync | Lightweight cloud-managed sync using provisioning agent | Preferred future pilot option |
| Microsoft Entra Connect Sync | Full-feature synchronization service for advanced hybrid scenarios | Deferred unless advanced features are required |
| No sync tool | Current tenant state | Current state remains safe |

## Decision

Phase 12 will not install or configure a sync tool.

The documented future pilot preference is Microsoft Entra Cloud Sync because the planned scenario is limited, pilot-scoped, and focused on synchronizing non-privileged pilot users and groups.

Microsoft Entra Connect Sync remains a documented option for more advanced hybrid identity scenarios that require full-feature synchronization.

## Why No Tool Is Installed In This Phase

This phase is focused on safe design and readiness evidence.

The tenant is currently cloud-only, and enabling sync would change the identity operating model.

## Implementation Gate

Before any sync tool is installed, the following must be confirmed:

- AD DS lab exists
- Pilot OUs exist
- Pilot users exist
- Pilot groups exist
- Admin and break-glass accounts are excluded
- OU filtering is limited to pilot OUs
- Rollback plan is approved
- No hard matching is planned
- Backup admin access is confirmed

## Risk Controls

| Risk | Control |
|---|---|
| Admin lockout | Keep admin and break-glass accounts cloud-only |
| Duplicate identities | Use separate AD pilot naming |
| Scope creep | Sync pilot OUs only |
| Unwanted group sync | Exclude non-pilot groups |
| App/license/CA side effects | Keep cloud-managed groups cloud-only |
| Bad UPN mapping | Validate UPN plan before sync |
| Hard match mistake | Defer hard matching |

## Final Phase 12 Decision

Do not install sync in Phase 12.

Complete hybrid identity planning and preserve the tenant in a safe cloud-only state until a dedicated AD DS lab and pilot sync phase is started.

## Result

Sync tool decision is documented before implementation.
