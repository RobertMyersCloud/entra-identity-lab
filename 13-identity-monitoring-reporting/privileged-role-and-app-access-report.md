# Phase 13 - Privileged Role and Enterprise App Access Report

## Purpose

Export Microsoft Entra privileged role assignments and enterprise application assignments into dashboard-ready reporting files.

## Export Status

| Area | Result |
|---|---|
| Directory role export | Success |
| Enterprise app assignment export | Success |
| Directory role assignments returned | 29 |
| Enterprise app assignments returned | 1 |
| Role export error count | 0 |

## Role Export Notes

The first role export method returned a BadRequest.

A safer fallback method was used by enumerating directory roles and role members with per-role error handling.

The fallback method completed successfully.

## Privileged Access Monitoring Value

This report supports review of:

- Which roles are active in the tenant
- Which users are assigned privileged roles
- Whether break-glass accounts have expected administrative roles
- Whether high-impact roles such as Global Administrator and Security Administrator are visible
- Whether role reporting can be used for periodic access review

## Enterprise App Access Monitoring Value

This report supports review of:

- Enterprise applications with assignments
- Assigned users or groups
- Principal type
- App role assignment requirement status
- App role display names where available

## Dashboard Files

| File | Purpose |
|---|---|
| exports/phase-13-identity-monitoring-reporting/directory-role-assignments-dashboard-summary.csv | Privileged role dashboard source |
| exports/phase-13-identity-monitoring-reporting/enterprise-app-assignments-dashboard-summary.csv | Enterprise app assignment dashboard source |
| exports/phase-13-identity-monitoring-reporting/access-reporting-metrics.csv | Summary metrics for executive reporting |

## Local Raw Files

Raw role, service principal, and error exports were generated locally for analysis only.

They should be treated as sensitive operational evidence and should not be pushed to a public portfolio without review.

## Safety Notes

- This step was read-only.
- No role assignments were modified.
- No users were modified.
- No groups were modified.
- No application assignments were modified.
- No service principals were modified.
- No secrets were created.
- Device codes, tokens, passwords, and recovery codes were not committed.

## Result

Privileged role and enterprise app assignment reporting was captured and converted into dashboard-ready summaries.
