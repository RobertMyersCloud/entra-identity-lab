# Phase 02 - Users, Groups, Roles, and Licensing

## Objective

Build a structured Microsoft Entra ID identity model for users, groups, roles, and license planning.

## Scope

This phase covers:

- User naming standards
- Group naming standards
- Department/security groups
- Role-based access groups
- License inventory review
- Pilot user model
- Admin role model
- Evidence exports

## Safety Rules

- Do not assign tenant-wide policies yet
- Do not assign unnecessary privileged roles
- Use groups for access control where possible
- Keep break-glass accounts separate from normal admin workflows
- Do not store passwords, secrets, tokens, or recovery keys in Git

## Result

Tenant has a clean identity structure ready for SSPR, authentication methods, Conditional Access, Intune, PIM, access reviews, and automation.
