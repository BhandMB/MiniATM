# MiniATM Cash Inventory Reconciliation and Dispenser Mismatch

## Purpose

Describe how the application should reconcile logical account transactions with physical cash inventory when a dispense operation is incomplete or uncertain. This is a design and test artifact, not evidence of hardware integration.

## Separate ledgers

Maintain a clear distinction between account balance movements and physical cassette inventory. A successful account debit must not be assumed to prove that the dispenser delivered the requested notes.

## Dispense outcomes

Model explicit outcomes such as requested, reserved, dispensing, confirmed, partially dispensed, failed, and unknown. Unknown outcomes require reconciliation rather than an automatic second dispense.

## Reconciliation workflow

1. Capture transaction ID, requested amount, denomination plan, and device response.
2. Compare confirmed dispensed notes with inventory counters.
3. Identify partial dispense or sensor disagreement.
4. Place uncertain transactions into a review queue.
5. Apply an authorized compensating account entry only after evidence and policy review.
6. Record inventory adjustment separately from account correction.

## Verification scenarios

- Dispenser reports failure before any note is delivered.
- A partial dispense occurs.
- Device response is lost after a possible dispense.
- Inventory count differs from the expected denomination plan.
- Reconciliation is retried and must not duplicate a refund or adjustment.

## Acceptance criteria

Account and inventory ledgers remain separately auditable, uncertain outcomes are not blindly retried, and reconciliation actions are idempotent and authorized.
