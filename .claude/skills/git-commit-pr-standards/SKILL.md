---
name: git-commit-pr-standards
description: Use when writing git commit messages, PR titles/descriptions, or naming a branch. Trigger whenever the user asks to commit changes, open a pull request, or write a commit message.
---

# Git Commit & PR Standards

## 1. Commit Message Format — Conventional Commits

```
<type>(<scope>): <short imperative summary>

<optional body — what and why, not how>

<optional footer — ticket ref, breaking change note>
```

| Type | Use for |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `test` | Adding/updating tests only |
| `docs` | Documentation only |
| `chore` | Build config, dependency bumps, tooling |
| `perf` | Performance improvement |

```
feat(orders): add idempotency key support to payment endpoint

Prevents duplicate charges when a client retries a POST /payments
call after a network timeout. Server stores the key for 24h and
returns the original response on a repeat.

Refs: JIRA-1234
```

- **Imperative mood** — "Add support", not "Added support" or "Adds support". Test: the summary should complete the sentence "If applied, this commit will ___".
- **Body explains what and why**, not how — the diff already shows how; the body should tell a reviewer 6 months from now the reasoning that isn't visible in the code.
- Scope is the module/feature area (`orders`, `auth`, `checkout`) — keep it consistent with how the codebase is organized (ties to `/.claude/skills/backend-coding-standards/SKILL.md` §8 / `/.claude/skills/frontend-coding-standards/SKILL.md` §5 feature-based structure).

## 2. Atomic Commits

One logical change per commit. A commit that mixes an unrelated formatting pass with an actual bug fix makes review and future `git bisect`/revert harder than it needs to be.

```
❌ "fix bug and also reformat whole file and update deps"
✅ Three separate commits: fix(orders): ..., style(orders): ..., chore: bump lodash to 4.17.21
```

## 3. Branch Naming

```
<type>/<short-description>
feature/idempotent-payments
fix/order-status-race-condition
chore/upgrade-spring-boot-3-3
```

Lowercase, hyphen-separated, matches the commit `type` vocabulary above.

## 4. PR Title

Same convention as commit type — the PR title should read like the commit message for the (usually squashed) merge commit:

```
feat(orders): add idempotency key support to payment endpoint
```

## 5. PR Description Template

```markdown
## What
[1-2 sentences: what changed]

## Why
[The requirement/bug this addresses — link the ticket]

## How tested
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manually verified: [steps, or N/A]

## Breaking changes
[None, or explicit callout with migration notes]

## Screenshots (UI changes only)
[Before/after, or N/A]
```

This mirrors `/.claude/skills/pr-test-checklist/SKILL.md` — fill both, don't treat them as duplicates of each other (the checklist is the detailed per-test-type verification; this is the PR-level summary).

Fill `## Breaking changes` from an actual impact analysis, not from memory — `/.claude/skills/change-impact-analysis/SKILL.md` §4 is what determines whether a change *is* breaking. Writing "None" is a claim that consumers outside this repo were considered and cleared, not that none came to mind.

## 6. PR Size

Keep PRs reviewable — a rough guideline of **under ~400 lines changed** (excluding generated/lockfile diffs) is a useful trigger to ask "should this be split?" It's a guideline, not a hard block: a large but mechanical rename is different from a large PR mixing five unrelated concerns. If a PR is large because it bundles unrelated changes, split it; if it's large because the change is genuinely one cohesive unit, say so in the description rather than force-splitting artificially.

## 7. Linking Work

Every PR references the ticket/issue it resolves (`Refs: JIRA-1234` or equivalent) — traceability from code change back to requirement matters for audit and for future "why did we do this" questions.
