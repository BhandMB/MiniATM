# MiniATM Balance Boundary and Decimal Validation

## Purpose
Define input and balance invariants for monetary operations. This is test guidance, not a claim that a particular validation strategy is implemented.

## Monetary rules
Represent currency using an exact decimal or integer minor units, not binary floating-point arithmetic. Reject zero, negative, malformed, and excessive precision amounts. Define minimum and maximum transaction limits explicitly.

## Balance invariants
A successful withdrawal cannot make the available balance negative. A rejected operation leaves the balance unchanged. Deposits and withdrawals must update the balance and transaction history consistently.

## QA
Test values at the minimum, maximum, one unit below and above each boundary, excess decimal places, very large values, and repeated submissions. Confirm formatted display does not alter the stored monetary value.