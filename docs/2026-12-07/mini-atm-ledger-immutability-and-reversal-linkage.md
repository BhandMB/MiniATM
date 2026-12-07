# Transaction ledger immutability and reversal linkage

## Ledger rule
Posted financial ledger entries are immutable. Corrections are new compensating entries linked to the original transaction; never edit or delete a posted amount to hide a prior event.

## Required references
Store internal transaction ID, public reference, account reference, entry type, amount, currency, effective time, posting time, and reversal linkage. Enforce balanced debit/credit rules according to the ledger model.

## Idempotency
A reversal request must itself be idempotent so retries cannot create multiple compensating entries. Only authorized roles may initiate exceptional corrections.

## Reconciliation
Provide a repeatable process to compare account projections, transaction ledger, and terminal dispense evidence. Unmatched items must enter a review queue.

## Tests
Cover duplicate reversal, partial reversal policy, invalid linkage, concurrent posting, reconciliation mismatch, and preservation of original entries.