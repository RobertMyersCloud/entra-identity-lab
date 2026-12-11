# Phase 13 - Sign-In and Directory Audit Report

## Purpose

Export Microsoft Entra sign-in and directory audit evidence into dashboard-ready reporting files.

## Export Status

| Area | Result |
|---|---|
| Sign-in export | Success |
| Directory audit export | Success |
| Export lookback window | Last 30 days |
| Start time UTC | 2026-06-09T22:27:14Z |

## Sign-In Monitoring

The sign-in export captured recent Microsoft Entra authentication activity.

The dashboard summary supports review of:

- Sign-in timestamp
- User principal name
- Application name
- Client app used
- Conditional Access status
- Aggregated risk level
- Risk state
- Status error code

## Directory Audit Monitoring

The directory audit export captured recent Microsoft Entra configuration activity.

The sample audit activity included:

- Consent to application
- Delegated permission grant changes
- App role assignment to group
- Group membership changes
- Group creation
- Service principal creation and update
- Application creation
- Certificates and secrets management event

## Dashboard Files

| File | Purpose |
|---|---|
| exports/phase-13-identity-monitoring-reporting/monitoring-export-status.csv | Export status |
| exports/phase-13-identity-monitoring-reporting/signins-dashboard-summary.csv | Sanitized sign-in dashboard source |
| exports/phase-13-identity-monitoring-reporting/directory-audits-dashboard-summary.csv | Sanitized directory audit dashboard source |

## Local Raw Files

The raw JSON exports and full CSV files were generated locally for analysis.

They should be treated as sensitive operational evidence and should not be pushed to a public portfolio without review.

## Safety Notes

- This step was read-only.
- No users were modified.
- No groups were modified.
- No policies were modified.
- No app assignments were modified.
- No role assignments were modified.
- No secrets were created.
- Device codes, tokens, passwords, and recovery codes were not committed.

## Result

Sign-in and directory audit monitoring exports were captured and converted into dashboard-ready summaries.
