---
name: feature-development-workflow
description: Use at the START of any change to existing production code that carries risk — anything touching code that other code depends on, spanning more than one file or layer, changing an API/schema/contract/shared component, or leaving any requirement question unanswered. Governs the end-to-end process: understand the requirement, ask clarifying questions instead of assuming, investigate the existing frontend/backend code and what depends on it (see change-impact-analysis), produce a change plan, STOP for explicit user approval, then implement using the coding/testing/security skills, then self-review. Skip it only for genuinely self-contained work with nothing to clarify and nothing depending on it — an isolated snippet, a single new file, a comment/format/copy edit, or a question about code — which goes straight to the relevant coding-standards skill.
---

# Feature Development Workflow

This is a **process skill**, not a technical-reference skill — it doesn't contain testing/coding/security rules itself, it sequences the other skills at the right stage and enforces two non-negotiable gates. Claude Code discovers and triggers the other skills it calls into natively; see `/CLAUDE.md` for the non-negotiable rules and stack context that apply throughout.

**When this applies:** any change that touches existing code other code depends on, spans more than one file or layer, changes a contract (API, schema, event, shared component), or has an unresolved requirement question. Genuinely self-contained work — one new file, an isolated snippet, a copy/comment/format edit — doesn't need this process at all. But once it *does* apply, "it's a small change" is not grounds for skipping any step: small changes get a small, fast plan, not a skipped gate (Rule 2).

## The Process

```
1. UNDERSTAND  →  2. INVESTIGATE  →  3. PLAN  →  4. GATE (STOP) → 5. IMPLEMENT  →  6. SELF-REVIEW
```

### 1. Understand

Read the requirement as given. Identify anything ambiguous: unclear acceptance criteria, unstated edge cases, unclear scope boundaries, conflicting or missing information.

**Rule: never assume. Ask.** If a requirement says "let users cancel their order" — what happens to a shipped order? Is there a time window? Does it need admin approval above a certain value? Don't silently pick an interpretation and proceed — ask.

**For any non-trivial requirement, sweep these categories before moving to Investigate** — a requirement can read as "clear" and still be silent on all four:

| Category | Ask |
|---|---|
| Users | Who actually uses this, and does behavior differ by role/tenant/plan? |
| Success criteria | What observably changes when this is done? How would we know it's broken? |
| Edge cases | What happens on empty/zero/negative/duplicate/concurrent/expired input? |
| Trade-offs & non-goals | What is this explicitly *not* doing, and what are we consciously not solving right now? |

If a spec/brief document exists (in the repo or shared in the conversation) rather than just a chat message, re-read it against these four categories instead of working from memory of the initial ask — treat it as a reference to check back against, not a one-time read.

**Dig deeper, don't stop at the first answer.** If a clarifying answer reveals a new ambiguity, ask about that too — a single round of shallow questions that misses the follow-up is barely better than not asking at all. Batch the questions you already know you need into one round for the user rather than trickling them out turn by turn.

When the user says "use your judgment" on something the categories above surfaced, don't leave it as an open question — propose a specific, reasonable default and carry it into the plan (step 3) as a stated assumption, not a gap.

Exception: trivial, unambiguous requirements ("fix this typo in the error message") don't need a clarification round or the category sweep — use judgment on when ambiguity is real versus when asking would just be friction for its own sake.

### 2. Investigate

Read the actual frontend and backend code relevant to the requirement before proposing anything:
- Find the exact files/modules/functions that will need to change.
- Understand existing patterns already in use in this area of the codebase (don't introduce a new pattern where a consistent one already exists — see `/.claude/skills/code-review-standards/SKILL.md` on consistency).
- Identify what the change touches: API contract? Database schema? Both frontend and backend? Existing tests that will need updating?
- Identify what depends on the code you're about to change — callers, implementations/overrides, tests, serialized consumers, config keys. Use `/.claude/skills/change-impact-analysis/SKILL.md`: it runs in a forked read-only subagent and returns a short blast-radius report, so the searching costs this session almost nothing. Its findings belong in the plan below — a dependent discovered *after* the gate is a plan that has to be re-approved, not a diff you quietly widen.

List out the concrete files/modules identified — this list feeds directly into the plan.

**If this is a bug fix rather than new behavior**, don't stop at reading source and guessing — reproduce the actual failure and trace it to its root cause first. See `/.claude/skills/systematic-debugging/SKILL.md`; its output (the identified root cause) is what step 3's plan should describe fixing, not the reported symptom.

### 3. Plan

Produce a change plan and present it to the user before writing any code:

```markdown
## Change Plan: [requirement summary]

**Scope:** [what this change does and explicitly does NOT do]

**Files/modules affected:**
- `OrderService.java` — add cancellation eligibility check
- `OrderController.java` — new endpoint POST /orders/{id}/cancellations
- `CancelOrderRequest.tsx` — new UI action + confirmation dialog

**API changes:** [new/changed endpoints, request/response shape — see /.claude/skills/api-design-standards/SKILL.md]
**Database changes:** [new columns/tables, migration needed — see /.claude/skills/database-migration-standards/SKILL.md]
**Test impact:** [what needs unit/integration test coverage — see /.claude/skills/testing-overview/SKILL.md]
**Impact / dependents:** [call sites and consumers that must change with this, per /.claude/skills/change-impact-analysis/SKILL.md — or "none outside the files above"]
**Open questions / assumptions:** [anything still uncertain, called out explicitly]
```

The plan should be concrete enough that the user can say yes/no/adjust — not so vague it's just a restatement of the requirement.

### 4. Gate — STOP for Approval

**Do not write any implementation code until the user explicitly confirms the plan.** This is a hard stop, not a formality to rush past. If the user requests changes to the plan, revise and re-present — don't start coding on a partially-approved plan.

This gate exists because plan-stage course correction is cheap; mid-implementation course correction is not.

### 5. Implement

Once approved, implement following the relevant skills for what's being touched:

| Touching | Consult |
|---|---|
| Backend production code | `/.claude/skills/backend-coding-standards/SKILL.md` |
| Frontend production code | `/.claude/skills/frontend-coding-standards/SKILL.md` |
| Backend unit tests | `/.claude/skills/backend-unit-testing/SKILL.md` |
| Backend integration tests | `/.claude/skills/backend-integration-testing/SKILL.md` |
| Frontend unit tests | `/.claude/skills/frontend-unit-testing/SKILL.md` |
| Frontend integration/e2e tests | `/.claude/skills/frontend-integration-testing/SKILL.md` |
| New/changed API endpoints | `/.claude/skills/api-design-standards/SKILL.md` |
| Schema changes | `/.claude/skills/database-migration-standards/SKILL.md` |
| Non-REST protocol work (GraphQL, gRPC, SOAP, WebSockets, SSE, async messaging, webhooks) | The matching protocol skill (`graphql-api-standards`, `grpc-standards`, `soap-integration-standards`, `websocket-standards`, `server-sent-events-standards`, `messaging-standards`, `webhook-standards`) — Claude triggers the relevant one automatically |
| Concurrency, async processing, scheduled jobs, external-call retries, caching | `/.claude/skills/resilience-standards/SKILL.md` |
| A fix attempt fails, or the root cause isn't yet certain | `/.claude/skills/systematic-debugging/SKILL.md` |
| Commit/PR | `/.claude/skills/git-commit-pr-standards/SKILL.md` |

All apply `/.claude/skills/code-review-standards/SKILL.md` (SOLID, DRY, YAGNI, anti-patterns) throughout, not as an afterthought.

### Change Scope Discipline (applies throughout Implement and Self-Review)

Every changed line must trace back to the approved plan from step 3. Before finalizing the diff, check it against:

- [ ] Every changed line has a concrete reason — required behavior, correctness, security, validation, error handling, observability, testability, or an explicit existing convention. "Might need it later" is not a reason.
- [ ] No unrelated refactoring, renaming, or reformatting outside what the plan describes.
- [ ] No new abstraction, interface, DTO, or utility class without a real, current need — see `/.claude/skills/code-review-standards/SKILL.md` §5 (YAGNI) and the decision checklist in §3.
- [ ] No new dependency for functionality already available in the JDK/Kotlin stdlib/Spring/existing project code.
- [ ] Any changed line that could be removed without losing required behavior — remove it.
- [ ] A smaller, equally correct and readable change would not achieve the same requirement (if it would, use it instead).

This isn't about writing less code for its own sake — it's about the diff matching the approved plan exactly, with no passenger changes riding along. A reviewer approving the plan in step 4 didn't approve a surprise rename in an unrelated file.

**Obligatory edits are not passengers.** If `/.claude/skills/change-impact-analysis/SKILL.md` shows a call site that won't compile or will silently misbehave after this change, updating it isn't diff expansion — it's the change's real size, and leaving it out ships something broken. Two limits still bind: adapt those dependents **mechanically only** (no renaming, restructuring, or cleanup while you're in the file — those are still passengers), and if the dependents weren't in the approved plan's **Impact / dependents** field, Rule 4 applies — state the delta and get approval, don't absorb it silently.

### 6. Self-Review

Before declaring the work done, review the diff against:

(This is a lightweight self-review of your own diff. For a standalone, systematic security audit of an existing codebase — not tied to a specific PR — use `/.claude/skills/security-audit-workflow/SKILL.md` instead.)
- `/.claude/skills/code-review-standards/SKILL.md` — design quality, complexity, dead code
- `/.claude/skills/backend-security-review/SKILL.md` / `/.claude/skills/frontend-security-review/SKILL.md` — as applicable to what changed
- `/.claude/skills/architecture-security-review/SKILL.md` — only if the change introduces a new trust boundary, new integration, or touches auth/secrets
- `/.claude/skills/testing-overview/SKILL.md` §5 (CI gate policy) — confirm tests actually pass, coverage thresholds met

**Verification-before-completion:** "confirm tests pass" means the actual test/build command was run in this session and its real output was read — not that it *should* pass based on reading the code. Before declaring done:
- Paste or reference the real output of the actual command (`./gradlew test`/`mvn test`, `npm test`, `npm run build`, `npm run lint`, `tsc --noEmit`) — a claim of "tests pass" with no command actually having been run this session is not verification, it's a guess.
- If a test fails and the fix isn't immediately obvious, switch to `/.claude/skills/systematic-debugging/SKILL.md` rather than iterating blindly on plausible changes.
- For a frontend UI change, take a screenshot of the rendered result (e.g. via Playwright, see `/.claude/skills/frontend-integration-testing/SKILL.md` §1) and visually confirm it before declaring done — passing tests confirm behavior, not that the UI actually looks right.
- If the change modified existing code that had dependents (`/.claude/skills/change-impact-analysis/SKILL.md`), run the **full** backend and frontend suites, not only the tests covering the files you touched — a change whose blast radius extends past the diff is precisely the case a scoped test run cannot clear. If the full suite is genuinely too slow to run here, run every suite covering the dependents named in the impact report, and state which you ran and which you skipped. Never report a green build you didn't actually run.

Log any security findings in `/.claude/skills/security-review-checklist/SKILL.md`. Confirm `/.claude/skills/definition-of-done/SKILL.md` criteria are met before considering the task complete.

## Non-Negotiable Rules (repeated from `/CLAUDE.md` — enforced here specifically)

1. Never assume on an unclear requirement — ask.
2. Never skip the Gate in step 4. No exceptions for "it's a small change" — small changes get a small, fast plan, not a skipped gate.
3. Self-review (step 6) happens before declaring done, not after the user finds an issue.
4. Never expand the diff beyond what the approved plan described — see Change Scope Discipline above. If mid-implementation you discover the plan needs to grow, go back to the user rather than silently widening the change.
5. Never declare a task done on the basis of what a command *should* output — run it, in this session, and read the real result. This applies equally to fixing a bug: see `/.claude/skills/systematic-debugging/SKILL.md`'s Three-Strikes Rule before repeating a fourth variant of the same failed fix.
