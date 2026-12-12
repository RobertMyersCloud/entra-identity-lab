# Entra Identity Lab

A Microsoft 365 Business Premium tenant with Entra ID P2 that I built and ran: users and group-based licensing, self-service password reset, Conditional Access, Intune enrollment and compliance, PIM, access governance, and an enterprise app. I made changes in the portal and with Microsoft Graph PowerShell, and exported tenant state before and after each change so every claim here traces back to data.

The tenant was a trial and has expired. Everything in this repository comes from exports and screenshots taken while it was running.

**Companion repo:** [entra-access-governance](https://github.com/RobertMyersCloud/entra-access-governance) carries through the flows this lab only configured: an access review to a recorded decision, a PIM activation that went to approval, and a joiner-mover-leaver run from hire to disable.

## Start here

**[Phase 14: Identity Investigations](14-security-operations-iam-support/)**: four questions answered from the exported data.

- **[Half the sign-ins failed. Was authentication broken?](14-security-operations-iam-support/investigations/INV-01-sign-in-failures-that-were-not-failures.md)** No. 43 of 50 were normal interrupt prompts.
- **[Would enforcing MFA lock anyone out?](14-security-operations-iam-support/investigations/INV-02-would-enforcing-mfa-lock-anyone-out.md)** Read from the report-only results.
- **[Why did the pilot laptop go noncompliant?](14-security-operations-iam-support/investigations/INV-03-pilot-laptop-went-noncompliant.md)** One invalid policy value, traced and fixed.
- **[Who holds standing admin access?](14-security-operations-iam-support/investigations/INV-04-who-holds-standing-admin-access.md)** Four permanent Global Administrators, and a plan to cut that to two.

## What I built, and how far each piece went

**Built and tested.** Configured, then exercised with a real sign-in, device, or request:

| Phase | What I did | Result |
|---|---|---|
| [01 Tenant foundation](01-tenant-foundation/) | Separate admin account, two break-glass accounts, and a group that keeps break-glass out of Conditional Access | Baseline exported before any change |
| [02 Users, groups, licensing](02-users-groups-roles-licenses/) | 7 test users across Finance, HR, IT, Supply Chain and an external contractor; 15 groups; licensing assigned through groups | All 6 internal users licensed through group membership, none directly; the contractor got no license |
| [03 SSPR and auth methods](03-sspr-authentication-methods/) | SSPR scoped to a pilot group; Authenticator registration; a Temporary Access Pass for onboarding | A pilot user reset their own password end to end; the TAP was used, then removed |
| [04 Conditional Access](04-conditional-access-baseline/) | CA001 (MFA for pilot users) and CA003 (MFA for the pilot admin), both report-only | Sign-in logs show both users would have passed ([INV-02](14-security-operations-iam-support/investigations/INV-02-would-enforcing-mfa-lock-anyone-out.md)) |
| [05 Intune enrollment](05-intune-device-enrollment/) | Automatic MDM enrollment scoped to one user group | A Windows 11 laptop enrolled when the pilot user added a work account |
| [06 Intune compliance](06-intune-compliance-conditional-access/) | Windows compliance policy CMP001 on the pilot device group | Device went noncompliant; I traced it to one setting and fixed it ([INV-03](14-security-operations-iam-support/investigations/INV-03-pilot-laptop-went-noncompliant.md)) |
| [08 PIM](08-pim-privileged-access/) | Baseline of all admin roles, then an eligible (not active) Security Reader assignment | Request provisioned and notification received; activation not yet tested |
| [11 Enterprise app](11-enterprise-apps-sso/) | App registration with a custom app role, assignment required, access granted only through a group | Assignment confirmed in Graph; a user sign-in to the app wasn't tested |
| [13 Monitoring](13-identity-monitoring-reporting/) | Graph PowerShell exports of sign-ins, audits, role and app assignments, CA policies, and device posture | Summary CSVs feed the investigations in phase 14 |

**Configured, never triggered.** The policy exists, but no real event exercised it:

| Item | Why it's untested |
|---|---|
| CA002: block legacy authentication (report-only) | No legacy-protocol client ever signed in |
| CA005 / CA006: sign-in risk and user risk (report-only) | The tenant had no risk detections |
| AR001: contractor access review | Created with auto-apply off; the review never started |
| AP001: contractor access package | Created hidden and empty: no resources or policies |

**Designed only.** Planned and documented, not built:

| Item | Why |
|---|---|
| [10 Lifecycle workflows](10-lifecycle-workflows-jml/) | Graph returned 403: workflows need an Entra ID Governance license. I documented a manual joiner-mover-leaver process in its place. |
| [12 Hybrid identity](12-hybrid-identity-ad-sync/) | Sync plan, OU filtering, UPN plan, and rollback written up; no sync tool installed, since there was no on-premises domain to connect |

## How the repository is organized

- `NN-phase-name/` holds the write-up for each phase: what I set out to do, what I changed, and the result.
- `exports/` holds the Graph and Intune data behind each phase, as JSON and summary CSV files.
- `screenshots/` holds portal and device screenshots for SSPR and Intune enrollment.
- [Phase 14](14-security-operations-iam-support/) holds the investigations and the support runbooks.

## Sanitizing

This repo was made public after the lab ended. The tenant domain, account names, device details (name, serial number, MAC addresses, hardware IDs) and every object ID were replaced with placeholders. The placeholders are consistent: the same real ID always maps to the same fake one, so references between files still line up. The tenant appears as `contosolab.onmicrosoft.com`. Microsoft's public built-in role IDs were kept, and screenshots were redacted with solid black boxes.

## Tools

Microsoft Entra admin center, Intune admin center, Microsoft Graph PowerShell, PowerShell 7, Azure CLI, Git.
