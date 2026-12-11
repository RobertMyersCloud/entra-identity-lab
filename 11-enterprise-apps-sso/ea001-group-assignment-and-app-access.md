# Phase 11 - EA001 Group Assignment and App Access

## Purpose

Create a controlled app access group, add a pilot user, and assign the group to the EA001 enterprise application app role.

## Application

| Field | Value |
|---|---|
| App display name | EA001 - Identity Lab Portal |
| Application client ID | e20ddd14-1751-5dbc-1b0c-a4fcd608a6b0 |
| Service principal object ID | a5036175-a70c-eada-98e4-0d42e6a17383 |
| App role assignment required | True |

## App Role

| Field | Value |
|---|---|
| App role display name | Identity Lab Portal User |
| App role value | IdentityLabPortal.User |
| App role ID | 2640ca11-82ed-37fb-26d3-35a7ba5a8ab3 |

## Access Group

| Field | Value |
|---|---|
| Group name | GRP-App-EA001-Users |
| Group ID | 98c7ce65-4418-792c-11cd-301f5a3bfe4d |
| Group create result | Created |
| Pilot user | test.it01@contosolab.onmicrosoft.com |
| Member add result | Added |
| Assignment result | Created |

## Security Position

| Control | Result |
|---|---|
| Access model | Group-based assignment |
| Broad assignment used | No |
| All Users assigned | No |
| Client secret created | No |
| Admin consent granted | No |
| Break-glass modified | No |

## Why This Matters

This validates enterprise application access governance using group-based assignment instead of direct broad access.

The enterprise application requires assignment, and access is controlled by membership in GRP-App-EA001-Users.

## Evidence Files

- exports/phase-11-enterprise-apps-sso/ea001-access-group-request-body.json
- exports/phase-11-enterprise-apps-sso/ea001-access-group-member-add-request-body.json
- exports/phase-11-enterprise-apps-sso/ea001-group-app-role-assignment-request-body.json
- exports/phase-11-enterprise-apps-sso/ea001-app-role-assignments.json
- exports/phase-11-enterprise-apps-sso/ea001-app-role-assignments-summary.csv
- exports/phase-11-enterprise-apps-sso/ea001-access-group-members.json
- exports/phase-11-enterprise-apps-sso/ea001-access-group-members-summary.csv
- exports/phase-11-enterprise-apps-sso/ea001-group-assignment-summary.csv

## Safety Notes

- Only the pilot app group was assigned.
- Only the pilot user was added to the app group.
- No broad group was assigned.
- No client secret was created.
- No admin consent was granted.
- No break-glass account was modified.

## Result

EA001 group-based app assignment was created safely and validated.
