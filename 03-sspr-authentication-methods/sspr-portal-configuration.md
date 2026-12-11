# Phase 03 - SSPR Portal Configuration

## Configuration

| Setting | Value |
|---|---|
| SSPR enabled | Selected |
| Selected group | GRP-SSPR-Pilot-Users |
| Methods required to reset | 1 |
| Require registration when signing in | Yes |
| Reconfirm authentication information | 180 days |
| Notify users on password resets | Yes |
| Notify admins when admins reset password | Yes |

## Safety Notes

- SSPR was enabled only for the pilot group.
- SSPR was not enabled tenant-wide.
- Break-glass accounts were not included in the SSPR pilot group.
- No passwords, tokens, TAP codes, or secrets were committed to Git.

## Evidence

Screenshots saved under:

- screenshots/phase-03-sspr-authentication-methods/

## Result

SSPR pilot configuration completed in Microsoft Entra admin center.
