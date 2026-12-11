# Phase 12 - Hybrid Identity Design

## Design Position

Hybrid identity must be designed before synchronization is enabled.

The key decision is which system is authoritative for each identity type.

## Source of Authority Model

| Identity Type | Source of Authority | Phase 12 Position |
|---|---|---|
| Break-glass admins | Microsoft Entra ID | Keep cloud-only |
| Primary lab admin | Microsoft Entra ID | Keep cloud-only |
| Test pilot users | Future AD DS | Candidate for sync testing |
| Contractor users | Case-by-case | Govern carefully |
| Privileged role users | Microsoft Entra ID / PIM | Do not sync first |

## Sync Design

| Area | Decision |
|---|---|
| First step | Baseline inventory |
| Sync agent | Deferred |
| Pilot sync | Deferred |
| OU filtering | Required before sync |
| Privileged accounts | Excluded from pilot sync |
| Break-glass accounts | Excluded from sync |
| Hard matching | Deferred and controlled only |
| Password hash sync | Future design decision |
| Seamless SSO | Future design decision |
| Hybrid join | Future design decision |

## Safety Position

Phase 12 starts with inventory and design only.

No synchronization tool will be installed or configured until source-of-authority, OU filtering, UPN, and rollback planning are documented.
