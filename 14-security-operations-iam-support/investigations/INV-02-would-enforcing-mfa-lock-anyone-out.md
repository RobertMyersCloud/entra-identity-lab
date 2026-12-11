# INV-02: Would enforcing the MFA policies lock anyone out?

## Question

CA001 (require MFA for pilot users) and CA003 (require MFA for the pilot admin) were running in report-only mode. Before switching either one to On, I wanted to know what enforcement would have done to the people in scope.

## Evidence

- [`ca001-test-it01-signin-evidence.csv`](../../exports/phase-04-conditional-access-baseline/ca001-test-it01-signin-evidence.csv): CA001's result on test.it01's sign-ins
- [`ca003-helpdesk-admin01-signin-evidence.csv`](../../exports/phase-04-conditional-access-baseline/ca003-helpdesk-admin01-signin-evidence.csv): CA003's result on helpdesk.admin01's sign-ins
- [`conditional-access-dashboard-summary.csv`](../../exports/phase-13-identity-monitoring-reporting/conditional-access-dashboard-summary.csv): state and targeting for all five policies

## What I found

Both users show the same two-step pattern:

| User | Policy | Time | Sign-in result | Report-only result |
|---|---|---|---|---|
| test.it01 | CA001 | 7/7 4:31 PM | 50055, password expired | `reportOnlyInterrupted` |
| test.it01 | CA001 | 7/7 4:32 PM | Success | `reportOnlySuccess` |
| helpdesk.admin01 | CA003 | 7/7 9:55 PM | 50055, password expired | `reportOnlyInterrupted` |
| helpdesk.admin01 | CA003 | 7/7 9:57 PM | Success | `reportOnlySuccess` |

- **`reportOnlyInterrupted`** means the policy would have required MFA, but the sign-in stopped first (here, at the expired password), so there was no outcome to grade.
- **`reportOnlySuccess`** means the user met the policy: they completed MFA, so enforcement would have let them in.
- **"Conditional Access status: notApplied"** on these sign-ins is expected. Report-only policies never change the real result. The would-be result only shows in the policy details.

Both accounts were registered for MFA beforehand (Microsoft Authenticator push plus a one-time passcode), which is why they passed.

## Conclusion

Enforcing CA001 and CA003 would not have locked out either pilot user. Both completed MFA when the policy asked for it.

## Limits

- **Small sample:** this is two users, so it shows the policies behave as designed. It doesn't show readiness for a larger group. Before widening scope, I'd check the MFA registration report for every user being added, since an unregistered user is who enforcement would block.
- **Untested policies:** CA002 (block legacy authentication) had no legacy-protocol sign-ins to evaluate, so its impact is untested. CA005 and CA006 (sign-in and user risk) never triggered, because the tenant had no risk detections.
- **Exclusions:** all five policies exclude the break-glass group, so emergency access survives a bad policy.
