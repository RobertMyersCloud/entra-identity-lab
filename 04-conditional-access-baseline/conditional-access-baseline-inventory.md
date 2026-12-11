# Phase 04 - Conditional Access Baseline Inventory

## Purpose

Capture the current Conditional Access policy state and validate key pilot/exclusion groups before creating new policies.

## Evidence Files

- exports/phase-04-conditional-access-baseline/conditional-access-policies-baseline.json
- exports/phase-04-conditional-access-baseline/conditional-access-policies-baseline-summary.csv
- exports/phase-04-conditional-access-baseline/conditional-access-group-membership-baseline.csv

## Groups Reviewed

| Group | Purpose |
|---|---|
| GRP-CA-Pilot-Users | Pilot users for Conditional Access testing |
| GRP-CA-Exclude-BreakGlass | Break-glass exclusion group |
| GRP-PIM-Pilot-Admins | Admin pilot group for later privileged access testing |

## Safety Notes

- This step was inventory only.
- No Conditional Access policies were created.
- No Conditional Access policies were modified.
- No users were blocked.
- Break-glass group membership was reviewed before policy creation.

## Result

Conditional Access baseline inventory captured successfully.
