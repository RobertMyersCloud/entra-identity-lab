# Phase 11 - EA001 Application and Service Principal

## Purpose

Create a safe pilot app registration and enterprise application for Phase 11 Enterprise Applications and SSO validation.

## Application

| Field | Value |
|---|---|
| App display name | EA001 - Identity Lab Portal |
| Application object ID | 13319827-592d-0bd6-ed5b-466e04f51b0c |
| Application client ID | e20ddd14-1751-5dbc-1b0c-a4fcd608a6b0 |
| Sign-in audience | AzureADMyOrg |
| Redirect URI | https://localhost:8443/signin-oidc |
| App create result | Created |

## Enterprise Application / Service Principal

| Field | Value |
|---|---|
| Service principal object ID | a5036175-a70c-eada-98e4-0d42e6a17383 |
| App role assignment required | True |
| Service principal result | Created |

## Security Position

| Control | Result |
|---|---|
| Client secret created | No |
| Admin consent granted | No |
| Broad assignment used | No |
| Break-glass modified | No |

## Why This Matters

This validates the relationship between an app registration and an enterprise application / service principal while keeping access controlled through assignment requirements.

## Evidence Files

- exports/phase-11-enterprise-apps-sso/ea001-application-registration-request-body.json
- exports/phase-11-enterprise-apps-sso/ea001-application-registration.json
- exports/phase-11-enterprise-apps-sso/ea001-service-principal-request-body.json
- exports/phase-11-enterprise-apps-sso/ea001-service-principal-assignment-required-request-body.json
- exports/phase-11-enterprise-apps-sso/ea001-service-principal.json
- exports/phase-11-enterprise-apps-sso/ea001-app-and-service-principal-summary.csv

## Safety Notes

- No client secret was created.
- No certificate was created.
- No token was committed.
- No password was committed.
- No admin consent was granted.
- No user or group was assigned yet.
- No break-glass account was modified.

## Result

EA001 application registration and enterprise application service principal were created safely with assignment required enabled.
