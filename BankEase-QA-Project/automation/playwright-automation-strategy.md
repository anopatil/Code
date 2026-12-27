# Playwright Automation Strategy
**ID:** BE-AUTO-001 | **Version:** 1.0

## Goals
Automate stable, high-value journeys and critical negative/security checks. Automation supplements exploratory/manual testing.

## Stack
Node.js LTS, JavaScript, Playwright Test, HTML reporter, trace-on-failure; GitHub Actions optional.

## Suggested structure
~~~text
automation/
  package.json
  playwright.config.js
  tests/
    auth.spec.js
    accounts.spec.js
    transfers.spec.js
    transactions.spec.js
  pages/
    login.page.js
    dashboard.page.js
    transfer.page.js
  fixtures/
    test-data.js
  utils/
    api-client.js
~~~

## Principles
- Page Object Model for reusable UI interactions.
- Keep assertions in tests or clearly named domain methods.
- API setup/cleanup where appropriate.
- Isolate mutable fixtures per worker/test.
- Use web-first assertions and locator auto-waiting; avoid fixed sleeps.
- Capture traces/screenshots on failure as appropriate.
- Store secrets in environment variables or CI secret store.
- Tag smoke, regression and critical tests.
- Do not depend on test order.

## Locator policy
Prefer role/label locators; use agreed data-testid values when needed. Proposed selectors must be checked against the actual build.

## Example
~~~js
import { test, expect } from '@playwright/test';

test('TC-AUTH-001: active customer can sign in', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Username').fill(process.env.BE_TEST_USER);
  await page.getByLabel('Password').fill(process.env.BE_TEST_PASSWORD);
  await page.getByRole('button', { name: 'Sign in' }).click();
  await expect(page).toHaveURL(/dashboard/);
  await expect(page.getByRole('heading', { name: /accounts/i }))
    .toBeVisible();
});
~~~

Set baseURL through environment configuration. Use isolated contexts. Retries are diagnostic, not a cure for flakiness. Do not automate guessed locators or unapproved business rules.
