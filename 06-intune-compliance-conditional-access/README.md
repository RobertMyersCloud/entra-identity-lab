# Phase 06 - Intune Compliance and Conditional Access

## Objective

Create and validate a pilot Intune compliance baseline before using device compliance in Conditional Access.

## Scope

This phase covers:

- Intune compliance policy baseline inventory
- Managed device compliance state review
- Pilot Windows compliance policy design
- Pilot compliance policy assignment
- Device sync and compliance evaluation
- Compliance evidence export
- Conditional Access device-compliance planning

## Safety Rules

- Do not enforce compliance-based Conditional Access until the device compliance result is known
- Use pilot device group targeting only
- Do not assign compliance policies tenant-wide
- Do not create destructive device actions
- Do not wipe, retire, reset, or lock devices
- Keep Conditional Access enforcement disabled or report-only during validation

## Pilot Device

| Field | Value |
|---|---|
| Device name | DESKTOP-LAB01 |
| Pilot user | test.hr01@contosolab.onmicrosoft.com |
| Device group | GRP-Intune-Pilot-Devices |
| Shared device ID | ad4d8e5c-7b93-2f61-fd9c-e6395b730751 |

## Result

Tenant will have documented Intune compliance validation before any compliance-based Conditional Access enforcement.
