# BankEase Test Plan
**ID:** BE-TP-001 | **Version:** 1.0 | **Status:** Proposed

## Scope
Authentication, dashboard, balance, internal transfer, transaction history and logout. Excludes real payment rails and mobile/admin UI.

## Deliverables
Scenarios, detailed test cases, RTM, test data, automated tests, defects and execution summary.

## Roles
PO approves rules; developer supplies build/fixes; QA designs and executes; automation engineer maintains Playwright; environment owner maintains test environment.

## Indicative phases
1. Requirement review and decisions.
2. UI/API contract review.
3. Test design and data preparation.
4. Manual smoke and functional execution.
5. Automation implementation.
6. Regression and defect retest.
7. QA sign-off report.

## Environment/tools
Non-production build, approved desktop browser matrix TBD, Playwright, Node.js, GitHub Issues/PRs or team tracker, API documentation and synthetic data reset mechanism.

## Priority
P0: account isolation, transfer atomicity, duplicate prevention, balance integrity, authentication.
P1: login, account display, transfer validation, history, logout/session expiry.
P2: filters, presentation, minor usability and compatibility.

## Reporting
Report planned/executed/pass/fail/blocked, new and retested defects, build/environment, risks and next actions.

Dates, staffing and browser matrix require project agreement. Unresolved SRS questions block final expected-result approval for affected tests.
