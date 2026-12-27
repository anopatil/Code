# UI Specification and Automation Selector Contract
**ID:** BE-UI-001 | **Version:** 1.0 | **Status:** Proposed

These selectors are proposed, not verified against a running application. Developer and QA must confirm them during UI review.

## Login
| Element | Accessible name | Proposed test ID | Behaviour |
|---|---|---|---|
| Username | Username | login-username | Required text input |
| Password | Password | login-password | Required masked input |
| Submit | Sign in | login-submit | Submit; protect against repeat |
| Error | Login error | login-error | Generic accessible failure message |

## Dashboard
| Element | Accessible name | Proposed test ID |
|---|---|---|
| Account list | Accounts | account-list |
| Account card | Account ending [last 4] | account-card-[stable-id] |
| Balance | Available balance | account-balance |
| Logout | Sign out | logout-button |

## Transfer
| Element | Accessible name | Proposed test ID |
|---|---|---|
| Source | From account | transfer-source |
| Destination | To account number | transfer-destination |
| Amount | Amount in INR | transfer-amount |
| Description | Description (optional) | transfer-description |
| Submit | Transfer | transfer-submit |
| Result | Transfer status | transfer-result |
| Reference | Transaction reference | transfer-reference |

## Transaction history
Account selector: transaction-account; type filter: transaction-type-filter; start date: transaction-date-from; end date: transaction-date-to; results: transaction-list.

## Locator policy
Prefer getByRole and getByLabel using accessible names. Use getByTestId when a stable selector is needed. Avoid generated class names, brittle XPath and DOM-position selectors. IDs must be unique and stable. Validation messages must be associated with controls and exposed accessibly.

Example:
~~~js
await page.getByLabel('Username').fill(username);
await page.getByLabel('Password').fill(password);
await page.getByRole('button', { name: 'Sign in' }).click();
// Or use the agreed test id:
await page.getByTestId('login-submit').click();
~~~
