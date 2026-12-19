# Account Lock and Unlock Audit Workflow

## Purpose

Document account lockout and authorized unlock behaviour for the ATM simulation. Define lock triggers, duration or review conditions, permitted unlock roles, and user-facing messages. Record lock and unlock events without storing entered secrets. Ensure an unlock does not bypass other account restrictions or restore an expired session. Test repeated failed attempts, concurrent sessions, unauthorized unlocks, and audit trail completeness.

## Implementation note

This document is engineering guidance, not evidence that the described behaviour is already implemented. Inspect the current code and data model, confirm product and policy assumptions, and add automated acceptance tests before marking the requirement complete.
