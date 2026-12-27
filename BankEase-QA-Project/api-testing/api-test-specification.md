# API Test Specification
**ID:** BE-API-001 | **Version:** 1.0 | **Status:** Proposed

Endpoint paths below are illustrative until developers publish the authoritative OpenAPI contract, auth scheme, status codes, error schema, pagination and idempotency retention.

| Method | Proposed path | Purpose | Checks |
|---|---|---|---|
| POST | /api/auth/login | Authenticate | Valid/invalid credentials |
| POST | /api/auth/logout | End session | Session invalidation |
| GET | /api/accounts | List own accounts | Auth, ownership |
| GET | /api/accounts/{id} | Account details | IDOR prevention |
| GET | /api/accounts/{id}/balance | Balance | Ownership, precision |
| POST | /api/transfers | Create transfer | Validation, atomicity, idempotency |
| GET | /api/accounts/{id}/transactions | List transactions | Ownership, filters |
| GET | /api/transactions/{reference} | Transaction details | Ownership |

Illustrative transfer request (money represented as decimal string):
~~~json
{
  "sourceAccountId": "synthetic-account-id-1",
  "destinationAccountNumber": "1000000002",
  "amount": "100.00",
  "currency": "INR",
  "description": "Test transfer"
}
~~~
Use an Idempotency-Key request header.

## API test checklist
- Protected endpoints reject unauthenticated requests.
- Customer A cannot read or mutate Customer B resources.
- Missing, malformed and unsupported fields are rejected.
- Amount boundaries and precision are validated.
- Error schema/status codes are consistent.
- Debit, credit and ledger commit atomically.
- Same key + same payload returns one transaction.
- Same key + changed payload is rejected.
- Concurrent requests cannot create a negative balance.
- Pagination/date filters follow approved contract.
- Logs/responses do not disclose credentials or tokens.

Playwright API pattern:
~~~js
const response = await request.post('/api/transfers', {
  headers: { 'Idempotency-Key': idempotencyKey },
  data: { sourceAccountId, destinationAccountNumber,
          amount: '100.00', currency: 'INR' }
});
expect(response.ok()).toBeTruthy();
~~~
Adapt to the approved schema; this is not a verified endpoint.
