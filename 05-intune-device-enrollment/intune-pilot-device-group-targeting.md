# Phase 05 - Intune Pilot Device Group Targeting

## Purpose

Add the enrolled Windows pilot device to the Intune pilot device targeting group.

## Device

| Field | Value |
|---|---|
| Device name | DESKTOP-LAB01 |
| Entra device object ID | 794db99c-b1ef-a4df-9a13-e705bc6d753d |
| Device ID | ad4d8e5c-7b93-2f61-fd9c-e6395b730751 |

## Target Group

| Field | Value |
|---|---|
| Group name | GRP-Intune-Pilot-Devices |
| Purpose | Pilot device targeting for Intune policies |

## Evidence Files

- exports/phase-05-intune-device-enrollment/intune-pilot-device-group-addition.csv
- exports/phase-05-intune-device-enrollment/intune-pilot-device-group-membership.csv

## Safety Notes

- Device targeting was limited to the pilot device group.
- No compliance policy was enforced.
- No Conditional Access device-compliance enforcement was enabled.
- No wipe, retire, or reset action was performed.
- Break-glass accounts were not used.

## Result

The enrolled Windows device was added to the Intune pilot device targeting group.
