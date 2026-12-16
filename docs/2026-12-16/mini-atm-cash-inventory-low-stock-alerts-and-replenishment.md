# Cash Inventory Low-Stock Alerts and Replenishment

## Purpose
Track note inventory and identify denominations that need replenishment before they prevent valid withdrawals.

## Inventory model
Maintain counts by denomination and cassette or storage location. Define minimum and maximum thresholds, supported denominations, and a reconciliation timestamp. Inventory changes should be represented as auditable movements rather than arbitrary balance edits.

## Alert behavior
Generate an alert when a denomination crosses its configured threshold. Avoid repeated alerts for every transaction while the same low-stock condition persists. Resolve the alert when inventory is replenished or the threshold is changed by an authorized operator.

## Replenishment
Record operator, timestamp, denomination, quantity added or removed, and reconciliation reference. Require a review step for adjustments that do not match the expected physical count.

## Acceptance checks
- Inventory never becomes negative.
- Threshold alerts are deduplicated.
- Replenishment movements reconcile to the resulting count.
- Withdrawal planning uses current available inventory only.