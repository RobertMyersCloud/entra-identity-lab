# Phase 12 - Hybrid Identity and AD Sync

## Objective

Plan hybrid identity and Active Directory synchronization for a pilot. No sync tool was installed in this phase.

## Scope

This phase covers:

- Hybrid identity baseline inventory
- Cloud-only versus synchronized identity analysis
- Source of authority planning
- UPN and domain planning
- OU and group synchronization planning
- Hybrid identity architecture design
- AD sync readiness validation
- Future Microsoft Entra Cloud Sync or Connect Sync implementation planning

## Safety Rules

- Do not install or run a sync agent until design is documented
- Do not hard-match cloud users to on-premises users during baseline
- Do not modify break-glass accounts
- Do not change source of authority for admin accounts
- Do not sync privileged users first
- Do not change production-style cloud accounts without rollback planning
- Do not commit secrets, passwords, certificates, tokens, or recovery codes
- Use pilot users and pilot OUs only

## Planned Lab Scenario

| Area | Plan |
|---|---|
| Hybrid model | AD DS to Microsoft Entra ID |
| Preferred modern sync option | Microsoft Entra Cloud Sync |
| Legacy / full-feature sync option | Microsoft Entra Connect Sync |
| First phase | Baseline and design only |
| Pilot scope | Non-privileged test users |
| Admin accounts | Remain cloud-managed |
| Break-glass accounts | Remain cloud-managed and excluded |

## Result

Tenant will have documented hybrid identity baseline evidence and a safe AD sync implementation plan.
