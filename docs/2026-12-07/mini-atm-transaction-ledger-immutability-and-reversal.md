# Transaction ledger immutability and reversal

Represent financial movements as append-only entries with transaction reference, account reference, amount, currency, entry type, timestamp, and linkage to the initiating operation.

Never edit or delete a posted financial entry. Correct errors with a compensating reversal linked to the original entry and a reason.

Ensure account balance projection reconciles to the ledger. Apply debit/credit entries atomically and prevent duplicate posting through idempotency controls.

Restrict ledger inspection by account ownership and operational role. Record administrative adjustments with actor and approval evidence.

Verify duplicate posting, reversal linkage, concurrent transactions, projection rebuild, and reconciliation after simulated failure.