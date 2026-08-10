# Definition of Done

Quick-reference checklist consolidating criteria from every skill in this repo. A task is not done until every applicable box is checked — not just "code compiles and the happy path works."

## Requirement & Process

- [ ] Requirement was clarified up front — no unresolved ambiguity, category sweep (users/success criteria/edge cases/trade-offs) done for non-trivial changes (`/skills/feature-development-workflow.md` step 1)
- [ ] Change plan was presented and explicitly approved before implementation began (`/skills/feature-development-workflow.md` §4)

## Code Quality

- [ ] Follows `/skills/backend-coding-standards.md` and/or `/skills/frontend-coding-standards.md` as applicable
- [ ] Reviewed against `/skills/code-review-standards.md` — SOLID, no unnecessary duplication, no anti-patterns, no dead code
- [ ] Diff contains no unrelated refactoring, renaming, or reformatting (`/skills/feature-development-workflow.md` — Change Scope Discipline)
- [ ] No unresolved `any` types (frontend) or raw/unchecked types (backend) without justification
- [ ] Transaction boundaries reviewed if the change spans multiple writes (`/skills/backend-coding-standards.md` §14); UI changes meet accessibility standards (`/skills/frontend-coding-standards.md` §12)

## Testing

- [ ] `/skills/artifacts/pr-test-checklist.md` fully filled and passing
- [ ] Diff coverage meets threshold (`/skills/testing-overview.md` §4)
- [ ] CI is green — no skipped tests, no red build merged
- [ ] The test/build command was actually run this session and its real output was read — "should pass" is not a checked box (`/skills/feature-development-workflow.md` §6, verification-before-completion)

## Security

- [ ] `/skills/artifacts/security-review-checklist.md` filled — OWASP baseline + applicable stack-specific review complete
- [ ] No Critical/High findings left unresolved without explicit accepted-risk sign-off
- [ ] No secrets/credentials anywhere in the diff

## API & Data (if applicable)

- [ ] New/changed endpoints follow `/skills/api-design-standards.md` — consistent error shape, correct status codes, documented via OpenAPI
- [ ] Schema changes follow `/skills/database-migration-standards.md` — zero-downtime pattern used where required, migration tested against a real DB engine

## Delivery

- [ ] Commit messages and PR title follow `/skills/git-commit-pr-standards.md`
- [ ] PR description filled per template (what / why / how tested / breaking changes)
- [ ] Linked to the originating ticket/issue

## Final Check

If any box above is unchecked and there's no explicit, documented reason it doesn't apply — it isn't done yet.
