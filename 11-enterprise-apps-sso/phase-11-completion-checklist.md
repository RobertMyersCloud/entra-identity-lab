# Phase 11 - Completion Checklist

## Phase Objective

Pilot Microsoft Entra enterprise applications and SSO on scoped test groups, without affecting other users.

## Completed Work

### Phase Start

- Created Phase 11 README
- Created enterprise applications and SSO design document
- Defined app access governance safety rules
- Defined pilot app scenario
- Defined group-based app assignment model

### Baseline Inventory

- Exported service principals baseline
- Exported app registrations baseline
- Exported pilot user readiness
- Exported pilot group readiness
- Confirmed baseline was inventory only
- Confirmed no app assignments were created during baseline
- Confirmed no secrets or admin consent were created during baseline

### EA001 Application

- Created app registration: EA001 - Identity Lab Portal
- Created enterprise application / service principal
- Configured sign-in audience as AzureADMyOrg
- Configured local OIDC-style redirect URI
- Created app role: Identity Lab Portal User
- Enabled app role assignment required
- Confirmed no client secret was created
- Confirmed no admin consent was granted

### EA001 Access Group

- Created security group: GRP-App-EA001-Users
- Added pilot user: test.it01@contosolab.onmicrosoft.com
- Assigned group to EA001 app role
- Validated group-based app access assignment

### Final Validation

- Confirmed app exists
- Confirmed service principal exists
- Confirmed app role assignment required is enabled
- Confirmed app role exists
- Confirmed access group exists
- Confirmed group is assigned to the app
- Confirmed pilot user is in the access group
- Confirmed no client secret was created
- Confirmed no admin consent was granted
- Confirmed no break-glass account was modified

## Final EA001 Values

| Field | Value |
|---|---|
| App display name | EA001 - Identity Lab Portal |
| Application object ID | 13319827-592d-0bd6-ed5b-466e04f51b0c |
| Application client ID | e20ddd14-1751-5dbc-1b0c-a4fcd608a6b0 |
| Service principal object ID | a5036175-a70c-eada-98e4-0d42e6a17383 |
| App role assignment required | True |
| App role display name | Identity Lab Portal User |
| App role value | IdentityLabPortal.User |
| App role ID | 2640ca11-82ed-37fb-26d3-35a7ba5a8ab3 |
| Access group | GRP-App-EA001-Users |
| Access group ID | 98c7ce65-4418-792c-11cd-301f5a3bfe4d |
| Pilot user | test.it01@contosolab.onmicrosoft.com |

## Key Evidence Files

| Evidence | Location |
|---|---|
| Phase 11 README | 11-enterprise-apps-sso/README.md |
| SSO design | 11-enterprise-apps-sso/enterprise-apps-sso-design.md |
| Baseline inventory | 11-enterprise-apps-sso/enterprise-apps-sso-baseline-inventory.md |
| EA001 app and service principal | 11-enterprise-apps-sso/ea001-application-and-service-principal.md |
| EA001 group assignment | 11-enterprise-apps-sso/ea001-group-assignment-and-app-access.md |
| EA001 final validation | 11-enterprise-apps-sso/ea001-final-validation.md |
| Service principals baseline | exports/phase-11-enterprise-apps-sso/service-principals-baseline-summary.csv |
| App registrations baseline | exports/phase-11-enterprise-apps-sso/app-registrations-baseline-summary.csv |
| EA001 app summary | exports/phase-11-enterprise-apps-sso/ea001-app-and-service-principal-summary.csv |
| EA001 group assignment summary | exports/phase-11-enterprise-apps-sso/ea001-group-assignment-summary.csv |
| EA001 final validation summary | exports/phase-11-enterprise-apps-sso/ea001-final-validation-summary.csv |

## Safety Confirmations

- No client secret was created
- No certificate was created
- No token was committed
- No password was committed
- No admin consent was granted
- No broad group was assigned
- No All Users assignment was created
- No break-glass account was modified
- Access was limited to the pilot app group

## Result

Phase 11 Enterprise Applications and SSO validation is complete.
