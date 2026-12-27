# Test Scenario Catalogue
**ID:** BE-TSC-001 | **Version:** 1.0

| Scenario | Requirement | Scenario description | Priority |
|---|---|---|---|
| TS-AUTH-001 | FR-AUTH-001 | Login with valid active customer credentials | P1 |
| TS-AUTH-002 | FR-AUTH-002 | Reject invalid credentials without account enumeration | P1 |
| TS-AUTH-003 | FR-AUTH-003 | Validate mandatory fields and password masking | P1 |
| TS-AUTH-004 | FR-AUTH-004 | Block unauthenticated protected page/API access | P0 |
| TS-AUTH-005 | FR-AUTH-005 | Expire session after 15 minutes inactivity | P1 |
| TS-AUTH-006 | FR-AUTH-006 | Reject logged-out session replay | P0 |
| TS-ACC-001 | FR-ACC-001/002 | Display account summaries accurately | P1 |
| TS-ACC-002 | FR-ACC-003 | Prevent cross-customer account access by ID tampering | P0 |
| TS-ACC-003 | FR-ACC-004 | Mark inactive account and prevent source use | P1 |
| TS-BAL-001 | FR-BAL-001 | Display INR balance to two decimal places | P1 |
| TS-TRF-001 | FR-TRF-001/007/009 | Complete valid internal transfer | P0 |
| TS-TRF-002 | FR-TRF-002 | Validate mandatory transfer fields | P1 |
| TS-TRF-003 | FR-TRF-003 | Validate zero, negative, min, max and above-max amounts | P1 |
| TS-TRF-004 | FR-TRF-004 | Reject same source and destination | P1 |
| TS-TRF-005 | FR-TRF-005 | Reject inactive source and insufficient funds | P0 |
| TS-TRF-006 | FR-TRF-006 | Reject missing/inactive/ineligible destination | P1 |
| TS-TRF-007 | FR-TRF-007/008 | Verify debit/credit equality and atomicity | P0 |
| TS-TRF-008 | FR-TRF-010 | Verify rejected transfer leaves balances unchanged | P0 |
| TS-TRF-009 | FR-TRF-011/012 | Replay same idempotency key; reject changed payload | P0 |
| TS-TRF-010 | FR-TRF-013 | Double-click submit and verify one transfer | P0 |
| TS-TRF-011 | GAP-004 | Concurrent transfers compete for same funds | P0; provisional |
| TS-TXN-001 | FR-TXN-001/002 | Display own account transactions and correct fields | P1 |
| TS-TXN-002 | FR-TXN-003 | Filter by type and date | P2 |
| TS-TXN-003 | FR-TXN-004/005 | View own transaction; block foreign transaction | P0 |
| TS-TXN-004 | FR-TXN-006 | Display empty history state | P2 |
| TS-LOG-001 | FR-LOG-001/002 | Logout and invalidate session | P0 |
| TS-LOG-002 | FR-LOG-003 | Browser back after logout does not expose data | P1 |

## Exploratory ideas
Refresh during transfer; network disconnect after submit; concurrent requests from separate contexts; malformed identifiers; keyboard-only navigation; date boundaries around midnight after timezone decision.
