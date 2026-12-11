# Phase 12 - Hybrid Identity Rollback Plan

## Purpose

Define rollback actions before enabling Microsoft Entra Cloud Sync or Microsoft Entra Connect Sync.

## Rollback Philosophy

Rollback planning must exist before synchronization is enabled.

The safest rollback strategy is to keep the initial sync scope small, isolated, and limited to disposable pilot objects.

## Pre-Sync Recovery Position

| Area | Recovery Position |
|---|---|
| Admin accounts | Cloud-only, not synced |
| Break-glass accounts | Cloud-only, not synced |
| Existing cloud users | Not hard-matched |
| Existing cloud groups | Not converted |
| Pilot users | Disposable test objects |
| Pilot groups | Disposable test objects |
| Sync scope | Limited to pilot OUs |

## Rollback Triggers

| Trigger | Action |
|---|---|
| Unexpected users appear in Entra ID | Stop sync and review OU filtering |
| Admin account becomes affected | Stop sync immediately and use break-glass |
| Break-glass account appears in sync scope | Stop sync immediately |
| Duplicate identity appears | Stop sync and document matching issue |
| Wrong UPN appears | Stop sync and fix AD UPN/proxy attributes |
| Unexpected group appears | Stop sync and review OU filtering |
| App/license/CA side effect appears | Remove pilot group relationship and review design |

## Rollback Actions

| Action | Purpose |
|---|---|
| Disable or pause sync | Stop additional object changes |
| Remove pilot OU from sync scope | Prevent pilot object updates |
| Delete disposable pilot cloud objects if safe | Clean test objects |
| Preserve export evidence | Support troubleshooting |
| Confirm admin and break-glass access | Validate recovery path |
| Review sync rules and OU filtering | Identify root cause |
| Update design docs | Prevent repeat issue |

## What Not To Do

- Do not delete break-glass accounts
- Do not convert admin accounts during rollback
- Do not hard-match users while troubleshooting
- Do not expand sync scope during an issue
- Do not change Conditional Access controls without documenting impact
- Do not remove evidence files

## Success Criteria

Rollback is successful when:

- Admin access is confirmed
- Break-glass access remains available
- Sync scope is controlled
- Unexpected synced objects are stopped
- Pilot impact is documented
- Lessons learned are captured

## Result

Rollback plan is documented before any sync implementation.
