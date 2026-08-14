---
name: pr-test-checklist
description: Fill-in checklist confirming a PR's tests meet the repo's testing standards — backend and frontend coverage, happy path, failure paths, edge cases, query discipline, diff coverage. Use when preparing or reviewing a pull request that touches testable code.
---

# PR Test Checklist

Fill this in for every PR touching testable code. Reference: `/.claude/skills/testing-overview/SKILL.md`. This is a fill-in template, not a rule file — the rules it checks against live in the skill files it links to.

## Backend

- [ ] Unit tests added/updated for new or changed business logic (`/.claude/skills/backend-unit-testing/SKILL.md`)
- [ ] Integration tests added/updated for new/changed endpoints, repositories, or external integrations (`/.claude/skills/backend-integration-testing/SKILL.md`)
- [ ] Happy path covered
- [ ] At least one failure/exception path covered
- [ ] Boundary/edge cases covered (null, empty, zero, max values)
- [ ] No test mocks the repository/class that is itself the subject of the integration test
- [ ] Test names follow `methodName_condition_expectedResult` (or Kotlin backtick equivalent)

## Frontend

- [ ] Unit tests added/updated for new or changed components/hooks (`/.claude/skills/frontend-unit-testing/SKILL.md`)
- [ ] Integration/e2e test added if the change affects a multi-step user flow (`/.claude/skills/frontend-integration-testing/SKILL.md`)
- [ ] Queries use role/label/text — `getByTestId` only where justified
- [ ] Async assertions use `findBy*`/`waitFor`, not fixed timeouts/sleeps
- [ ] No implementation-detail assertions (internal state, CSS classes) in place of behavior assertions
- [ ] New/changed UI is keyboard-operable, labelled, and passes lint a11y rules (`/.claude/skills/frontend-coding-standards/SKILL.md` §12)

## Coverage & CI

- [ ] Diff coverage on changed files meets the new-code threshold (backend 90% / frontend 85% — `/.claude/skills/testing-overview/SKILL.md` §4)
- [ ] No skipped/disabled tests merged without a tracked reason and ticket link
- [ ] All tests pass locally and in CI — no red build merged

## Sign-off

| Reviewed by | Date |
|---|---|
| | |
