# Transaction idempotency and recovery

## Requirement
A repeated request caused by a timeout or client retry must not debit an account or dispense cash twice.

## Request identity
Require a unique idempotency key for each withdrawal intent. Persist the key with the authenticated account, request parameters, and transaction state. Reusing the key with different parameters must fail safely.

## State machine
RECEIVED → VALIDATED → FUNDS_RESERVED → DISPENSE_REQUESTED → COMPLETED. Failure states must distinguish a confirmed no-dispense outcome from an uncertain physical outcome requiring reconciliation.

## Recovery
On restart, inspect non-terminal transactions and reconcile dispenser evidence before retrying or releasing reservations. Never infer that cash was not dispensed solely because the application timed out.

## Tests
Cover duplicate requests, same key with changed amount, crash at each transition, delayed dispenser response, and client retry after lost response.