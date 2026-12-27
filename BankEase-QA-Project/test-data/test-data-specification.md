# Test Data Specification
**ID:** BE-TD-001 | **Version:** 1.0

Use synthetic data only. Never commit real customer information, production exports, passwords, tokens or secrets.

| Fixture | Account | Initial balance | Status | Purpose |
|---|---|---:|---|---|
| Customer One | 1000000001 | INR 25,000.00 | Active | Standard source |
| Customer Two | 1000000002 | INR 10,000.00 | Active | Destination |
| Customer Three | 1000000003 | INR 0.00 | Inactive | Inactive checks |
| Customer Four | 1000000004 | INR 100.00 | Active | Insufficient funds/concurrency |
| Customer Five | 1000000005 | INR 50,000.00 | Active | Upper boundary |

Inject credentials through local environment variables or CI secrets, e.g. BE_TEST_USER and BE_TEST_PASSWORD. Do not commit actual values.

Provision data through a documented seed script/API. Capture starting balances. Reset fixture state after mutating tests. Parallel workers must not mutate the same account pair. Record fixture version and reset time in evidence.

Boundary amounts: blank, 0, -0.01, 0.01, 1.00, 49,999.99, 50,000.00, 50,000.01 and 100.123. Precision handling is pending PO approval.
