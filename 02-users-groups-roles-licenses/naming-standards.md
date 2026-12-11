# Identity Naming Standards

## User Naming Standard

| User Type | Format | Example |
|---|---|---|
| Standard user | firstname.lastname | alex.johnson |
| Admin user | firstname.admin | lab.admin |
| Break-glass admin | bg-admin-## | bg-admin-02 |
| Test user | test.role## | test.finance01 |
| Contractor | contractor.firstname.lastname | contractor.jane.smith |

## Group Naming Standard

| Group Type | Prefix | Example |
|---|---|---|
| Security group | GRP | GRP-Finance-Users |
| Conditional Access group | GRP-CA | GRP-CA-Pilot-Users |
| Intune group | GRP-Intune | GRP-Intune-Pilot-Devices |
| PIM group | GRP-PIM | GRP-PIM-Pilot-Admins |
| Access review group | GRP-AccessReview | GRP-AccessReview-Pilot |
| License group | GRP-LIC | GRP-LIC-Entra-ID-P2 |

## Role Model

| Role Category | Example | Notes |
|---|---|---|
| Daily admin | User Administrator | Used for normal admin operations |
| Privileged admin | Privileged Role Administrator | Used only when needed |
| Security admin | Security Administrator | Used for security configuration |
| Emergency admin | Global Administrator | Break-glass only or controlled admin use |

## Design Principle

Use least privilege, group-based access, pilot testing, and documented changes.
