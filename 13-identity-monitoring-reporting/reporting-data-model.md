# Phase 13 - Reporting Data Model

## Purpose

Define the reporting entities and dashboard-ready data files for identity monitoring.

## Reporting Entities

| Entity | Description |
|---|---|
| Sign-in event | Authentication activity from Microsoft Entra sign-in logs |
| Audit event | Identity configuration activity from Microsoft Entra audit logs |
| User registration state | MFA, SSPR, and authentication registration readiness |
| Role assignment | Directory role assignment and privileged access evidence |
| App assignment | Enterprise application access assignment evidence |
| Conditional Access policy | Policy state, mode, and control evidence |
| Device posture | Device join, management, and compliance evidence |

## Dashboard Export Pattern

Each reporting area should produce:

1. Raw JSON export
2. Clean CSV summary
3. Markdown evidence document
4. Dashboard-ready file naming
5. Commit with clear message

## Naming Standard

| Data Type | Example |
|---|---|
| Raw JSON | Kept local, not published |
| CSV summary | exports/phase-13-identity-monitoring-reporting/signins-dashboard-summary.csv |
| Markdown evidence | 13-identity-monitoring-reporting/signins-and-directory-audits-report.md |

## Analyst Rules

- Keep raw data separate from summaries
- Do not expose secrets
- Do not commit tokens
- Preserve timestamps
- Preserve object IDs where useful
- Summarize findings in plain English
- Make CSV files dashboard-ready

## Result

Phase 13 reporting data model is documented.
