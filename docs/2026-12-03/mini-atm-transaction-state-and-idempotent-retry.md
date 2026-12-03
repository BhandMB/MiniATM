# MiniATM transaction state and idempotent retry

## Purpose
Prevent duplicate debits when a withdrawal request is retried after a timeout or uncertain response.

## State model
Represent a withdrawal as a durable transaction with a unique ID and explicit states such as INITIATED, RESERVED, DISPENSED, FAILED, and REVERSED. State transitions must be validated; terminal states must not be reopened by a client retry.

## Idempotency
Each user-initiated withdrawal should carry an idempotency key scoped to the account and operation. Repeating the same key returns the original transaction outcome. A different key represents a new request and must pass balance and limit checks again.

## Atomicity
The balance reservation/debit and transaction record must be consistent. If the cash dispenser is modeled separately, define how uncertain dispense outcomes are reconciled before funds are released or a reversal is posted.

## Acceptance checks
- A repeated request does not debit twice.
- Concurrent withdrawals cannot spend the same available balance.
- A failed dispense leads to a traceable release or reversal.
- A completed transaction cannot be reversed twice.
- Transaction history reflects the final state and linked compensating entry.

## Safety
Do not log PINs or full account credentials. Mask account identifiers in receipts and operational logs.
