# Phase 02 - Test User Model Summary

## Users Created or Verified

| User | Purpose |
|---|---|
| test.finance01@contosolab.onmicrosoft.com | Finance pilot user |
| test.hr01@contosolab.onmicrosoft.com | HR pilot user |
| test.it01@contosolab.onmicrosoft.com | IT pilot user |
| test.supplychain01@contosolab.onmicrosoft.com | Supply Chain pilot user |
| contractor.vendor01@contosolab.onmicrosoft.com | Contractor/access review pilot user |
| helpdesk.admin01@contosolab.onmicrosoft.com | Helpdesk admin role-model user |
| security.reader01@contosolab.onmicrosoft.com | Security reader role-model user |

## Group Membership Model

| User | Groups |
|---|---|
| test.finance01 | GRP-Finance-Users, GRP-CA-Pilot-Users |
| test.hr01 | GRP-HR-Users, GRP-CA-Pilot-Users |
| test.it01 | GRP-IT-Users, GRP-CA-Pilot-Users |
| test.supplychain01 | GRP-SupplyChain-Users, GRP-CA-Pilot-Users |
| contractor.vendor01 | GRP-Contractors, GRP-AccessReview-Pilot |
| helpdesk.admin01 | GRP-IT-Users, GRP-Role-HelpdeskAdministrators, GRP-PIM-Pilot-Admins |
| security.reader01 | GRP-IT-Users, GRP-Role-SecurityReaders, GRP-PIM-Pilot-Admins |

## Safety Notes

- Temporary passwords were stored outside the Git repository.
- No passwords were committed to Git.
- Users were created with password change required at next sign-in.
- No privileged directory roles were assigned in this step.
- Role-model groups were used only as placeholders for later PIM testing.

## Result

Phase 02 test user model created successfully.
