---
name: frontend-integration-testing
description: Use when writing or reviewing frontend integration or end-to-end tests — Playwright, Cypress, MSW, multi-component user-flow testing. Trigger whenever the user asks to test a full user journey (login, checkout, multi-step form), test multiple components/routes working together, or write an e2e test.
---

# Frontend Integration & E2E Testing (React / TypeScript)

Prerequisite: read `/.claude/skills/testing-overview/SKILL.md` first for naming, coverage, and CI rules shared across all test types. This file covers frontend **integration** tests (multiple components + real routing/state together, still in a test DOM) and **e2e** tests (real browser, Playwright/Cypress).

## 1. Toolchain

| Purpose | Tool |
|---|---|
| Component-integration (multi-component, real store/router, jsdom) | React Testing Library, same runner as unit tests (Vitest/Jest) |
| True e2e (real browser) | Playwright (preferred — faster, better auto-wait, multi-browser) or Cypress |
| API mocking at network layer | MSW — for both integration and e2e where the backend isn't part of what's under test |

## 2. Where This Differs From Unit Testing

Unit tests (see `/.claude/skills/frontend-unit-testing/SKILL.md`) test one component in isolation with dependencies mocked. Integration/e2e tests here verify components **work together** — routing, global state, multi-step flows, real form submission chains.

```tsx
// Integration test — renders the real route tree + real store, not a single isolated component
test('user can complete checkout from cart to confirmation', async () => {
  render(<App />, { route: '/cart' });

  await userEvent.click(screen.getByRole('button', { name: /checkout/i }));
  await userEvent.type(screen.getByLabelText(/card number/i), '4242424242424242');
  await userEvent.click(screen.getByRole('button', { name: /place order/i }));

  expect(await screen.findByText(/order confirmed/i)).toBeInTheDocument();
});
```

## 3. Playwright E2E Structure

```ts
import { test, expect } from '@playwright/test';

test.describe('Checkout flow', () => {
  test('user can complete checkout with valid payment', async ({ page }) => {
    await page.goto('/cart');
    await page.getByRole('button', { name: 'Checkout' }).click();

    await page.getByLabel('Card number').fill('4242424242424242');
    await page.getByRole('button', { name: 'Place order' }).click();

    await expect(page.getByText('Order confirmed')).toBeVisible();
  });

  test('shows error when payment is declined', async ({ page }) => {
    await page.route('**/api/payments', route =>
      route.fulfill({ status: 402, body: JSON.stringify({ error: 'card_declined' }) })
    );

    await page.goto('/cart');
    await page.getByRole('button', { name: 'Checkout' }).click();
    await page.getByRole('button', { name: 'Place order' }).click();

    await expect(page.getByText(/card was declined/i)).toBeVisible();
  });
});
```

Use Playwright's built-in `page.route()` to stub network responses for e2e tests that need to hit specific backend states (errors, edge cases) without depending on a real backend being in that state.

## 4. Query & Interaction Rules

Same as unit tests (see `/.claude/skills/frontend-unit-testing/SKILL.md` §3–4): role/label/text-based locators first, `getByTestId`/`data-testid` as last resort. Playwright's `getByRole`/`getByLabel` mirror RTL's API directly — same discipline applies.

## 5. Waiting — Never Hard-Code Sleeps

```ts
// ❌ Bad — flaky, arbitrary, slows the suite
await page.waitForTimeout(3000);

// ✅ Good — waits for the actual condition
await expect(page.getByText('Order confirmed')).toBeVisible();
```

Playwright and RTL's `findBy*`/`waitFor` both auto-retry against a condition — always prefer condition-based waits over fixed delays.

## 6. Test Data & Environment

- E2E tests run against a dedicated test environment or a seeded local/staging instance — never against production.
- Seed data via API calls or DB fixtures in a `beforeEach`/setup hook, not by depending on pre-existing environment state.
- Each e2e test should be able to run independently and in parallel — no shared mutable account/record between tests.

## 7. Page Object Pattern (for larger e2e suites)

Once a suite has more than a handful of specs, extract page objects to avoid duplicating selectors across tests:

```ts
class CheckoutPage {
  constructor(private page: Page) {}

  async fillCardNumber(number: string) {
    await this.page.getByLabel('Card number').fill(number);
  }

  async placeOrder() {
    await this.page.getByRole('button', { name: 'Place order' }).click();
  }
}
```

Don't over-engineer this for a 3-test suite — introduce it when selector duplication actually becomes a maintenance problem.

## 8. Flakiness Policy

- A flaky e2e test is worse than no test — it erodes trust in the whole suite. Investigate root cause (usually a missing wait condition or shared state) rather than adding retries as a permanent fix.
- Playwright's built-in retry (`retries` config) is acceptable as a CI safety net, not as a substitute for fixing a genuinely flaky test.
- Track and quarantine flaky specs per the CI gate policy in `/.claude/skills/testing-overview/SKILL.md` §5.

## 9. What NOT to Do

- Don't assert on CSS classes/styles in e2e tests — assert on visible behavior/text/role.
- Don't write e2e tests for scenarios already covered by a fast unit test — reserve e2e for real cross-cutting user journeys.
- Don't let e2e tests depend on execution order or leftover state from a previous test.
- Don't screenshot-diff entire pages as the primary assertion mechanism — use it only as a deliberate, separate visual-regression suite, not mixed into functional e2e tests.
