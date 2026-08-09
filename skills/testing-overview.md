---
name: testing-overview
description: Cross-cutting testing rules shared by every test type — test pyramid, naming conventions, coverage thresholds, CI gate policy. Referenced by backend-unit-testing.md, backend-integration-testing.md, frontend-unit-testing.md, and frontend-integration-testing.md. Consult this file whenever writing or reviewing any test, before consulting the stack-specific file.
---

# Testing Overview

Shared rules for all tests across the codebase, regardless of stack or test type. Stack-specific files (`/skills/backend-unit-testing.md`, `/skills/backend-integration-testing.md`, `/skills/frontend-unit-testing.md`, `/skills/frontend-integration-testing.md`) build on top of this file — read this one first.

## 1. Test Pyramid

Follow a pyramid shape, not an inverted one:

```
        ▲
       / \        E2E (few) — critical user journeys only
      /---\
     /     \      Integration (some) — module boundaries, DB, external services
    /-------\
   /         \    Unit (many) — business logic, pure functions, components
  /-----------\
```

Target rough distribution: **~70% unit / ~20% integration / ~10% e2e**. If integration or e2e tests outnumber unit tests, that's a signal the design is untestable at the unit level — flag it, don't just add more slow tests.

## 2. Naming Conventions

**Backend (Java/Kotlin):**
```
methodName_condition_expectedResult()
// e.g. calculateDiscount_whenUserIsPremium_appliesTenPercent()
```
Class name: `<ClassUnderTest>Test` for unit tests, `<ClassUnderTest>IT` or `<ClassUnderTest>IntegrationTest` for integration tests (keep it consistent per-module).

**Frontend (React/TS):**
```ts
describe('ComponentName', () => {
  it('should <expected behavior> when <condition>', () => {})
})
```

Test file location: co-located with source (`Button.tsx` + `Button.test.tsx`), not in a separate mirrored tree.

## 3. Test Structure — Arrange-Act-Assert / Given-When-Then

Every test has exactly one of these two structures, and exactly one behavior under test:

```java
@Test
void withdraw_whenBalanceInsufficient_throwsException() {
    // Given / Arrange
    var account = new Account(balance: 50);

    // When / Act
    var result = () -> account.withdraw(100);

    // Then / Assert
    assertThatThrownBy(result).isInstanceOf(InsufficientBalanceException.class);
}
```

Do not chain multiple unrelated assertions testing different behaviors in one test — split them.

## 4. Coverage Thresholds

> Team default below — tune per project in `Open Decisions` if your CI setup needs different numbers.

| Metric | Backend | Frontend |
|---|---|---|
| Overall line coverage (gate) | 80% | 75% |
| New/changed code coverage (diff gate) | 90% | 85% |
| Branch coverage | tracked, not gated | tracked, not gated |

**Coverage is a signal, not a goal.** Never write assertion-free tests or trivial getter/setter tests purely to move a coverage number. A meaningful test that fails to hit 100% branch coverage is worth more than a meaningless one that does.

## 5. CI Gate Policy

The build **must fail** when:
- Any test fails (no `@Disabled` / `.skip()` merged without an explicit tracked reason and ticket link)
- Diff coverage on changed files drops below the new-code threshold
- A previously-passing test becomes flaky (3 reruns, inconsistent result) — quarantine it in a tracked flaky-test list, do not just delete it or leave it silently skipped

No merging with red CI. No merging with silently skipped tests.

## 6. What NOT to Test

- Framework/library internals (don't test that Spring's `@Autowired` works)
- Private implementation details reachable only through refactoring-sensitive internals
- Trivial getters/setters with no logic
- Third-party library behavior — trust it, or write a thin contract test if the version matters

## 7. Test Data

- Use builder/factory patterns for constructing test fixtures, not scattered magic values.
- Each test owns its data — no shared mutable state between tests, no reliance on test execution order.
- Prefer realistic-but-minimal data over exhaustive random data unless testing a data-shape-sensitive edge case.

## 8. Referenced By

- `/skills/backend-unit-testing.md`
- `/skills/backend-integration-testing.md`
- `/skills/frontend-unit-testing.md`
- `/skills/frontend-integration-testing.md`
