# MiniATM Transaction Receipt and Sensitive Data Minimization

## Purpose

Specify a privacy-conscious receipt format for deposits, withdrawals, balance inquiries, and reversals.

## Required receipt fields

Include only the transaction reference, operation type, timestamp, amount, currency, outcome, and a suitably masked account reference. Where useful, include a support reference that can be searched by authorized staff.

## Prohibited content

Never print or log PINs, passwords, full authentication tokens, or complete payment credentials. Avoid exposing full account identifiers or unnecessary personal information. Error receipts should not disclose internal stack traces or device secrets.

## Receipt lifecycle

Define whether receipts are displayed, printed, or stored. If stored, apply access control, retention, and deletion rules. A reprint should be auditable and should not create a second financial transaction.

## Verification scenarios

- Verify account references are masked consistently.
- Verify failed transactions do not show misleading success wording.
- Reprint a receipt and confirm the original transaction ID is retained.
- Search application logs and generated receipts for prohibited secrets.
- Confirm unauthorized users cannot retrieve another account's receipt.

## Acceptance criteria

Receipt fields are documented by transaction type, sensitive values are excluded or masked, and tests cover success, failure, reprint, and access-control paths.
