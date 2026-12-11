# Phase 05 - Completion Checklist

## Phase Objective

Configure and validate Microsoft Intune device enrollment using a safe pilot approach.

## Completed Work

### Intune Baseline

- Created Phase 05 documentation
- Exported Intune managed device baseline
- Exported Microsoft Entra device baseline
- Exported Intune enrollment configuration baseline
- Confirmed no Intune managed devices existed before enrollment
- Confirmed no Microsoft Entra devices existed before enrollment

### Automatic MDM Enrollment

- Configured Windows automatic MDM enrollment
- Set MDM user scope to Some
- Scoped MDM enrollment to GRP-CA-Pilot-Users
- Confirmed MDM enrollment was not enabled for all users
- Confirmed WIP user scope was corrected and documented
- Captured portal screenshots and save confirmation

### Pilot Device Enrollment

- Enrolled Windows device using pilot user test.hr01
- Captured Windows registration and work/school account screenshots
- Verified device appeared in Microsoft Intune managed devices
- Verified device appeared in Microsoft Entra devices
- Confirmed Intune AzureAdDeviceId matched Entra DeviceId

### Device Targeting

- Added enrolled device to GRP-Intune-Pilot-Devices
- Exported device group addition evidence
- Exported device group membership evidence

## Enrolled Device

| Field | Value |
|---|---|
| Device name | DESKTOP-LAB01 |
| Pilot user | test.hr01@contosolab.onmicrosoft.com |
| Intune managed device ID | c1db8f57-4e83-cb7d-f84e-acee964eb7d5 |
| Entra device object ID | 794db99c-b1ef-a4df-9a13-e705bc6d753d |
| Shared device ID | ad4d8e5c-7b93-2f61-fd9c-e6395b730751 |
| Device group | GRP-Intune-Pilot-Devices |

## Key Evidence Files

| Evidence | Location |
|---|---|
| Intune baseline | exports/phase-05-intune-device-enrollment/intune-managed-devices-baseline-summary.csv |
| Entra device baseline | exports/phase-05-intune-device-enrollment/entra-devices-baseline-summary.csv |
| Enrollment configuration baseline | exports/phase-05-intune-device-enrollment/intune-device-enrollment-configurations-baseline-summary.csv |
| Automatic MDM enrollment screenshots | screenshots/phase-05-intune-device-enrollment/ |
| Intune device after enrollment | exports/phase-05-intune-device-enrollment/intune-managed-devices-after-enrollment-summary.csv |
| Entra device after enrollment | exports/phase-05-intune-device-enrollment/entra-devices-after-enrollment-summary.csv |
| Pilot device group addition | exports/phase-05-intune-device-enrollment/intune-pilot-device-group-addition.csv |
| Pilot device group membership | exports/phase-05-intune-device-enrollment/intune-pilot-device-group-membership.csv |

## Safety Confirmations

- Enrollment was scoped to pilot users
- MDM enrollment was not enabled for all users
- Device targeting was limited to the pilot device group
- No compliance policy was enforced
- No Conditional Access device-compliance enforcement was enabled
- No wipe, retire, reset, or destructive action was performed
- Break-glass accounts were not used

## Result

Phase 05 Intune Device Enrollment validation is complete.
