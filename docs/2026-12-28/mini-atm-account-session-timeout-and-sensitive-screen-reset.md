# MiniATM Session Timeout and Sensitive Screen Reset

## Purpose
Define safe behavior when an ATM session is idle or ends. This is security and QA guidance, not evidence that session timeout is implemented.

## Session handling
Set an explicit inactivity timeout and explain when a session is ending. On timeout or logout, clear transient authentication input and return to a neutral entry state. Do not retain a PIN in logs, browser storage, or transaction history.

## Transaction safety
If a transaction is in progress when a session expires, determine its outcome from the authoritative transaction record before allowing a retry. Do not assume a timeout means the operation failed.

## QA
Test timeout on the menu, during amount entry, during submission, after a committed transaction with a lost response, and after logout. Verify that the next session cannot see the prior user's sensitive screen state.