# Account balance projection reconciliation

## Principle
The displayed balance is a projection of the transaction ledger and must be reconcilable to it.

## Calculation
Define opening balance, posted credits, posted debits, reversals, and pending reservations. Make clear whether available balance differs from ledger balance. Use a consistent decimal representation and currency scale.

## Controls
Do not update a balance independently of its corresponding ledger entry. Rebuild projections from ledger history when required. Flag discrepancies rather than silently replacing historical entries.

## Verification
Test deposits, withdrawals, reversals, pending reservations, concurrent operations, duplicate transaction references, and projection rebuild. Compare computed balance with the displayed and persisted projection after each operation.
