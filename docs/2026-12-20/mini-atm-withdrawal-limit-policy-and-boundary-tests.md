# Withdrawal Limit Policy and Boundary Tests

## Purpose

Document withdrawal limits at transaction, daily, and account levels. Define whether declined or reversed transactions count toward limits and how the business date is determined. Enforce limits in the trusted transaction layer, not only in the interface. Provide clear decline reasons without exposing sensitive risk rules. Test exact limit boundaries, multiple rapid withdrawals, reversals, date rollover, and concurrent requests.

## Implementation note

This document records engineering requirements and review guidance; it does not claim that the described behaviour is already implemented. Verify the current repository code and data model, confirm policy assumptions, and add automated acceptance tests before marking the requirement complete.
