# Transaction Reversal and Reconciliation

## Objective
Provide a safe way to represent a failed or reversed transaction without deleting its original history.

## State model
Define transaction states such as initiated, authorized, completed, failed, and reversed. Legal transitions should be explicit and terminal states should not be silently reopened.

## Reversal record
A reversal references the original transaction, includes a reason and actor, and records the compensating balance movement. Prevent multiple reversals for the same transaction unless partial reversals are explicitly supported.

## Atomicity
Update account balance and transaction ledger in one transaction. Use idempotency controls for repeated reversal requests. If the simulator models cash dispensing, reconcile the account movement with the cash inventory movement.

## Reconciliation
Compare opening balance, credits, debits, reversals, and closing balance. Flag any mismatch for review; never auto-correct by overwriting the balance.

## Tests
Cover duplicate reversal, reversal of an ineligible state, rollback on failure, partial reversal policy, and ledger-to-balance consistency.