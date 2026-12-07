# Session timeout and sensitive screen cleanup

## Timeout behavior
Expire inactive sessions according to the security policy and require re-authentication before any further account operation. Distinguish inactivity timeout from transaction processing timeout.

## Screen cleanup
On timeout, logout, or terminal reset, clear account details, PIN-entry state, transaction summaries, and other sensitive transient data from the display and client memory where practical.

## In-flight transactions
Do not abandon an operation whose physical outcome is uncertain. Persist its state and reconcile it independently of the user's session.

## Audit
Record session termination reason and transaction references without storing secrets or sensitive screen contents.

## Verification
Test inactivity, explicit logout, terminal restart, timeout during a withdrawal, back navigation, and cleanup after an authentication failure.