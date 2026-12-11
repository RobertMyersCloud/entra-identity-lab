# Phase 12 - UPN and Domain Plan

## Purpose

Define the user principal name and domain strategy before enabling hybrid identity synchronization.

## Current Tenant Domain Baseline

| Area | Current Value |
|---|---|
| Tenant domain | contosolab.onmicrosoft.com |
| Verified domain count | 1 |
| Current identity model | Cloud-only |
| Custom domain status | Not added in this lab phase |
| AD sync status | Not enabled |

## UPN Design Position

The UPN used in AD DS should be planned before syncing users into Microsoft Entra ID.

The lab will avoid changing existing cloud-only users during baseline.

## Recommended Pilot UPN Pattern

| Object | Planned Cloud UPN |
|---|---|
| ad.test.hr01 | ad.test.hr01@contosolab.onmicrosoft.com |
| ad.test.it01 | ad.test.it01@contosolab.onmicrosoft.com |
| ad.test.supplychain01 | ad.test.supplychain01@contosolab.onmicrosoft.com |

## Existing Cloud Accounts

Existing cloud accounts will not be hard-matched or converted during baseline.

| Account Type | Position |
|---|---|
| Break-glass accounts | Keep cloud-only |
| Primary lab admin | Keep cloud-only |
| Existing test users | Do not hard-match during baseline |
| Existing role groups | Keep cloud-managed |
| Existing license groups | Keep cloud-managed |
| Existing app assignment groups | Keep cloud-managed |

## UPN Risk Controls

| Risk | Control |
|---|---|
| Duplicate cloud identity | Use separate AD pilot naming |
| Incorrect source-of-authority change | Do not hard-match existing users |
| Admin lockout | Keep admin and break-glass cloud-only |
| Domain mismatch | Validate domain before sync |
| User confusion | Use clear pilot naming |

## Domain Decision

For this phase, use the existing tenant domain for planning only.

No custom domain will be added in this step.

## Result

UPN and domain planning is documented before any synchronization is enabled.
