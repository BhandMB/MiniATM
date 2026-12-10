# MiniATM transaction reversal and customer dispute evidence

## Evidence record
For each disputed transaction, retain the transaction reference, terminal, timestamps, requested amount, state transitions, dispense confirmation, and relevant reconciliation outcome. Do not store PINs, full credentials, or unnecessary customer data in the dispute record.

## Reversal policy
A reversal must be a compensating ledger entry linked to the original transaction. Require an authorized reason and prevent duplicate or contradictory reversals. Distinguish a confirmed dispense failure from an uncertain physical outcome that requires reconciliation.

## Verification
Test duplicate dispute submission, reversal of completed and failed transactions, missing dispenser confirmation, and unauthorized evidence access. Ensure the audit trail supports investigation without exposing sensitive information.

---

_Documentation note created 2026-12-10. This is review guidance and does not claim every control is already implemented._
