# Audit Log Redaction and Operator Access

## Purpose

Specify safe audit logging for ATM simulation events. Record event type, transaction reference, timestamp, outcome, and necessary actor context while excluding PINs, passwords, full credentials, and other secrets. Restrict operator views to the minimum information needed for troubleshooting. Protect logs from casual modification and define retention and export controls. Error messages should not reveal whether a secret credential was partially correct. Acceptance checks should scan logs for forbidden fields, verify access restrictions, and confirm that failed authentication attempts are recorded without storing the supplied secret.

## Review guidance

Treat this document as engineering guidance until the repository implementation has been inspected and the requirements have been accepted. Record unresolved assumptions, assign an owner for policy decisions, and convert the applicable scenarios into automated tests before claiming the behaviour is implemented.
