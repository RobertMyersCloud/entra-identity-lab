# Phase 08 - Security Reader Eligible Assignment

## Purpose

Create a controlled PIM eligible assignment for a low-risk privileged role.

## Assignment

| Field | Value |
|---|---|
| Pilot user | security.reader01@contosolab.onmicrosoft.com |
| Pilot user ID | 6e446951-d8c2-f299-5ad7-9cad51b4b52b |
| Role | Security Reader |
| Role definition ID | 5d6b6bb7-de71-4623-b4af-96380a352509 |
| Assignment type | Eligible |
| Directory scope | / |
| Duration | One year |
| Request action | adminAssign |
| Request status | Granted |
| Request ID | 71bf2e30-7dfb-9fb8-00d9-c3b02044b3e7 |
| Created date/time | 7/9/2026 5:29:13 PM |
| Completed date/time | 7/9/2026 5:31:10 PM |

## Justification

Phase 08 lab validation - assign Security Reader as eligible access through PIM.

## Verification Result

The eligibility request was granted successfully.

The role eligibility schedule instance was not visible in the follow-up query at the time of validation, so the request evidence is retained and the instance visibility result is documented as pending/not visible yet.

## Evidence Files

- exports/phase-08-pim-privileged-access/security-reader-eligible-assignment-request-body.json
- exports/phase-08-pim-privileged-access/security-reader-eligible-assignment-request-result.json
- exports/phase-08-pim-privileged-access/security-reader-eligible-assignment-request-summary.csv
- exports/phase-08-pim-privileged-access/pim-eligible-role-assignment-schedule-instances-after-security-reader.json
- exports/phase-08-pim-privileged-access/pim-eligible-role-assignment-schedule-instances-after-security-reader-summary.csv
- exports/phase-08-pim-privileged-access/security-reader-eligible-assignment-request-verification.json
- exports/phase-08-pim-privileged-access/security-reader-eligible-assignment-request-verification-summary.csv
- exports/phase-08-pim-privileged-access/security-reader-eligible-assignment-instance-verification-summary.csv

## Safety Notes

- No Global Administrator assignment was modified.
- No break-glass assignment was modified.
- No active privileged assignment was removed.
- No role was activated.
- No standing active assignment was created.
- The first PIM assignment used the low-risk Security Reader role.
- The assignment was eligible, not active.

## Result

Security Reader eligible assignment request was granted for security.reader01@contosolab.onmicrosoft.com.
