# MiniATM terminal health monitoring and safe degraded mode

## Health model
Track dispenser availability, cash inventory confidence, receipt printer state, network connectivity, and unresolved transaction count as separate health signals. Define which failures block withdrawals, deposits, or balance inquiries. Do not report a terminal as fully healthy when a critical subsystem is unknown.

## Degraded operation
Fail closed for operations whose safety cannot be guaranteed. Display a clear customer message without exposing internal diagnostics. Provide operators with actionable status and a controlled recovery procedure.

## Verification
Simulate printer failure, network loss, low or uncertain inventory, dispenser fault, and stale health data. Confirm in-flight transactions are reconciled before the terminal returns to service.

---

_Documentation note created 2026-12-10. This is review guidance and does not claim every control is already implemented._
