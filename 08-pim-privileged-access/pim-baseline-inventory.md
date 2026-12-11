# Phase 08 - PIM Baseline Inventory

## Purpose

Capture Privileged Identity Management and privileged role assignment baseline evidence before making any privileged access changes.

## Evidence Files

- exports/phase-08-pim-privileged-access/entra-role-definitions-baseline.json
- exports/phase-08-pim-privileged-access/entra-role-definitions-baseline-summary.csv
- exports/phase-08-pim-privileged-access/pim-active-role-assignment-schedule-instances-baseline.json
- exports/phase-08-pim-privileged-access/pim-active-role-assignment-schedule-instances-baseline-summary.csv
- exports/phase-08-pim-privileged-access/pim-eligible-role-assignment-schedule-instances-baseline.json
- exports/phase-08-pim-privileged-access/pim-eligible-role-assignment-schedule-instances-baseline-summary.csv
- exports/phase-08-pim-privileged-access/pim-pilot-group-readiness-baseline.csv

## Baseline Areas

| Area | Purpose |
|---|---|
| Role definitions | Identify available Microsoft Entra roles |
| Active assignments | Identify current standing or active privileged access |
| Eligible assignments | Identify current PIM eligible assignments |
| Pilot groups | Confirm safe PIM test users and break-glass accounts |

## Safety Notes

- This step was inventory only.
- No privileged role assignments were created.
- No privileged role assignments were removed.
- No role was activated.
- No Global Administrator assignment was modified.
- No break-glass account was modified.

## Result

PIM and privileged access baseline inventory was captured.
