# Cash Dispense Denomination Planning

## Purpose
Define how an ATM-like simulator selects notes for a withdrawal while respecting available inventory and configured denominations.

## Inputs and constraints
The planner receives a positive withdrawal amount, supported denominations, and available note counts. Reject amounts that cannot be represented exactly. Validate inventory as non-negative integers.

## Planning behavior
Use a deterministic strategy, such as preferring fewer notes, but document the strategy and its limitations. A greedy strategy is not guaranteed to find a solution for every denomination system. If no valid combination exists, return an insufficient-compatible-cash result without changing inventory.

## Transaction safety
Calculate the proposed note breakdown before mutating balances. Apply inventory decrement and account debit atomically in the simulator's transaction boundary. If either step fails, neither should persist.

## Test cases
Cover exact denomination matches, amounts not representable, low inventory of a preferred denomination, alternative valid combinations, zero/negative amounts, and inventory rollback after simulated failure.