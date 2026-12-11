# Phase 11 - Enterprise Applications and SSO Design

## Design Position

Enterprise application access should be controlled through assignment, groups, app roles, and documented ownership.

## Key Concepts

| Area | Meaning |
|---|---|
| App registration | Application definition in Microsoft Entra ID |
| Enterprise application | Service principal instance of an application in the tenant |
| Service principal | Identity used by an application in a tenant |
| SSO | Single sign-on integration using protocols such as SAML or OpenID Connect |
| App role assignment | Assignment of a user, group, or service principal to an app role |
| Assignment required | Setting that restricts app access to assigned users or groups |

## Phase 11 Approach

| Area | Decision |
|---|---|
| First step | Baseline inventory |
| Pilot app | Lab-only app registration and enterprise app |
| Access model | Group-based assignment |
| Broad assignment | Not allowed |
| Break-glass accounts | Do not modify |
| Secrets | Do not create or commit |
| SSO validation | Design and access-control proof first |

## Safety Position

Phase 11 starts with inventory only. No application assignments, permissions, secrets, or consent changes are made during the baseline.
