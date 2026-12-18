# Account Balance and Ledger Reconciliation

## Purpose

Define a reconciliation invariant between account balances and posted ledger entries. Specify which transaction states affect available and posted balances, how pending withdrawals are represented, and how reversals are linked to original transactions. Reconciliation should identify discrepancies without silently rewriting financial history. Produce a clear exception report with transaction references and expected versus observed totals. Test duplicate postings, missing ledger entries, orphan reversals, interrupted transactions, and repeated reconciliation runs.

## Implementation and review note

This document records requirements and review guidance; it does not assert that the described behaviour is already implemented. Inspect the current code, confirm product and policy assumptions, assign an owner for unresolved decisions, and add automated acceptance tests before marking the requirement complete.
