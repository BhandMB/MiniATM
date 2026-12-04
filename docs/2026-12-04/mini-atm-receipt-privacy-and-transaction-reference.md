# MiniATM receipt privacy and transaction reference

## Objective
Provide useful transaction evidence without exposing unnecessary account information.

## Receipt fields
Include a transaction reference, terminal identifier where appropriate, date and time with timezone, transaction type, amount, and masked account identifier. Define which balance details are necessary for the receipt.

## Privacy controls
Never print PINs, authentication secrets, or full account credentials. Avoid exposing internal database IDs. Provide a safe reprint workflow that verifies the active session or other approved identity proof.

## Audit and retention
Record receipt generation and reprint events. Define how long digital receipt copies are retained and who may retrieve them.

## Acceptance checks
- Account identifiers are consistently masked.
- Reprints require authorization.
- A receipt reference resolves only to an authorized transaction view.
- Receipt content matches the final transaction state.
- Logs contain no secret authentication values.
