# MiniATM operator adjustments and audit controls

Restrict replenishment, cash removal, reversal, and maintenance actions to explicit operator roles. Require a reason and transaction reference; separate initiator and approver where possible. Record actor, approver, timestamp, terminal, denomination movements, and before/after totals.

Use compensating ledger entries rather than editing history. Test unauthorized actions, missing reasons, self-approval, duplicate adjustment, negative inventory, and repeated reversal. Ensure audit records cannot be altered by terminal operators and reports reconcile opening inventory, movements, and closing inventory.

---

_Documentation note created 2026-12-08. This is review guidance, not a claim that every control is already implemented._
