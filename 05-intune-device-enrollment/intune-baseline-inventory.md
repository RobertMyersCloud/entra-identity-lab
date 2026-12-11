# Phase 05 - Intune Baseline Inventory

## Purpose

Capture Microsoft Intune and Microsoft Entra device baseline evidence before enrolling pilot devices.

## Evidence Files

- exports/phase-05-intune-device-enrollment/intune-managed-devices-baseline.json
- exports/phase-05-intune-device-enrollment/intune-managed-devices-baseline-summary.csv
- exports/phase-05-intune-device-enrollment/entra-devices-baseline.json
- exports/phase-05-intune-device-enrollment/entra-devices-baseline-summary.csv
- exports/phase-05-intune-device-enrollment/intune-device-enrollment-configurations-baseline.json
- exports/phase-05-intune-device-enrollment/intune-device-enrollment-configurations-baseline-summary.csv

## Baseline Areas

| Area | Purpose |
|---|---|
| Intune managed devices | Identify devices already enrolled in Intune |
| Microsoft Entra devices | Identify devices already registered or joined |
| Enrollment configurations | Identify existing Intune enrollment configuration state |

## Safety Notes

- This step was inventory only.
- No devices were enrolled.
- No devices were wiped.
- No compliance policies were created.
- No Conditional Access device-compliance enforcement was enabled.

## Result

Intune and Microsoft Entra device baseline inventory was captured before pilot enrollment.
