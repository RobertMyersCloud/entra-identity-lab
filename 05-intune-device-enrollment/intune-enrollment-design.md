# Phase 05 - Intune Enrollment Design

## Enrollment Strategy

| Area | Decision |
|---|---|
| Enrollment type | Windows user-driven enrollment |
| Initial scope | Pilot users and pilot devices |
| User enrollment scope | Pilot users first |
| Device targeting | GRP-Intune-Pilot-Devices |
| Compliance enforcement | Deferred to Phase 06 |
| Conditional Access enforcement | Deferred until compliance evidence exists |

## Pilot Groups

| Group | Purpose |
|---|---|
| GRP-CA-Pilot-Users | User pilot group available for enrollment testing |
| GRP-Intune-Pilot-Devices | Device pilot group for Intune targeting |
| GRP-CA-Exclude-BreakGlass | Emergency accounts excluded from Conditional Access enforcement |

## Safety Position

This phase validates enrollment first. Compliance policies and Conditional Access device-compliance enforcement are handled in later phases.
