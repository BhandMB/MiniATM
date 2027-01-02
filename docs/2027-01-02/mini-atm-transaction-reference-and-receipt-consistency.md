# MiniATM transaction reference and receipt consistency

## Purpose
Define consistency expectations between a transaction record and its receipt. This is a review guide, not a claim of implemented receipt functionality.

## Data contract
A completed transaction should have one stable reference, amount, transaction type, account identifier in appropriately masked form, and timestamp. A receipt should derive from the committed transaction rather than independently recalculating values.

## Failure handling
Do not issue a success receipt if the transaction was rejected or rolled back. If receipt rendering fails after a committed transaction, allow safe retrieval using the transaction reference.

## Privacy
Mask account details, avoid printing credentials or PINs, and keep logs free of sensitive authentication data.

## Test cases
Cover successful withdrawal, rejected insufficient-funds request, duplicate submission, receipt-render failure, and retrieval of an older receipt.

## Acceptance criteria
Receipt values match the persisted transaction and retries cannot create a second debit.