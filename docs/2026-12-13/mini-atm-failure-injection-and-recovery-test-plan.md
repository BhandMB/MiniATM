# Mini ATM failure injection and recovery test plan

**Date:** 2026-12-13  
**Document type:** Engineering design and review note

## Objective

Create a controlled test plan for failures before authorization, during ledger posting, and around uncertain cash dispense outcomes. Define safe test doubles, expected transaction states, recovery evidence, and invariants that must hold after restart. Keep all tests isolated from real banking systems.

## Review checklist

- [ ] Confirm the proposal against the current repository structure and implemented behavior.
- [ ] Identify security, privacy, data-integrity, and operational failure modes.
- [ ] Define automated tests for normal, boundary, failure, and unauthorized cases.
- [ ] Document observability and recovery expectations where relevant.
- [ ] Update implementation status only after code and tests provide evidence.

## Scope note

This document is design guidance. It does not claim that the described capability is already implemented, tested, or deployed.
