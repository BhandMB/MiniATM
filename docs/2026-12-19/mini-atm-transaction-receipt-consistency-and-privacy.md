# Transaction Receipt Consistency and Privacy

## Purpose

Define receipt contents for successful, declined, reversed, and incomplete transactions. Use a stable transaction reference and ensure displayed balances agree with the authoritative ledger state. Mask account identifiers and exclude credentials or internal risk signals. Specify whether receipts can be reprinted and how duplicate receipts are labelled. Test receipt generation after timeouts, reversals, failed dispense, and repeated requests.

## Implementation note

This document is engineering guidance, not evidence that the described behaviour is already implemented. Inspect the current code and data model, confirm product and policy assumptions, and add automated acceptance tests before marking the requirement complete.
