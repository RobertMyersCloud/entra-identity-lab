# Phase 01 - Tenant Foundation

## Objective

Build a safe Microsoft Entra ID tenant foundation before creating Conditional Access policies, privileged access workflows, Intune enrollment, or automation.

## Scope

This phase documents and validates:

- Tenant-native admin access
- Break-glass accounts
- Existing users
- Existing groups
- Existing directory roles
- Existing licenses
- Initial safety controls
- Change-control rules for the lab

## Safety Rules

- Do not create Conditional Access policies until break-glass access is verified
- Do not lock down all users at once
- Use pilot groups before tenant-wide policy deployment
- Document every major tenant change
- Keep at least two emergency access accounts
- Do not store passwords, recovery keys, tokens, or secrets in Git

## Result

Tenant is ready for identity governance, Conditional Access, PIM, Intune, and automation labs.
