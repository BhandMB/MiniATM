# Cash dispense failure recovery state machine

## States
Define a transaction lifecycle such as initiated, funds_reserved, dispensing, completed, failed, and reversed. Specify allowed transitions and terminal states.

## Recovery rules
If dispense fails before debit posting, release the reservation. If the outcome is uncertain, do not blindly retry the dispense action; reconcile the physical/simulated cash outcome with the transaction record first. Every retry must use the original transaction reference or a new explicitly linked attempt.

## Invariants
A transaction cannot be both completed and reversed. Funds are debited at most once. An uncertain dispense outcome is visible for operator review and cannot be silently marked successful.

## Tests
Simulate failure before dispense, partial dispense, timeout after dispense, duplicate callback, process restart, and manual reconciliation. Preserve a traceable event sequence for every outcome.
