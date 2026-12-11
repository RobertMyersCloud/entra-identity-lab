# Phase 07 - Completion Checklist

## Phase Objective

Pilot Microsoft Entra ID Protection and risk-based Conditional Access on scoped test groups, without affecting other users.

## Completed Work

### Phase Start

- Created Phase 07 README
- Created Identity Protection design document
- Defined safe report-only approach
- Confirmed risk-based Conditional Access would not be enforced during validation

### Identity Protection Baseline

- Exported risky users baseline
- Confirmed no risky users were found
- Exported risk detections baseline
- Confirmed no risk detections were found
- Exported Conditional Access policy baseline
- Confirmed CA001, CA002, and CA003 existed before Phase 07 policy creation
- Exported pilot group readiness evidence

### Pilot Group Readiness

- Confirmed GRP-CA-Pilot-Users membership
- Confirmed GRP-CA-Exclude-BreakGlass membership
- Confirmed GRP-PIM-Pilot-Admins membership
- Confirmed break-glass accounts remain in the exclusion group

### CA005 - Sign-In Risk MFA

- Created CA005 - Pilot Require MFA for Sign-In Risk - Report Only
- Targeted GRP-CA-Pilot-Users
- Excluded GRP-CA-Exclude-BreakGlass
- Configured sign-in risk levels: medium and high
- Configured grant control: require multifactor authentication
- Confirmed policy state is report-only
- Exported CA005 policy evidence
- Exported updated Conditional Access inventory after CA005

### CA006 - User Risk Password Change

- Created CA006 - Pilot Require Password Change for User Risk - Report Only
- Targeted GRP-CA-Pilot-Users
- Excluded GRP-CA-Exclude-BreakGlass
- Configured user risk level: high
- Configured grant controls: mfa and passwordChange
- Configured grant operator: AND
- Confirmed policy state is report-only
- Exported CA006 policy evidence
- Exported updated Conditional Access inventory after CA006

### Validation Position

- Documented that no live risk simulation was performed
- Documented that no risk was dismissed
- Documented that no user was confirmed compromised
- Documented that no user was blocked
- Documented that both risk policies remain report-only

## Final Policies

| Policy | Purpose | State |
|---|---|---|
| CA005 - Pilot Require MFA for Sign-In Risk - Report Only | Evaluate MFA for medium/high sign-in risk | Report-only |
| CA006 - Pilot Require Password Change for User Risk - Report Only | Evaluate MFA and password change for high user risk | Report-only |

## Key Evidence Files

| Evidence | Location |
|---|---|
| Risky users baseline | exports/phase-07-identity-protection-risk-based-ca/risky-users-baseline-summary.csv |
| Risk detections baseline | exports/phase-07-identity-protection-risk-based-ca/risk-detections-baseline-summary.csv |
| CA baseline | exports/phase-07-identity-protection-risk-based-ca/conditional-access-policies-phase07-baseline-summary.csv |
| Pilot group readiness | exports/phase-07-identity-protection-risk-based-ca/phase07-pilot-group-readiness.csv |
| CA005 policy evidence | exports/phase-07-identity-protection-risk-based-ca/ca005-pilot-signin-risk-mfa-report-only-summary.csv |
| CA inventory after CA005 | exports/phase-07-identity-protection-risk-based-ca/conditional-access-policies-after-ca005-summary.csv |
| CA006 policy evidence | exports/phase-07-identity-protection-risk-based-ca/ca006-pilot-user-risk-password-change-report-only-summary.csv |
| CA inventory after CA006 | exports/phase-07-identity-protection-risk-based-ca/conditional-access-policies-after-ca006-summary.csv |
| Validation position | 07-identity-protection-risk-based-ca/risk-based-ca-validation-position.md |

## Safety Confirmations

- CA005 remains report-only
- CA006 remains report-only
- No risk-based Conditional Access policy was enforced
- No user was blocked
- No password change was forced
- No risk was dismissed
- No user was confirmed compromised
- Break-glass accounts were excluded
- Pilot groups were used before any broad rollout

## Result

Phase 07 Identity Protection and Risk-Based Conditional Access validation is complete.
