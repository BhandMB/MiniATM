# Cash inventory and denomination reservation

## Goal
Prevent concurrent withdrawals from dispensing more notes than the ATM physically holds.

## Inventory model
Track available note counts by denomination. A withdrawal plan reserves the exact note quantities before dispense. Reservation and account debit must be coordinated through a durable transaction state.

## State transitions
REQUESTED → RESERVED → DISPENSING → COMPLETED. Failure paths move to RELEASED or COMPENSATION_REQUIRED with an auditable reason.

## Consistency
Validate that each denomination count remains non-negative. Use locking or an atomic conditional update to reserve inventory. A failed dispense must not leave a completed debit without a recovery record.

## Tests
Run concurrent withdrawals against low inventory, request amounts that cannot be composed, simulated dispenser failure, and restart during an in-progress transaction. Reconcile physical counts with software inventory after recovery.