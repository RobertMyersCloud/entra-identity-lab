# Phase 06 - Compliance Baseline Inventory

## Purpose

Capture Intune compliance policy, managed device compliance, and pilot device group baseline evidence before creating a new compliance policy.

## Evidence Files

- exports/phase-06-intune-compliance-conditional-access/compliance-policies-baseline.json
- exports/phase-06-intune-compliance-conditional-access/compliance-policies-baseline-summary.csv
- exports/phase-06-intune-compliance-conditional-access/managed-device-compliance-baseline.json
- exports/phase-06-intune-compliance-conditional-access/managed-device-compliance-baseline-summary.csv
- exports/phase-06-intune-compliance-conditional-access/pilot-device-group-baseline-summary.csv

## Baseline Areas

| Area | Purpose |
|---|---|
| Compliance policies | Identify existing Intune compliance policies |
| Managed device compliance | Capture current compliance state of enrolled devices |
| Pilot device group | Confirm target device group membership before assignment |

## Pilot Device

| Field | Value |
|---|---|
| Device name | DESKTOP-LAB01 |
| Device group | GRP-Intune-Pilot-Devices |
| Shared device ID | ad4d8e5c-7b93-2f61-fd9c-e6395b730751 |

## Safety Notes

- This step was inventory only.
- No compliance policy was created.
- No compliance policy was assigned.
- No Conditional Access policy was enforced.
- No wipe, retire, reset, or destructive action was performed.

## Result

Compliance baseline inventory was captured before pilot compliance policy creation.
