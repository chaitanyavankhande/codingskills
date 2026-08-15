---
name: definition-of-done
description: Consolidated done-criteria checklist pulling one line from every skill in this repo — requirement clarity, plan approval, code quality, testing, security, API/data, delivery. Use before declaring any task complete, to confirm nothing required was skipped.
---

# Definition of Done

Quick-reference checklist consolidating criteria from every skill in this repo. A task is not done until every applicable box is checked — not just "code compiles and the happy path works."

## Requirement & Process

- [ ] Requirement was clarified up front — no unresolved ambiguity, category sweep (users/success criteria/edge cases/trade-offs) done for non-trivial changes (`/.claude/skills/feature-development-workflow/SKILL.md` step 1)
- [ ] Change plan was presented and explicitly approved before implementation began (`/.claude/skills/feature-development-workflow/SKILL.md` §4)

## Code Quality

- [ ] Follows `/.claude/skills/backend-coding-standards/SKILL.md` and/or `/.claude/skills/frontend-coding-standards/SKILL.md` as applicable
- [ ] Reviewed against `/.claude/skills/code-review-standards/SKILL.md` — SOLID, no unnecessary duplication, no anti-patterns, no dead code
- [ ] Diff contains no unrelated refactoring, renaming, or reformatting (`/.claude/skills/feature-development-workflow/SKILL.md` — Change Scope Discipline)
- [ ] No unresolved `any` types (frontend) or raw/unchecked types (backend) without justification
- [ ] Transaction boundaries reviewed if the change spans multiple writes (`/.claude/skills/backend-coding-standards/SKILL.md` §14); UI changes meet accessibility standards (`/.claude/skills/frontend-coding-standards/SKILL.md` §12)
- [ ] Dependents of any modified existing code were identified before editing, and every one that had to change is in this diff (`/.claude/skills/change-impact-analysis/SKILL.md`)

## Testing

- [ ] `/.claude/skills/pr-test-checklist/SKILL.md` fully filled and passing
- [ ] Diff coverage meets threshold (`/.claude/skills/testing-overview/SKILL.md` §4)
- [ ] CI is green — no skipped tests, no red build merged
- [ ] The test/build command was actually run this session and its real output was read — "should pass" is not a checked box (`/.claude/skills/feature-development-workflow/SKILL.md` §6, verification-before-completion)
- [ ] Full test suite run this session — or, if it was too slow, every suite covering the dependents named in the impact report, with the skipped scope stated explicitly

## Security

- [ ] `/.claude/skills/security-review-checklist/SKILL.md` filled — OWASP baseline + applicable stack-specific review complete
- [ ] No Critical/High findings left unresolved without explicit accepted-risk sign-off
- [ ] No secrets/credentials anywhere in the diff

## API & Data (if applicable)

- [ ] New/changed endpoints follow `/.claude/skills/api-design-standards/SKILL.md` — consistent error shape, correct status codes, documented via OpenAPI
- [ ] Schema changes follow `/.claude/skills/database-migration-standards/SKILL.md` — zero-downtime pattern used where required, migration tested against a real DB engine

## Delivery

- [ ] Commit messages and PR title follow `/.claude/skills/git-commit-pr-standards/SKILL.md`
- [ ] PR description filled per template (what / why / how tested / breaking changes)
- [ ] Linked to the originating ticket/issue

## Final Check

If any box above is unchecked and there's no explicit, documented reason it doesn't apply — it isn't done yet.
