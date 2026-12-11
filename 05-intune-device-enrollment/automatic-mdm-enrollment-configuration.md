# Phase 05 - Automatic MDM Enrollment Configuration

## Purpose

Configure Windows automatic MDM enrollment for pilot users before enrolling a test device.

## Portal Configuration

| Setting | Value |
|---|---|
| Admin portal | Microsoft Intune admin center |
| Enrollment area | Devices > Enrollment > Windows > Automatic enrollment |
| MDM user scope | Some |
| MDM scope group | GRP-CA-Pilot-Users |
| Disable MDM enrollment when adding work or school account on Windows | No |
| Windows Information Protection user scope | None |

## Why This Matters

Automatic MDM enrollment allows pilot users to enroll Windows devices into Microsoft Intune when the device is joined or registered with Microsoft Entra ID.

## Evidence Files

- screenshots/phase-05-intune-device-enrollment/windows-automatic-enrollment-mdm-scope.png
- screenshots/phase-05-intune-device-enrollment/windows-automatic-enrollment-save-confirmation.png

## Safety Notes

- Enrollment was scoped to pilot users only.
- MDM enrollment was not enabled for all users.
- WIP user scope remained disabled.
- No compliance-based Conditional Access policy was enabled.
- No device-compliance enforcement was configured.
- Break-glass accounts were not used.

## Result

Automatic MDM enrollment was configured for the pilot user group.
