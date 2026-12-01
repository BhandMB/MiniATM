# MiniATM PIN Verification, Lockout, and Secret Handling

## Purpose

Document secure handling expectations for PIN verification in a learning ATM application.

## PIN handling

Never store or log a plaintext PIN. Use an appropriately salted password-hashing approach suitable for short secrets, with additional controls to mitigate the small PIN search space. Do not treat a fast general-purpose hash as sufficient protection.

## Attempt controls

Define attempt limits, lockout duration, reset policy, and protections against distributed guessing. Avoid revealing whether an account exists through different error messages or response timing.

## Verification flow

Authenticate the request, validate input format, apply throttling, verify the stored verifier, and record a minimal security event. Ensure lockout checks are atomic under concurrent attempts.

## Recovery

Define an authorized reset process with identity verification and audit evidence. Do not provide a bypass through local UI state or direct endpoint invocation.

## Verification scenarios

- Repeated incorrect PIN attempts trigger the configured control.
- Concurrent attempts cannot exceed the limit due to race conditions.
- Logs and error responses contain no PIN or verifier material.
- Reset requires the documented authorized workflow.
- Timing and messages do not unnecessarily reveal account existence.

## Acceptance criteria

PIN storage, attempt controls, recovery, audit, and threat assumptions are documented. Tests cover concurrency, lockout boundaries, and secret redaction.
