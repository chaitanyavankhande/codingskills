# PR Test Checklist

Fill this in for every PR touching testable code. Reference: `/skills/testing-overview.md`. This is a fill-in template, not a rule file — the rules it checks against live in the skill files it links to.

## Backend

- [ ] Unit tests added/updated for new or changed business logic (`/skills/backend-unit-testing.md`)
- [ ] Integration tests added/updated for new/changed endpoints, repositories, or external integrations (`/skills/backend-integration-testing.md`)
- [ ] Happy path covered
- [ ] At least one failure/exception path covered
- [ ] Boundary/edge cases covered (null, empty, zero, max values)
- [ ] No test mocks the repository/class that is itself the subject of the integration test
- [ ] Test names follow `methodName_condition_expectedResult` (or Kotlin backtick equivalent)

## Frontend

- [ ] Unit tests added/updated for new or changed components/hooks (`/skills/frontend-unit-testing.md`)
- [ ] Integration/e2e test added if the change affects a multi-step user flow (`/skills/frontend-integration-testing.md`)
- [ ] Queries use role/label/text — `getByTestId` only where justified
- [ ] Async assertions use `findBy*`/`waitFor`, not fixed timeouts/sleeps
- [ ] No implementation-detail assertions (internal state, CSS classes) in place of behavior assertions
- [ ] New/changed UI is keyboard-operable, labelled, and passes lint a11y rules (`/skills/frontend-coding-standards.md` §12)

## Coverage & CI

- [ ] Diff coverage on changed files meets the new-code threshold (backend 90% / frontend 85% — `/skills/testing-overview.md` §4)
- [ ] No skipped/disabled tests merged without a tracked reason and ticket link
- [ ] All tests pass locally and in CI — no red build merged

## Sign-off

| Reviewed by | Date |
|---|---|
| | |
