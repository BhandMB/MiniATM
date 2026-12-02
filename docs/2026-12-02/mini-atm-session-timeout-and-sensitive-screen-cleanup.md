# MiniATM Session Timeout and Sensitive Screen Cleanup

## Purpose

Reduce exposure of account information when a user leaves an ATM session unattended.

## Timeout policy

Define inactivity duration by operation risk and document whether a warning is shown before expiry. Sensitive operations may require re-authentication even when the broader session remains active.

## Cleanup behavior

On timeout or sign-out, clear sensitive screen state, invalidate session credentials, cancel pending UI actions, and prevent browser or navigation history from revealing private account details.

## Pending operations

Do not assume a withdrawal or deposit failed merely because the UI session expired. Reconcile the transaction using its stable identifier before allowing a retry.

## Verification scenarios

Leave the session idle on balance and transaction screens, expire during a pending operation, use browser back navigation, and attempt a request with the expired session.

## Acceptance criteria

Timeout rules, pending transaction behavior, and sensitive-state cleanup are documented and tested.
