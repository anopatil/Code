# Detailed Test Cases
**ID:** BE-TC-001 | **Version:** 1.0 | **Status:** Draft

Each case should be executed independently. Capture build, environment, browser, actual result, evidence and defect ID.

## Authentication
### TC-AUTH-001 — Successful login
Requirement FR-AUTH-001; Priority P1. Preconditions: active synthetic user, logged out. Steps: open login; enter valid fixture username/password; submit. Expected: authenticated and redirected to dashboard showing correct customer.

### TC-AUTH-002 — Invalid credentials
Requirement FR-AUTH-002; P1. Submit unknown username and incorrect password in separate runs. Expected: generic rejection; no protected content; message does not disclose which credential was valid.

### TC-AUTH-003 — Required fields and masking
Requirement FR-AUTH-003; P1. Submit both fields empty, username only and password only; inspect password field. Expected: required validation, no login, password masked.

### TC-AUTH-004 — Unauthenticated protected access
Requirement FR-AUTH-004; P0. Fresh context navigates directly to dashboard and calls protected API without credentials. Expected: UI redirects to login; API returns agreed unauthorized response; no account data.

### TC-AUTH-005 — Idle session expiry
Requirement FR-AUTH-005; P1. Sign in, remain inactive for 15 minutes using test clock/short configurable timeout, then attempt protected action. Expected: session rejected and sign-in required. Confirm idle semantics with PO.

### TC-AUTH-006 — Logout session replay
Requirement FR-AUTH-006 / FR-LOG-002; P0. Sign in, capture session in test context, log out, replay old session. Expected: old session rejected.

## Accounts and balance
### TC-ACC-001 — Dashboard summaries
Requirement FR-ACC-001/002; P1. Sign in as customer with multiple accounts. Expected: only own accounts; masked number, type, status and balance match fixtures.

### TC-ACC-002 — Cross-customer access
Requirement FR-ACC-003; P0. Sign in as customer01 and change account identifier in URL/API to customer02 account. Expected: denied/not found per approved policy; no foreign data.

### TC-ACC-003 — Inactive source
Requirement FR-ACC-004 / FR-TRF-005; P1. Attempt to select inactive account as source and submit. Expected: marked inactive; transfer rejected; balances unchanged.

### TC-BAL-001 — Balance format and freshness
Requirement FR-BAL-001; P1. View balance, perform valid transfer, refresh. Expected: INR with two decimals and reflects committed transfer.

## Transfers
### TC-TRF-001 — Successful transfer
Requirement FR-TRF-001/007/009; P0. Record both balances; transfer INR 100.00; capture reference; refresh accounts. Expected: source decreases 100, destination increases 100, exactly one completed reference appears in both histories.

### TC-TRF-002 — Mandatory transfer fields
Requirement FR-TRF-002; P1. Submit with source, destination and amount omitted in separate runs. Expected: relevant validation; no transfer; balances unchanged.

### TC-TRF-003 — Amount boundaries
Requirement FR-TRF-003 / BR-002/003; P1. Test 0, -0.01, 0.01, 50,000.00, 50,000.01 and 100.123. Expected: zero, negative, above max rejected; 0.01 and 50,000 accepted if funds permit; extra precision pending PO decision.

### TC-TRF-004 — Same account
Requirement FR-TRF-004; P1. Set source and destination to same account. Expected: validation error; no ledger entries or balance changes.

### TC-TRF-005 — Insufficient funds
Requirement FR-TRF-005; P0. Source balance 100.00; request 100.01. Expected: rejected; both balances unchanged; no completed transaction.

### TC-TRF-006 — Invalid destination
Requirement FR-TRF-006; P1. Try unknown and inactive destination accounts. Expected: rejected; no debit/credit. Inactive destination policy pending PO.

### TC-TRF-007 — Atomic debit and credit
Requirement FR-TRF-007/008; P0. Submit transfer and inspect authoritative account/ledger state; inject controlled failure if supported. Expected: success commits debit and credit together; injected failure commits neither and creates no completed transaction.

### TC-TRF-008 — Rejected transfer has no balance impact
Requirement FR-TRF-010; P0. Record balances; submit insufficient-funds or invalid-destination request. Expected: rejection; balances unchanged; no completed transfer.

### TC-TRF-009 — Idempotent replay
Requirement FR-TRF-011/012; P0. Submit with key K; replay same payload/key; replay changed amount/key. Expected: first two return same transaction and only one debit/credit; changed payload with K rejected.

### TC-TRF-010 — Repeated UI submission
Requirement FR-TRF-013; P0. Submit valid transfer and rapidly click twice. Expected: UI shows in-progress state and backend records exactly one transfer.

### TC-TRF-011 — Concurrent transfers
Provisional GAP-004; P0. Source balance 100.00; two sessions concurrently request 80.00 to different destinations. Expected: at most one succeeds; balance never negative; ledger remains consistent. Architect must approve concurrency policy.

## Transaction history
### TC-TXN-001 — Transaction list
Requirement FR-TXN-001/002; P1. Open history for account with known records. Expected: only account-related transactions; all displayed fields match authoritative records.

### TC-TXN-002 — Filters
Requirement FR-TXN-003; P2. Filter by debit/credit and date range; clear filters. Expected: matching records only; clear restores list. Timezone boundary rules pending PO.

### TC-TXN-003 — Transaction ownership
Requirement FR-TXN-004/005; P0. Open own transaction then alter reference to another customer's. Expected: own detail appears; foreign detail denied/not found without data leakage.

### TC-TXN-004 — Empty history
Requirement FR-TXN-006; P2. Open account with no transactions. Expected: clear empty state, not an error.

## Logout
### TC-LOG-001 — Logout
Requirement FR-LOG-001/002; P0. Sign in, log out, replay old session against protected API. Expected: redirect to login and old session rejected.

### TC-LOG-002 — Browser back after logout
Requirement FR-LOG-003; P1. Sign in, view dashboard, log out, press browser back. Expected: protected content is not displayed without re-authentication.

## Execution record fields
Run ID, build, environment, browser/version, tester, start/end, actual result, status (Pass/Fail/Blocked/Not Run), evidence and defect ID.
