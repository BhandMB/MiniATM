# MiniATM cash reservation and concurrent withdrawal invariants

Ensure concurrent withdrawals cannot reserve the same physical notes or overdraw available inventory. Separate account authorization from denomination reservation and define the transaction boundary for both. Use a unique transaction reference and idempotent retry behavior.

Model requested, authorized, reserved, dispensed, completed, failed, and reversed states. A timeout after dispense requires physical reconciliation before refund. Test concurrent withdrawals, insufficient denominations, dispenser failure, duplicate callbacks, and restart recovery. Reconcile account ledger entries with cash movements.

---

_Documentation note created 2026-12-08. This is review guidance, not a claim that every control is already implemented._
