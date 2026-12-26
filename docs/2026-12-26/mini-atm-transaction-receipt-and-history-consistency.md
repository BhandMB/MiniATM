# MiniATM Transaction Receipt and History Consistency

## Purpose
Define consistency between transaction result, receipt, and account history. This is test guidance, not a claim that persistence or receipt generation is implemented.

## Transaction record
Use a unique reference, type, amount, resulting balance, timestamp, and outcome. Never store a PIN or authentication secret in receipts or logs.

## Consistency
A successful transaction appears exactly once; a rejected transaction does not change balance; receipts reflect committed results; history ordering is deterministic; retries after uncertain responses cannot debit or credit twice.

## QA
Test successful withdrawal, insufficient funds, invalid amount, repeated submission, and failure after commit but before response delivery. Verify balance and history together.