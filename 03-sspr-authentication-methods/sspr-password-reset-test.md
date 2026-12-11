# Phase 03 - SSPR Password Reset Test

## Test User

| User | Purpose |
|---|---|
| test.finance01@contosolab.onmicrosoft.com | SSPR password reset validation |

## Test Performed

- Opened the Microsoft password reset portal
- Entered the pilot user account
- Verified identity using registered Microsoft Authenticator
- Completed self-service password reset
- Signed in successfully after reset

## Evidence

Screenshots saved under:

- screenshots/phase-03-sspr-authentication-methods/

Expected screenshots:

- test-finance01-sspr-start.png
- test-finance01-sspr-verification.png
- test-finance01-sspr-reset-complete.png
- test-finance01-login-after-sspr-reset.png

## Safety Notes

- Password was not stored in Git
- Authenticator codes were not captured
- QR codes, recovery codes, and secrets were not committed
- Test was limited to the SSPR pilot group
- Break-glass accounts were not used

## Result

Self-service password reset was successfully validated for the pilot user.
