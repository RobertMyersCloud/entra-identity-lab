# INV-04: Who holds standing admin access?

## Question

Before using Privileged Identity Management (PIM), I needed to know who already held admin roles, and whether any of that access was more than the job required.

## Evidence

- [`pim-active-role-assignment-schedule-instances-baseline-summary.csv`](../../exports/phase-08-pim-privileged-access/pim-active-role-assignment-schedule-instances-baseline-summary.csv): every active role assignment at baseline
- [`pim-eligible-role-assignment-schedule-instances-baseline-summary.csv`](../../exports/phase-08-pim-privileged-access/pim-eligible-role-assignment-schedule-instances-baseline-summary.csv): eligible assignments at baseline
- [`security-reader-final-pim-check-summary.csv`](../../exports/phase-08-pim-privileged-access/security-reader-final-pim-check-summary.csv): the first eligible assignment I created
- Full write-up: [baseline findings](../../08-pim-privileged-access/privileged-access-baseline-findings.md), [eligible assignment](../../08-pim-privileged-access/security-reader-eligible-assignment.md)

## What I found

The tenant had **29 active role assignments and zero eligible ones**. Every admin role was permanent: assigned directly, with no end date.

| Account | What it is | Active roles | Global Administrator |
|---|---|---|---|
| Lab Owner | External account the tenant was created under | 22 | Yes |
| BG-Admin-01 | Break-glass account | 3 | Yes |
| bg-admin-02 | Break-glass account | 3 | Yes |
| Lab Admin | My day-to-day admin account | 1 | Yes |

- **Four standing Global Administrators.** The two break-glass accounts are supposed to be standing; that's what they're for, and both are excluded from Conditional Access so they work in an emergency. The other two aren't.
- **Lab Owner held 22 of the 29 assignments.** The account that creates a tenant starts as Global Administrator. Over time it collected 21 more roles, including Attribute Assignment Administrator, Fabric Administrator and Edge Administrator, none of which it needed for daily work. It's also an external identity, so the tenant's top-level access depended on an account from outside the directory.
- **Lab Admin used Global Administrator for daily work.** That account made 84 of the 100 sign-ins in the export (7/7 to 7/9), 83 of them through Microsoft Graph PowerShell, with full tenant control the whole time.

## What I did

I started the move to just-in-time access with the lowest-risk change: an **eligible** (not active) Security Reader assignment for security.reader01. The request provisioned, the eligible schedule and instance both showed up in Graph, and the PIM notification email arrived. I didn't activate the role during this phase, so the activation step itself is still untested.

## What I'd do next

The tenant expired before I finished this, so these steps are the plan, not completed work:

1. **Prove the break-glass accounts work.** Sign in with each one and confirm it can manage roles, before removing anyone else's access.
2. **Strip Lab Owner down.** Remove its 21 extra roles, then remove Global Administrator once break-glass is confirmed.
3. **Make Lab Admin eligible.** Convert its Global Administrator assignment to eligible in PIM, with MFA and a justification required on activation, and a short activation window.
4. **Re-run the baseline export.** The target is 2 standing Global Administrators (break-glass only) and every other admin role eligible.
