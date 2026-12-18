# Authentication Lockout and Session Expiry Tests

## Purpose

Specify security tests for simulated ATM authentication. Define attempt limits, lockout duration, reset conditions, and session timeout behaviour. Never log or persist entered PIN values. Ensure lockout state is enforced by the trusted application layer rather than only by the interface. Expired sessions must not authorize withdrawals or expose account details. Test repeated failures, boundary timing, concurrent sessions, timeout during a transaction, and recovery after a successful authentication.

## Implementation and review note

This document records requirements and review guidance; it does not assert that the described behaviour is already implemented. Inspect the current code, confirm product and policy assumptions, assign an owner for unresolved decisions, and add automated acceptance tests before marking the requirement complete.
