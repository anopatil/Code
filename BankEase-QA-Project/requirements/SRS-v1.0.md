# BankEase — Software Requirements Specification
**ID:** BE-SRS-001 | **Version:** 1.0 | **Status:** Draft for review

## 1. Purpose and scope
Specify a simulated web banking application so developers can implement it and QA can derive verifiable tests. Customers can sign in, view their own accounts and balances, transfer funds between eligible BankEase accounts, view transaction history and log out.

In scope: customer login/session, dashboard, account/balance view, internal INR transfers, transaction list/detail/filtering and logout. Out of scope: real payment rails, UPI, cards, loans, beneficiary management, international transfers, deposits/withdrawals, MFA, mobile app and admin UI.

## 2. Actors
- Customer: accesses only their own accounts and transactions.
- Administrator/test-data operator: provisions synthetic users and records outside the customer UI.

## 3. Functional requirements

### Authentication
- **FR-AUTH-001:** Active registered customers can sign in using username and password.
- **FR-AUTH-002:** Invalid credentials are rejected with a generic message that does not reveal whether the username exists.
- **FR-AUTH-003:** Username and password are mandatory; password input is masked.
- **FR-AUTH-004:** Protected pages and APIs require an authenticated session.
- **FR-AUTH-005:** Session expires after 15 minutes of inactivity; protected operations are rejected and user is asked to sign in again.
- **FR-AUTH-006:** Logout invalidates the server-side session; reuse of that session cannot access protected resources.

### Accounts and balance
- **FR-ACC-001:** Dashboard displays accounts belonging to the authenticated customer.
- **FR-ACC-002:** Each account summary shows masked account number, account type, status and available balance.
- **FR-ACC-003:** A customer cannot view another customer's account, including by changing a URL or API identifier.
- **FR-ACC-004:** Inactive accounts are clearly identified and cannot be used as transfer source accounts.
- **FR-BAL-001:** Balances display in INR with two decimal places and reflect committed transactions.

### Transfers
- **FR-TRF-001:** Customer can submit an internal transfer with source account, destination account number, amount and optional description.
- **FR-TRF-002:** Source, destination and amount are mandatory.
- **FR-TRF-003:** Amount is greater than zero and no more than INR 50,000 per transfer.
- **FR-TRF-004:** Source and destination accounts must differ.
- **FR-TRF-005:** Source account must be active and have sufficient available balance.
- **FR-TRF-006:** Destination must exist, be active and be eligible to receive transfers. Product-owner confirmation required.
- **FR-TRF-007:** Successful transfer debits source and credits destination by the same amount.
- **FR-TRF-008:** Debit, credit and completed transaction record commit atomically, or none commit.
- **FR-TRF-009:** Successful transfer has a unique reference and appears in both account histories.
- **FR-TRF-010:** Rejected transfer does not change either balance and returns a safe error.
- **FR-TRF-011:** API supports idempotency. Replaying same key and same payload does not create another transfer and returns original result.
- **FR-TRF-012:** Reusing an idempotency key with a different payload is rejected.
- **FR-TRF-013:** UI prevents accidental repeated submission while request is in progress; backend idempotency remains mandatory.

### Transaction history and logout
- **FR-TXN-001:** Customer views transactions for their own selected account.
- **FR-TXN-002:** Transaction row shows reference, date/time, type, amount, status and description.
- **FR-TXN-003:** Customer filters by transaction type and date range.
- **FR-TXN-004:** Customer views details for an accessible transaction.
- **FR-TXN-005:** Customer cannot access another customer's transaction by changing its identifier.
- **FR-TXN-006:** Empty result set shows a clear no-transactions message.
- **FR-LOG-001:** Customer can log out.
- **FR-LOG-002:** Logout invalidates session, redirects to login and causes protected APIs to reject the old session.
- **FR-LOG-003:** Browser back after logout does not expose protected data; cached sensitive pages are safely hidden or revalidated.

## 4. Business rules
- **BR-001:** INR only.
- **BR-002:** Maximum per transfer is INR 50,000 inclusive.
- **BR-003:** Amount is positive and supports at most two decimal places; handling of extra precision requires PO approval.
- **BR-004:** Source and destination differ.
- **BR-005:** Source is active and sufficiently funded.
- **BR-006:** Destination is eligible to receive.
- **BR-007:** Balance never becomes negative.
- **BR-008:** Completed transfer creates exactly one debit and one credit ledger entry sharing one reference.
- **BR-009:** Monetary calculations use decimal-safe representation, not binary floating point.
- **BR-010:** Customers access only their own resources.

## 5. Non-functional requirements
- **NFR-PERF-001:** Targets under agreed test conditions: login <=3s, dashboard <=3s, balance <=2s, transfer <=5s. Load profile and percentile are TBD.
- **NFR-SEC-001:** Passwords use approved secure hashing and are never logged in plaintext.
- **NFR-SEC-002:** APIs enforce server-side authorization; hiding UI controls is insufficient.
- **NFR-SEC-003:** Production uses HTTPS.
- **NFR-SEC-004:** Responses/logs do not expose passwords, tokens or unnecessary personal data.
- **NFR-REL-001:** Transfers are transactional and recover safely from service failure.
- **NFR-USE-001:** Mandatory fields and validation messages are perceivable and associated with controls.
- **NFR-COMP-001:** Supported browser/version matrix is TBD.

## 6. Error behaviour
Provide understandable messages for invalid credentials, missing fields, insufficient funds, invalid/ineligible destination, amount limit, expired session and temporary server failure. Exact copy and API codes require UI/API contract approval.

## 7. Synthetic seed data
- customer01, active, account 1000000001, INR 25,000.00
- customer02, active, account 1000000002, INR 10,000.00
- customer03, inactive, account 1000000003, INR 0.00
Credentials must be provisioned by seed script or CI secrets; do not commit usable passwords.

## 8. Acceptance criteria
All approved in-scope requirements have linked tests; critical journeys pass; no open Critical/High defects without formal waiver; transfer atomicity, idempotency and authorization pass; evidence/report is published.

## 9. Open decisions
See requirement-review/requirement-review-log.md. No TBD may be silently interpreted.
