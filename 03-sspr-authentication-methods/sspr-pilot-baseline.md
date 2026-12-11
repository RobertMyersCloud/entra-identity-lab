# Phase 03 - SSPR Pilot Baseline

## SSPR Pilot Group

| Group | Purpose |
|---|---|
| GRP-SSPR-Pilot-Users | Pilot group for self-service password reset testing |

## Pilot Members

- test.finance01@contosolab.onmicrosoft.com
- test.hr01@contosolab.onmicrosoft.com
- test.it01@contosolab.onmicrosoft.com
- test.supplychain01@contosolab.onmicrosoft.com

## Evidence Files

- exports/phase-03-sspr-authentication-methods/sspr-pilot-group-members.csv
- exports/phase-03-sspr-authentication-methods/sspr-pilot-auth-methods-before-registration.csv

## Safety Notes

- Break-glass accounts were not added to the SSPR pilot group.
- No tenant-wide SSPR enforcement was configured in this step.
- Authentication method evidence was captured before user registration testing.
- No passwords, tokens, TAP codes, or secrets were committed to Git.

## Result

SSPR pilot group baseline captured successfully.
