# Phase 14: Identity Investigations

After building the tenant in phases 01–13, I went back through the exported data with support and security questions in mind. Each investigation starts with a question, works only from exported evidence, and says where that evidence runs out.

## Investigations

| # | Question | What the evidence showed |
|---|---|---|
| [INV-01](investigations/INV-01-sign-in-failures-that-were-not-failures.md) | Half the sign-ins failed. Was authentication broken? | No. 43 of the 50 were normal interrupt prompts; 7 were wrong or expired passwords on new accounts. |
| [INV-02](investigations/INV-02-would-enforcing-mfa-lock-anyone-out.md) | Would turning on the MFA policies lock anyone out? | Not the pilot users. Both completed MFA when the report-only policy asked for it. |
| [INV-03](investigations/INV-03-pilot-laptop-went-noncompliant.md) | Why did the pilot laptop go noncompliant? | One invalid setting in the compliance policy. Fixed by changing 0 to 1; the device went compliant. |
| [INV-04](investigations/INV-04-who-holds-standing-admin-access.md) | Who holds standing admin access? | Four permanent Global Administrators, including an external account holding 22 roles. |

## Runbooks

These are the steps I follow for each kind of request, with the evidence to check and the changes not to make without approval.

| Runbook | Use it when |
|---|---|
| [Sign-in failure](runbooks/runbook-sign-in-failure-investigation.md) | A user can't sign in |
| [MFA registration](runbooks/runbook-mfa-registration-support-review.md) | A user isn't set up for MFA or SSPR |
| [Conditional Access impact](runbooks/runbook-conditional-access-impact-review.md) | A policy may be blocking or prompting someone |
| [Enterprise app access](runbooks/runbook-enterprise-app-access-troubleshooting.md) | A user can't open an assigned app |
| [Device compliance](runbooks/runbook-device-compliance-access-review.md) | A device shows noncompliant |
| [Privileged role review](runbooks/runbook-privileged-role-visibility-review.md) | Someone asks who has admin access |
| [Risk-based access](runbooks/runbook-risk-based-access-investigation.md) | A risky sign-in or risky user is flagged |
| [Incident summary](runbooks/runbook-executive-incident-summary.md) | Leadership needs a short write-up |

The support flow behind all of them is in the [operating model](iam-support-operating-model.md).

## Ground rules

- Find the cause in the evidence before changing anything.
- Don't disable Conditional Access, remove MFA, or touch break-glass accounts to fix one user's problem.
- Say what the data can't show. Several policies here never had a real event to evaluate, and the investigations say so.
