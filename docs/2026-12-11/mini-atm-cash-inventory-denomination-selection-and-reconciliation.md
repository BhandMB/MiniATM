# Mini ATM cash inventory denomination selection and reconciliation

**Date:** 2026-12-11  
**Status:** Engineering design note

## Purpose

Specify denomination selection against available cassette inventory, exact-amount constraints, reservation and release behavior, and end-of-shift reconciliation. Explain how to avoid decrementing inventory before confirmed dispense and how to record discrepancies for review.

## Review checklist

- [ ] Confirm the design matches the current application architecture and data model.
- [ ] Identify authorization, privacy, and failure-mode implications before implementation.
- [ ] Add automated tests for normal, boundary, and unauthorized scenarios.
- [ ] Update API or user-facing documentation when behavior changes.
- [ ] Record operational limitations and a rollback or recovery approach.

## Scope note

This document is a design and review artifact. It does not assert that the described capability is already implemented or deployed.
