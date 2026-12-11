# Phase 06 - Compliance Design

## Compliance Strategy

| Area | Decision |
|---|---|
| Platform | Windows 10 and later |
| Initial assignment | GRP-Intune-Pilot-Devices |
| Enforcement scope | Pilot device only |
| Conditional Access state | Not enforced during initial compliance validation |
| Evidence source | Intune managed device compliance state |

## Initial Pilot Policy Concept

The first compliance policy should be intentionally simple. The goal is to prove that Intune can evaluate the enrolled pilot device.

Recommended pilot checks:

- Require a password or device unlock requirement
- Require device encryption only if BitLocker is already healthy
- Avoid overly strict settings until baseline state is known

## Safety Position

Compliance must be validated before any Conditional Access policy requires compliant devices.
