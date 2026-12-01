# MiniATM Concurrent Withdrawal Reservation and Balance Invariant

## Purpose

Prevent concurrent withdrawals from spending the same available balance.

## Core invariant

For each account, committed debits plus active reservations must not exceed the available funds under the chosen business rules. The invariant must be enforced atomically at the persistence boundary.

## Reservation workflow

1. Authenticate and authorize the account operation.
2. Create a unique transaction request identifier.
3. Atomically check available balance and reserve the requested amount.
4. Execute the dispense or simulated cash operation.
5. Commit the debit on confirmed success or release/compensate the reservation on failure.
6. Reconcile uncertain outcomes before allowing an automatic retry.

## Concurrency controls

Use a database transaction with suitable row locking, optimistic version checks, or an equivalent atomic update. Define lock ordering and timeout behavior to reduce deadlocks. Ensure duplicate request identifiers cannot create multiple withdrawals.

## Verification scenarios

- Two withdrawals individually fit the balance but exceed it together.
- The same withdrawal request is submitted concurrently.
- A process fails after reservation but before dispense.
- A process fails after dispense but before recording confirmation.
- Reservation expiry races with a late success response.

## Acceptance criteria

The balance invariant holds under concurrent load, retries are idempotent, and every reservation reaches a reconciled terminal state.
