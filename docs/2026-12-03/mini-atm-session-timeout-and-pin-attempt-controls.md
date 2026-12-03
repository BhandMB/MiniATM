# MiniATM session timeout and PIN attempt controls

## Goal
Reduce the risk of an unattended terminal or repeated PIN guessing.

## Session policy
Start an authenticated session only after successful verification. Apply an inactivity timeout and an absolute maximum session duration. On expiry, clear sensitive screen state and require authentication again before any account operation.

## PIN attempts
Track failed attempts using a policy-defined scope and time window. Apply progressive delay or temporary lockout according to the product's security requirements. Avoid revealing whether an account exists or whether a particular PIN prefix is correct.

## Sensitive data handling
Never persist or log plaintext PINs. Mask account identifiers on screen and receipts. Ensure back navigation, cancellation, application crash recovery, and session expiry do not leave sensitive values visible.

## Acceptance checks
- Inactivity expires the session within the configured tolerance.
- A valid PIN resets or advances attempt state according to policy.
- Lockout behavior is consistent across repeated attempts.
- Session expiry blocks withdrawal and balance operations.
- Sensitive fields are cleared after logout and timeout.

## Test note
Use synthetic test accounts and avoid real credentials in screenshots or test fixtures.
