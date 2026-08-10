# codingskills

A portable set of skill files, artifacts, and a router (`AGENTS.md`) that teach an AI coding agent — Claude Code, Codex, Cursor, Cline, Windsurf, OpenHands, or any other tool that can read repo files — how to work in a **Spring Boot / Java / Kotlin** backend and a **React / TypeScript** frontend the way a disciplined senior engineering team would: never assuming a requirement, planning before coding, testing to a real standard, reviewing for design quality, and reviewing for security like someone who has actually broken into applications for a living, not just read a checklist.

This is not a prompt. It's the same kind of artifact a team writes once as an engineering handbook — except every AI coding tool in scope can read it directly, with no tool-specific syntax baked into the canonical content.

## Why this exists

Point any coding agent at a real codebase with no context and it will write plausible-looking code that quietly violates conventions the team has never had to write down, skip edge cases nobody thought to mention in the prompt, and confidently declare a task "done" without having actually run anything. This repo is the fix: a single, versioned source of truth for how code gets written, tested, and reviewed in this stack, read by the agent before it writes a line.

## Architecture

One canonical content file per skill lives in `/skills/`. `AGENTS.md` at the repo root is the universal router — a table mapping "what are you doing" to "which file to read" — read by every tool as a fallback, and as the *primary* lookup for tools with no native skill auto-triggering.

```
/skills/                    canonical content — single source of truth per topic
  artifacts/                fill-in templates the agent produces, not instructions it follows
AGENTS.md                   root router: task → skill file, read by every tool
```

Tools with native skill/rule discovery (`.claude/skills/*/SKILL.md`, `.cursor/rules/*.mdc`) get thin pointer files back to the same canonical content — nothing is ever duplicated across tools. See `project-plan-skill-files.md` for the full rationale and every round of additions this repo has gone through.

## Quick start per tool

| Tool | How it finds this content | Setup |
|---|---|---|
| Claude Code | `.claude/skills/*/SKILL.md` (auto-triggered) | Point a session at this repo; `AGENTS.md` works as fallback context even before pointer files exist |
| Cursor | `.cursor/rules/*.mdc` (auto-triggered) | Same as above |
| Codex CLI | `AGENTS.md` (reads the whole file) | Point Codex at this repo — no setup needed |
| Cline / Continue.dev / Windsurf / OpenHands / others | No auto-trigger — reads on request | Instruct the tool to read `AGENTS.md` first, or reference it directly in your prompt |

Every tool converges on the same rules regardless of discovery mechanism — there is exactly one version of "how do we write a controller" or "how do we review for SQL injection," not one per tool.

## Start here

- **New feature or bug fix?** Start with [`skills/feature-development-workflow.md`](skills/feature-development-workflow.md) — the entry point for anything driven by a requirement. It sequences every other skill, enforces a hard plan-approval gate before any code is written, and requires actual command output (not a claim) before declaring work done.
- **Something broken?** [`skills/systematic-debugging.md`](skills/systematic-debugging.md) — reproduce, isolate the true root cause, fix, verify, with a three-strikes rule for when a fix keeps not working.
- **Standalone security audit, not a PR review?** [`skills/security-audit-workflow.md`](skills/security-audit-workflow.md) — pentest-style methodology: attack-surface mapping, trust-boundary mapping, evidence-based findings with confidence and severity, attack-chain correlation.

Everything else is consulted as the task at hand requires it — `AGENTS.md`'s Skill Index table is the full lookup.

## What's covered

**Orchestration** — `feature-development-workflow.md`, `systematic-debugging.md`

**Testing** — `testing-overview.md` (pyramid, coverage thresholds, CI gate policy), `backend-unit-testing.md` (JUnit5/Mockito/MockK), `backend-integration-testing.md` (Testcontainers, test slices), `frontend-unit-testing.md` (RTL, MSW), `frontend-integration-testing.md` (Playwright/Cypress e2e)

**Coding standards** — `backend-coding-standards.md` (layering with mechanical ArchUnit enforcement, DI, DTOs, exceptions, money/date-time handling), `frontend-coding-standards.md` (component structure, state management, hooks, type safety, design-consistency guardrails against generic AI-generated UI)

**Code quality** — `code-review-standards.md` (SOLID, design patterns and their common misfires, DRY/Rule of Three, YAGNI, anti-patterns) — language-agnostic, referenced by both coding-standards files rather than duplicated

**API & data** — `api-design-standards.md` (REST conventions, API inventory hygiene, resource-consumption limits), `database-migration-standards.md` (Flyway/Liquibase, zero-downtime patterns, least-privilege agent execution scope for schema changes), `git-commit-pr-standards.md`

**Production operations** — `resilience-standards.md`, `observability-standards.md` (logging/metrics/tracing/health/shutdown, plus security audit logging), `performance-standards.md`

**Protocols & integration** — `messaging-standards.md` (Kafka/RabbitMQ, plus broker access control), `webhook-standards.md`, `websocket-standards.md` (including Cross-Site WebSocket Hijacking), `server-sent-events-standards.md`, `graphql-api-standards.md`, `grpc-standards.md`, `soap-integration-standards.md` — trigger only for the protocol actually in use; the core stack is REST

**Security review** — `security-review-overview.md` (OWASP Top 10 *and* OWASP API Security Top 10 baselines, severity/confidence triage, CWE referencing), `backend-security-review.md` (24 vulnerability classes from SQL injection through HTTP parameter pollution and unsafe consumption of third-party APIs), `frontend-security-review.md`, `architecture-security-review.md` (trust boundaries, STRIDE, AI-agent credential scope)

**Deep security coverage** — `security-audit-workflow.md`, `authentication-session-security-standards.md`, `cryptography-standards.md`, `multi-tenancy-security-standards.md`, `business-logic-security-standards.md`, `deployment-infrastructure-security-standards.md` (containers, Kubernetes, CI/CD, cloud IAM, TLS/mTLS, object storage exposure)

**Artifacts** (`skills/artifacts/`) — fill-in templates the agent produces, not rules it follows: `pr-test-checklist.md`, `security-review-checklist.md`, `test-boilerplate-snippets.md`, `definition-of-done.md`, `ci-quality-gates.md` (the concrete SAST/DAST/supply-chain tool stack behind every mechanically-enforced rule above)

## Security posture

The security content here goes beyond a secure-coding checklist. It was built, then reviewed twice more specifically from a penetration tester's perspective — web app, API, and network — against the repo as it stood, closing gaps a code-review lens alone tends to miss: dependency confusion (not just known CVEs), object storage exposure, TLS/mTLS at the infrastructure layer, protocol-specific attack classes (gRPC reflection, GraphQL introspection/batching, WebSocket hijacking), dynamic/runtime testing (DAST) alongside static analysis, and software supply-chain integrity (SBOM, artifact signing, build provenance). See `project-plan-skill-files.md`'s changelog for the full reasoning behind each addition, including what was deliberately ruled out of scope.

## Extending this repo

One canonical file per skill, always. Before adding content:

1. Check whether it belongs in an existing file first — most genuinely new content extends a file that already owns that topic rather than needing a new one.
2. If it's a large, coherent cluster with no existing home, it earns a new file — indexed in `AGENTS.md`'s Skill Index and, if it's a fill-in template rather than a rule, in the Artifact Templates table.
3. Cross-reference instead of duplicating — if two files would otherwise repeat the same rule, one owns it and the other links to it.
4. Log the change in `project-plan-skill-files.md`, matching the existing round-by-round changelog format — what was added, why, and what was explicitly considered and rejected.

## Full history

`project-plan-skill-files.md` has the complete build history: the original design decisions, every round of additions since, and the reasoning behind each one — read it before assuming something is missing.
