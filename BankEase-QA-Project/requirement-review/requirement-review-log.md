# Requirement Review Report
**ID:** BE-RRV-001 | **Baseline:** SRS v1.0 | **Status:** Open

| ID | Area | Gap / question | Risk | Owner / proposed action |
|---|---|---|---|---|
| GAP-001 | Limits | Daily cumulative limit? | Incomplete boundary coverage | PO: define or confirm none |
| GAP-002 | Destination | Can inactive/blocked accounts receive funds? | Incorrect credit | PO: confirm FR-TRF-006 |
| GAP-003 | Precision | Handling of 3+ decimal places? | Rounding mismatch | PO/Finance: reject >2 decimals recommended |
| GAP-004 | Concurrency | Two transfers spend same balance simultaneously? | Negative/incorrect balance | Architect: atomic conditional debit/locking |
| GAP-005 | Crash | Failure between debit and credit? | Money loss/partial transfer | Architect: single DB transaction and durable ledger |
| GAP-006 | Timeout | Client times out after server commits? | Retry duplicates transfer | Architect: idempotency and status lookup |
| GAP-007 | Idempotency | Key retention duration? | Old replay may duplicate | Architect: define retention window |
| GAP-008 | Session | How is inactivity measured? | Inconsistent expiry | Security/PO: server-side idle definition |
| GAP-009 | Lockout | Rate limiting or account lockout? | Brute-force risk | Security: define threshold/recovery |
| GAP-010 | History | Show failed attempts? | UI ambiguity | PO: recommend completed only |
| GAP-011 | Dates | Time zone and inclusive boundaries? | Off-by-one results | PO: define timezone and range semantics |
| GAP-012 | Pagination | Page size and navigation? | Performance/usability | PO/UX: define |
| GAP-013 | Masking | Exact account masking format? | Data exposure | Security/UX: approve format |
| GAP-014 | Description | Max length and allowed characters? | Validation/injection risk | PO/Dev: define and sanitize |
| GAP-015 | Accessibility | Keyboard/screen-reader target? | Accessibility gap | UX/QA: agree WCAG target |
| GAP-016 | Browsers | Supported browser matrix? | Unclear sign-off | PO: approve matrix |
| GAP-017 | Performance | Load profile and p95/p99? | Non-repeatable result | PO/Performance: define |
| GAP-018 | Errors | Exact UI messages/API codes? | Brittle assertions | UX/API owner: publish catalogue |
| GAP-019 | Lifecycle | Account closed during transfer? | Race condition | Architect: define eligibility/locking point |
| GAP-020 | Audit | Which events and retention? | Weak traceability | Security/PO: define |

## QA recommendation
Do not begin final acceptance testing until business gaps are resolved and architect confirms atomicity, concurrency and idempotency. Provisional test design can proceed; mark expected outcomes pending where decisions remain open.

Review meeting: date TBD; participants should include PO, BA, UX, Dev Lead, QA Lead and Security. Approval pending.
