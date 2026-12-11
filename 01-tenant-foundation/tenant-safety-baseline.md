# Tenant Safety Baseline

## Tenant

- Tenant ID: 38b0ca2c-833b-11ed-26e1-84d6c56b4684
- Lab subscription: sub-identity-lab-001
- Primary tenant-native admin: lab.admin@contosolab.onmicrosoft.com

## Required Safety Accounts

| Account | Purpose | Status |
|---|---|---|
| lab.admin@contosolab.onmicrosoft.com | Primary admin | Created |
| BG-Admin@contosolab.onmicrosoft.com | Break-glass admin 01 | Exists |
| bg-admin-02@contosolab.onmicrosoft.com | Break-glass admin 02 | Exists |

## Change Control Rules

- Read-only inventory first
- Pilot group testing before broad enforcement
- Screenshot major portal settings
- Export before/after evidence where possible
- Commit documentation after each major milestone

## Next Steps

- Export user inventory
- Export group inventory
- Export role inventory
- Verify break-glass role assignment
- Verify authentication methods
- Create pilot groups

## Pilot Groups Created

| Group | Purpose |
|---|---|
| GRP-CA-Pilot-Users | Conditional Access pilot users |
| GRP-CA-Exclude-BreakGlass | Break-glass exclusion group |
| GRP-Intune-Pilot-Devices | Intune device testing |
| GRP-PIM-Pilot-Admins | Privileged Identity Management testing |
| GRP-AccessReview-Pilot | Access review and entitlement management testing |

## Break-Glass Exclusion Group

The following emergency access accounts were added to GRP-CA-Exclude-BreakGlass:

- BG-Admin@contosolab.onmicrosoft.com
- bg-admin-02@contosolab.onmicrosoft.com

Primary admin lab.admin@contosolab.onmicrosoft.com was intentionally not added to the exclusion group so it can be used for normal admin and pilot testing.


## Safety Account Authentication Method Review

Authentication method evidence was exported to:

- exports/phase-01-tenant-foundation/safety-accounts-auth-methods.csv

Findings:

| Account | Methods Observed | Notes |
|---|---|---|
| lab.admin@contosolab.onmicrosoft.com | Password + Microsoft Authenticator | Normal tenant-native admin account |
| BG-Admin@contosolab.onmicrosoft.com | Password | Emergency access account |
| bg-admin-02@contosolab.onmicrosoft.com | Password | Emergency access account |

Decision:

- The primary admin account uses Microsoft Authenticator.
- Break-glass accounts are intentionally separate from normal admin use.
- Break-glass accounts are excluded from Conditional Access pilot lockout testing through GRP-CA-Exclude-BreakGlass.
- Break-glass accounts must use strong unique passwords and must not be used for daily administration.
- Break-glass accounts should be monitored and periodically tested.

