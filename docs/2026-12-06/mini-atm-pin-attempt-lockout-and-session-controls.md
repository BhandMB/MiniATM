# PIN attempt lockout and session controls

## Controls
Apply a configurable limit to consecutive failed PIN attempts, with a documented lockout or step-up recovery policy. Rate-limit attempts across sessions so creating a new session cannot reset the security counter.

## Session lifecycle
Expire inactive sessions, clear sensitive screen state on timeout, and require re-authentication before sensitive operations. Avoid exposing whether an account identifier is valid during authentication failures.

## Audit
Record attempt outcome, timestamp, terminal/session reference, and risk-control action without storing PIN values or reversible representations.

## Accessibility and recovery
Provide clear non-sensitive instructions for recovery. Do not reveal remaining secret-validation details that would help an attacker tune guesses.

## Tests
Verify concurrent attempts, lockout persistence, timeout, session renewal, sign-out cleanup, and that logs contain no PIN or credential material.