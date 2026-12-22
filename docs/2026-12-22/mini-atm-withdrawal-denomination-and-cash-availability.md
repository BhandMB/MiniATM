# Withdrawal denomination and cash availability

> Status: documentation guidance. This file describes review criteria or proposed behavior; it does not, by itself, prove that the described functionality is implemented.

## Purpose

Document withdrawal validation when available cash is insufficient or denominations cannot satisfy the requested amount. Cover balance integrity, no-partial-dispense behavior, clear failure messages, and boundary tests. Guidance only; verify supported denominations and features in code.

## Review checklist

- Confirm actual application behavior and repository evidence before treating recommendations as implemented.
- Define responsible roles, permissions, and required approvals.
- Validate normal, boundary, invalid, and failure scenarios.
- Preserve useful audit context while avoiding unnecessary personal or sensitive data.
- Record assumptions, unresolved questions, and follow-up work.

## Verification notes

- Review relevant source code, configuration, and tests before making implementation claims.
- Add or update automated tests when the guidance is adopted.
- Keep this document aligned with the actual application as it evolves.
