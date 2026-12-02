# MiniATM Transaction Ledger Immutability and Reversal Linkage

## Purpose

Preserve a trustworthy transaction history when deposits, withdrawals, or corrections must be reversed.

## Ledger invariants

Posted financial entries are immutable. A correction creates a new compensating entry linked to the original transaction. The original amount, timestamp, and outcome remain available for authorized audit.

## Reversal workflow

Require a reason, actor, original transaction reference, and authorization. Validate that the original transaction is eligible for reversal and has not already been reversed beyond the permitted amount.

## Idempotency

A repeated reversal request must return the existing reversal outcome rather than create another credit or debit. Enforce uniqueness at the persistence boundary.

## Verification scenarios

Attempt to edit a posted entry, reverse the same transaction twice, reverse an ineligible transaction, and interrupt a reversal during persistence. Verify balances and ledger history remain consistent.

## Acceptance criteria

Immutability, reversal eligibility, idempotency, and audit requirements are documented and covered by transaction-level tests.
