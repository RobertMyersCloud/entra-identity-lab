# Phase 06 - Compliance-Based Conditional Access Planning

## Purpose

Document the safe Conditional Access planning position after validating Intune device compliance with CMP001.

## Current Compliance Validation

| Area | Result |
|---|---|
| Pilot compliance policy | CMP001 - Windows Pilot Compliance - Password Required |
| Pilot device | DESKTOP-LAB01 |
| Pilot user | test.hr01@contosolab.onmicrosoft.com |
| Device group | GRP-Intune-Pilot-Devices |
| Final device compliance state | compliant |
| Setting-level validation | Passed after policy tuning |

## Important Decision

No compliance-based Conditional Access enforcement will be enabled during this step.

The lab has validated that Intune can evaluate the pilot device and report compliance. The next safe Conditional Access step would be a report-only policy before any enforcement.

## Future Candidate Policy

| Field | Planned Value |
|---|---|
| Policy name | CA004 - Pilot Require Compliant Device - Report Only |
| Initial state | Report-only |
| Target users | GRP-CA-Pilot-Users |
| Exclusions | GRP-CA-Exclude-BreakGlass |
| Cloud apps | All cloud apps or selected pilot app |
| Grant control | Require device to be marked as compliant |
| Enforcement | Deferred until report-only evidence is reviewed |

## Required Safety Controls Before Enforcement

- Confirm break-glass accounts are excluded
- Confirm policy starts in report-only mode
- Confirm pilot users can still authenticate
- Confirm pilot device remains compliant
- Capture sign-in log evidence
- Review Conditional Access report-only result
- Do not move to enforcement until report-only behavior is understood

## Current Decision

Compliance-based Conditional Access is planned but not enforced.

## Safety Notes

- No Conditional Access device-compliance policy was created in enforced mode.
- No user was blocked.
- No break-glass account was targeted.
- No destructive device action was performed.
- Device compliance validation was completed before any access enforcement decision.

## Result

Phase 06 has established a safe foundation for a future report-only compliant-device Conditional Access policy.
