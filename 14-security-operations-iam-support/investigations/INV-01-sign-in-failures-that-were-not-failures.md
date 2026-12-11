# INV-01: Sign-in "failures" that weren't failures

## Question

A pull of the tenant's 100 most recent sign-ins showed 50 with a non-zero error code. At face value, half of all sign-ins were failing. Was something wrong with authentication?

## Evidence

- [`signins-dashboard-summary.csv`](../../exports/phase-13-identity-monitoring-reporting/signins-dashboard-summary.csv): 100 sign-ins from 7/7/2026 to 7/9/2026, across 3 accounts (lab.admin, test.hr01, helpdesk.admin01)
- [`directory-audits-dashboard-summary.csv`](../../exports/phase-13-identity-monitoring-reporting/directory-audits-dashboard-summary.csv): the same window's directory changes

## What I found

I grouped the 50 non-zero sign-ins by error code, then checked whether the same account had a successful sign-in within two minutes afterward.

| Code | Meaning | Count | Followed by success within 2 min |
|---|---|---|---|
| 50199 | Confirmation prompt for an interactive native-client sign-in | 28 | 28 |
| 65001 | App needed consent for the permissions it asked for | 13 | 13 |
| 50140 | "Stay signed in?" prompt | 2 | 2 |
| 50126 | Wrong username or password | 5 | 3 |
| 50055 | Password expired | 2 | 2 |

**43 of the 50 weren't failures.** Codes 50199, 65001 and 50140 are interrupts: Entra stops the sign-in to ask the user something, and the next attempt succeeds. Every one of them was followed by a success. Almost all came from my admin account running Microsoft Graph PowerShell, which prompts for confirmation and consent on interactive sign-in.

The consent interrupts line up with the audit log. For example, a 65001 at 8:39:16 PM on 7/9 is followed by a "Consent to application" audit event for Microsoft Graph Command Line Tools at 8:39:19 PM and a successful sign-in at 8:39:20 PM.

**7 were real authentication failures:**

- **test.hr01, 7/7, 10:42 PM:** two wrong-password attempts, then an expired password, then success at 10:43 PM. This was a new account's first sign-in on the pilot laptop: the temporary password was mistyped, then had to be changed. The device enrolled in Intune at 10:43 PM, right after.
- **helpdesk.admin01, 7/7, 9:55 PM:** expired password on first sign-in, then success after the change.
- **lab.admin, 7/7 and 7/9:** three wrong-password attempts. The two on 7/9 at 4:17 PM came back to back. The next attempt, at 4:19 PM, got past the password and stopped at a consent prompt (65001), so the password was right by then.

## Conclusion

Authentication was working. The 50% "failure rate" came from counting every non-zero code as a failure. The actual failure count was 7, all wrong or expired passwords on accounts I was setting up, and each account got past the password on a later attempt.

## What I'd change in production

A sign-in failure report should exclude interrupt codes (50199, 65001, 50140 and similar), or the failure numbers are inflated and real problems get lost in the noise. Repeated 50126 on one account with no success afterward is the pattern worth an alert.
