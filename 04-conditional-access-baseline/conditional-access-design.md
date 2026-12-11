# Phase 04 - Conditional Access Design

## Initial Policy Strategy

| Policy | Initial State | Target | Control |
|---|---|---|---|
| CA001 - Pilot Require MFA | Report-only | GRP-CA-Pilot-Users | Require multifactor authentication |
| CA002 - Block Legacy Authentication | Report-only | Pilot users first | Block legacy authentication |
| CA003 - Require MFA for Admin Portals | Report-only | Admin pilot users | Require multifactor authentication |

## Groups

| Group | Purpose |
|---|---|
| GRP-CA-Pilot-Users | Users targeted for CA pilot testing |
| GRP-CA-Exclude-BreakGlass | Emergency accounts excluded from CA enforcement |
| GRP-PIM-Pilot-Admins | Admin candidates for later privileged access testing |

## Safety Position

Conditional Access will be tested in report-only mode before enforcement.

Break-glass accounts must remain excluded from enforced CA policies.
