# Receipt privacy and transaction reference policy

## Receipt contents
Show a non-sensitive transaction reference, date/time with time zone, transaction type, amount, and masked account identifier. Never print PINs, full account numbers, authentication tokens, or internal diagnostic details.

## Reference design
Use an opaque, non-sequential public reference that maps to the internal transaction ID. Do not expose database keys or personally identifying data in the reference.

## Retrieval
Receipt reprint or lookup must require an authenticated session and ownership/role authorization. Apply rate limits to reference lookup to reduce enumeration risk.

## Retention
Define receipt and audit retention separately. A printed receipt should not reveal more information than the customer needs to verify the transaction.

## Verification
Inspect thermal output, logs, and error receipts. Test masked values, failed transactions, reprints, and unauthorized lookup attempts.