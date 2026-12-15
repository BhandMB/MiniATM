# Account Lockout and Safe Recovery

## Security objective
Limit repeated PIN guesses while ensuring a legitimate account holder has a clear recovery path.

## Policy
Define the maximum consecutive failed attempts, lockout duration, and whether attempts are counted per account, device, or both. Avoid revealing whether an account exists during authentication.

## State transitions
Track active, temporarily locked, and administratively restricted states. Successful authentication resets the consecutive-failure counter according to policy. Expired temporary locks should recover deterministically without requiring a manual database edit.

## Operational safeguards
Never log PIN values. Record failed-attempt metadata with minimal detail. Administrative unlock requires authorization and a reason. Rate-limit recovery requests to prevent abuse.

## Acceptance checks
- The configured threshold reliably triggers lockout.
- Correct credentials during an active lockout do not bypass the policy.
- Expired locks recover according to the documented rule.
- Lockout state survives application restart if persistence is part of the project.