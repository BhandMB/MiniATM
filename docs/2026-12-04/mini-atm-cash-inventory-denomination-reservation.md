# MiniATM cash inventory and denomination reservation

## Goal
Ensure a withdrawal is approved only when the terminal can fulfill the requested amount with available denominations.

## Inventory model
Track denomination counts and reserved counts separately. Calculate a feasible combination before committing a withdrawal. Reserve the required notes atomically so concurrent transactions cannot allocate the same cash.

## Failure handling
If dispensing fails or the outcome is uncertain, reconcile the physical dispenser state before releasing the reservation or posting a reversal. Record the transaction ID and dispenser event reference.

## Acceptance checks
- A request is rejected when no valid denomination combination exists.
- Concurrent withdrawals cannot over-reserve notes.
- Inventory never becomes negative.
- Failed dispense recovery updates reservation and account state consistently.
- Inventory adjustments require an authorized reason and audit record.

## Operational note
Keep physical cash counts and application inventory reconciliation as separate, explicitly linked records.
