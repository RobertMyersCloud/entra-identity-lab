# Phase 08 - Privileged Access Design

## Design Position

Privileged access must be temporary, documented, and based on least privilege.

## Access Types

| Access Type | Meaning | Lab Position |
|---|---|---|
| Active assignment | User has role available without activation | Avoid unless required |
| Eligible assignment | User can activate role when needed | Preferred |
| Standing access | Persistent privileged access | Minimize |
| Just-in-time access | Temporary access after activation | Preferred |

## Initial Lab Approach

| Area | Decision |
|---|---|
| First step | Baseline inventory only |
| Target users | PIM pilot admin accounts |
| Break-glass accounts | Do not modify |
| Global Administrator | Do not modify |
| Preferred test role | Security Reader |
| Assignment type | Eligible first |
| Enforcement | No destructive changes |

## Safety Position

Phase 08 starts with inventory only. No privileged role assignment changes will be made until baseline evidence is captured.
