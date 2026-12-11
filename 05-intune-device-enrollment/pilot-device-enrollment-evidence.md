# Phase 05 - Pilot Device Enrollment Evidence

## Purpose

Validate Windows pilot device enrollment into Microsoft Intune and Microsoft Entra ID.

## Pilot User

- test.hr01@contosolab.onmicrosoft.com

## Enrolled Device

| Field | Value |
|---|---|
| Device name | DESKTOP-LAB01 |
| Intune managed device ID | c1db8f57-4e83-cb7d-f84e-acee964eb7d5 |
| Entra device object ID | 794db99c-b1ef-a4df-9a13-e705bc6d753d |
| Shared device ID | ad4d8e5c-7b93-2f61-fd9c-e6395b730751 |
| Operating system | Windows |

## Evidence Files

- exports/phase-05-intune-device-enrollment/intune-managed-devices-after-enrollment.json
- exports/phase-05-intune-device-enrollment/intune-managed-devices-after-enrollment-summary.csv
- exports/phase-05-intune-device-enrollment/entra-devices-after-enrollment.json
- exports/phase-05-intune-device-enrollment/entra-devices-after-enrollment-summary.csv
- screenshots/phase-05-intune-device-enrollment/windows-device-registering-test-hr01.png
- screenshots/phase-05-intune-device-enrollment/windows-access-work-school-connected.png
- screenshots/phase-05-intune-device-enrollment/windows-access-work-school-info-sync.png

## Validation

The device appeared in Microsoft Intune managed devices and Microsoft Entra devices.

The Intune AzureAdDeviceId matched the Microsoft Entra DeviceId:

- ad4d8e5c-7b93-2f61-fd9c-e6395b730751

## Safety Notes

- Enrollment was performed with a pilot user.
- No compliance policy was enforced.
- No Conditional Access device-compliance enforcement was enabled.
- No wipe, retire, or reset action was performed.
- Break-glass accounts were not used.

## Result

Pilot Windows device enrollment was successfully validated.
