# BankEase Test Strategy
**ID:** BE-TS-001 | **Version:** 1.0 | **Status:** Proposed

## Objectives
Validate functional correctness, account isolation, transaction integrity, usability and basic reliability of the simulated application.

## Test levels
- Unit: validators, money calculations and transfer domain logic (developer-owned).
- API/component: authentication, authorization, transfer service and transaction queries.
- Integration: database transaction, ledger, session store and API.
- UI end-to-end: login, dashboard, transfer, history and logout.
- Regression: critical customer journeys after changes.
- Exploratory: unusual sequences, timing, navigation and failure recovery.

## Test types
Functional, negative, boundary, authorization/security, data integrity, compatibility, accessibility smoke, performance smoke and recovery testing. Formal penetration testing is out of scope.

## Environment
Dedicated non-production environment with synthetic data, isolated database, resettable fixtures and controllable clock where possible. Record build SHA, browser, OS and environment URL.

## Automation
Use JavaScript + Playwright. Prefer role/label locators; use agreed data-testid attributes when necessary. Keep UI interactions in Page Objects. Use API setup/cleanup where appropriate. Tests must not depend on execution order.

## Test data
Use synthetic data only. Store credentials in environment variables/CI secrets. Isolate accounts per test or reset fixtures. Parallel workers must not mutate the same accounts.

## Entry criteria
Approved requirements; critical gaps resolved; deployable build; UI/API contracts; stable selectors; test accounts/reset mechanism; defect route agreed.

## Exit criteria
All approved critical requirements covered; P0/P1 tests executed; no open Critical/High defects unless formally waived; transfer atomicity/idempotency and authorization pass; report published.

## Severity
Critical: data loss, unauthorized access, duplicate/partial transfer. High: core journey blocked or incorrect balance. Medium: limited issue with workaround. Low: cosmetic/minor usability.

## Risks
Unresolved rules, unstable environment, shared mutable data, flaky selectors, missing observability. Mitigate with decision log, isolated fixtures, deterministic waits, correlation IDs and selector contract.
