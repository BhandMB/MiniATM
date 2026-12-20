# Failure Recovery and Transaction State Observability

## Purpose

Specify observable transaction states for authorization, debit, dispense, completion, and reversal. Assign a stable transaction reference and define how an interrupted operation is reconciled after restart. Avoid assuming that a client timeout means the transaction failed. Keep diagnostic logs free of credentials and include enough state-transition metadata to support investigation. Test failures at every transition, restart recovery, duplicate requests, and unresolved outcomes.

## Implementation note

This document records engineering requirements and review guidance; it does not claim that the described behaviour is already implemented. Verify the current repository code and data model, confirm policy assumptions, and add automated acceptance tests before marking the requirement complete.
