# codingskills

A set of Claude Code skills (`.claude/skills/*/SKILL.md`) that teach Claude how to work in a **Spring Boot / Java / Kotlin** backend and a **React / TypeScript** frontend the way a disciplined senior engineering team would: never assuming a requirement, planning before coding, testing to a real standard, reviewing for design quality, and reviewing for security like someone who has actually broken into applications for a living, not just read a checklist.

This is not a prompt. It's the same kind of artifact a team writes once as an engineering handbook — except Claude Code discovers and triggers each piece of it automatically, based on what you're actually doing, with no manual lookup required.

## Why this exists

Point a coding agent at a real codebase with no context and it will write plausible-looking code that quietly violates conventions the team has never had to write down, skip edge cases nobody thought to mention in the prompt, and confidently declare a task "done" without having actually run anything. This repo is the fix: a versioned set of skills for how code gets written, tested, and reviewed in this stack, triggered automatically before Claude writes a line.

## Architecture

Every skill is a self-contained `.claude/skills/<name>/SKILL.md` — YAML frontmatter (`name`, `description`) plus the actual rule content. Claude Code scans this directory continuously; when a task matches a skill's `description`, Claude pulls that skill's full content into context on its own, no restart and no manual invocation required (though `/<name>` also works directly).

```
.claude/skills/<name>/SKILL.md    each skill: frontmatter + rule content, self-contained
CLAUDE.md                         project-wide context: stack, non-negotiable rules, trusted-source order
```

There's no router table and no build step — auto-trigger *is* the lookup mechanism. `CLAUDE.md` holds only what has to be true regardless of which skill is active (the stack, a handful of non-negotiable rules, source-authority order for anything no skill covers).

## Start here

- **New feature or bug fix?** Trigger the [`feature-development-workflow`](.claude/skills/feature-development-workflow/SKILL.md) skill — the entry point for anything driven by a requirement. It sequences every other skill, enforces a hard plan-approval gate before any code is written, and requires actual command output (not a claim) before declaring work done.
- **Something broken?** [`systematic-debugging`](.claude/skills/systematic-debugging/SKILL.md) — reproduce, isolate the true root cause, fix, verify, with a three-strikes rule for when a fix keeps not working.
- **Standalone security audit, not a PR review?** [`security-audit-workflow`](.claude/skills/security-audit-workflow/SKILL.md) — pentest-style methodology: attack-surface mapping, trust-boundary mapping, evidence-based findings with confidence and severity, attack-chain correlation.
- **About to change existing code something else calls?** [`change-impact-analysis`](.claude/skills/change-impact-analysis/SKILL.md) — maps every dependent before you edit and returns a short blast-radius report with an explicit verdict. Triage-first: it classifies what the compiler will catch for free and spends search budget only on the silent breakage a green build hides.

Everything else triggers on its own as the task at hand requires it — see `CLAUDE.md` for the short list of skills worth knowing by name.

## What's covered

**Orchestration** — `feature-development-workflow`, `systematic-debugging`, `change-impact-analysis` (maps what depends on the code you're about to change; runs in a forked read-only subagent so the search costs the calling session almost nothing)

**Testing** — `testing-overview` (pyramid, coverage thresholds, CI gate policy), `backend-unit-testing` (JUnit5/Mockito/MockK), `backend-integration-testing` (Testcontainers, test slices), `frontend-unit-testing` (RTL, MSW), `frontend-integration-testing` (Playwright/Cypress e2e)

**Coding standards** — `backend-coding-standards` (layering with mechanical ArchUnit enforcement, DI, DTOs, exceptions, money/date-time handling, transaction boundaries and `@Transactional` pitfalls like proxy self-invocation), `frontend-coding-standards` (component structure, state management, hooks, type safety, design-consistency guardrails against generic AI-generated UI, accessibility to WCAG 2.2 AA)

**Code quality** — `code-review-standards` (SOLID, design patterns and their common misfires, DRY/Rule of Three, YAGNI, anti-patterns) — language-agnostic, referenced by both coding-standards skills rather than duplicated

**API & data** — `api-design-standards` (REST conventions, API inventory hygiene, resource-consumption limits), `database-migration-standards` (Flyway/Liquibase, zero-downtime patterns, least-privilege agent execution scope for schema changes), `git-commit-pr-standards`

**Production operations** — `resilience-standards`, `observability-standards` (logging/metrics/tracing/health/shutdown, plus security audit logging), `performance-standards`

**Protocols & integration** — `messaging-standards` (Kafka/RabbitMQ, plus broker access control), `webhook-standards`, `websocket-standards` (including Cross-Site WebSocket Hijacking), `server-sent-events-standards`, `graphql-api-standards`, `grpc-standards`, `soap-integration-standards` — trigger only for the protocol actually in use; the core stack is REST

**Security review** — `security-review-overview` (OWASP Top 10 *and* OWASP API Security Top 10 baselines, severity/confidence triage, CWE referencing), `backend-security-review` (24 vulnerability classes from SQL injection through HTTP parameter pollution and unsafe consumption of third-party APIs), `frontend-security-review`, `architecture-security-review` (trust boundaries, STRIDE, AI-agent credential scope)

**Deep security coverage** — `security-audit-workflow`, `authentication-session-security-standards`, `cryptography-standards`, `multi-tenancy-security-standards`, `business-logic-security-standards`, `deployment-infrastructure-security-standards` (containers, Kubernetes, CI/CD, cloud IAM, TLS/mTLS, object storage exposure)

**Artifacts** — fill-in templates Claude produces, not rules it follows: `pr-test-checklist`, `security-review-checklist`, `test-boilerplate-snippets`, `definition-of-done`, `ci-quality-gates` (the concrete SAST/DAST/supply-chain tool stack behind every mechanically-enforced rule above)

## Security posture

The security content here goes beyond a secure-coding checklist. It was built, then reviewed twice more specifically from a penetration tester's perspective — web app, API, and network — against the repo as it stood, closing gaps a code-review lens alone tends to miss: dependency confusion (not just known CVEs), object storage exposure, TLS/mTLS at the infrastructure layer, protocol-specific attack classes (gRPC reflection, GraphQL introspection/batching, WebSocket hijacking), dynamic/runtime testing (DAST) alongside static analysis, and software supply-chain integrity (SBOM, artifact signing, build provenance). See `project-plan-skill-files.md`'s changelog for the full reasoning behind each addition, including what was deliberately ruled out of scope.

## Extending this repo

One skill owns each topic, always. Before adding content:

1. Check whether it belongs in an existing skill first — most genuinely new content extends a skill that already owns that topic rather than needing a new one.
2. If it's a large, coherent cluster with no existing home, it earns a new skill — create `.claude/skills/<name>/SKILL.md` directly, with a specific `description` that names its trigger conditions (that field is the entire routing mechanism now — a vague description means Claude won't reliably find it).
3. Cross-reference instead of duplicating — if two skills would otherwise repeat the same rule, one owns it and the other links to it by name.
4. Log the change in `project-plan-skill-files.md`, matching the existing round-by-round changelog format — what was added, why, and what was explicitly considered and rejected.

## Full history

`project-plan-skill-files.md` has the complete build history: the original design decisions, every round of additions since, and the reasoning behind each one — read it before assuming something is missing.

## Going back to a multi-tool setup

This repo used to support Codex, Cursor, Cline, Windsurf, and OpenHands too, via a portable `/skills/` + `AGENTS.md` router that generated this Claude-specific output rather than being hand-maintained directly (`project-plan-skill-files.md` round 7 has the full history). If that's ever wanted again, `converting-to-generic-setup.md` is a tested, step-by-step procedure for reconstructing it from whatever this setup has grown into by then — including the generator script's exact source, which isn't recoverable from git.
