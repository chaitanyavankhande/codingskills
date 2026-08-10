# AGENTS.md

Root context file for any coding agent (Claude Code, Codex, Cursor, Cline, Windsurf, OpenHands, or other) working in this repository.

Stack: **Backend** — Spring Boot, Java, Kotlin. **Frontend** — React, TypeScript.

## How to use this file

Before writing code, writing tests, or reviewing a PR, find the matching row below and read that skill file **in full** before proceeding. These are team-agreed standards, not optional suggestions.

If you are starting a new feature or bug fix from a business requirement, always start with `feature-development-workflow.md` first — it governs the entire process end to end, including when to stop and ask the user questions and when to stop for plan approval.

If you are asked to perform a standalone security audit/pentest-style review of the codebase (not a single PR's diff), start with `security-audit-workflow.md` instead — it governs that process end to end.

## Skill Index

| Task | Skill file |
|---|---|
| Starting any new feature/change from a requirement | `/skills/feature-development-workflow.md` |
| A test fails, a bug is reported, or behavior doesn't match expectations | `/skills/systematic-debugging.md` |
| Standalone security audit / pentest-style codebase review | `/skills/security-audit-workflow.md` |
| Cross-cutting testing rules (pyramid, naming, coverage, CI gates) | `/skills/testing-overview.md` |
| Backend unit tests (Java/Kotlin) | `/skills/backend-unit-testing.md` |
| Backend integration tests (Spring Boot) | `/skills/backend-integration-testing.md` |
| Frontend unit tests (React/TypeScript) | `/skills/frontend-unit-testing.md` |
| Frontend integration/e2e tests | `/skills/frontend-integration-testing.md` |
| Backend coding conventions | `/skills/backend-coding-standards.md` |
| Frontend coding conventions | `/skills/frontend-coding-standards.md` |
| General code quality review (readability, duplication, complexity) | `/skills/code-review-standards.md` |
| REST API design (versioning, DTOs, pagination, error shape) | `/skills/api-design-standards.md` |
| Database migrations & schema changes (Flyway/Liquibase, JPA) | `/skills/database-migration-standards.md` |
| Git commit messages & PR format | `/skills/git-commit-pr-standards.md` |
| Security review — shared OWASP Top 10 checklist | `/skills/security-review-overview.md` |
| Security review — backend (Java/Kotlin/Groovy/Spring) | `/skills/backend-security-review.md` |
| Security review — frontend (TypeScript/React) | `/skills/frontend-security-review.md` |
| Security review — architecture/design level | `/skills/architecture-security-review.md` |
| Security review — authentication, sessions, cookies, JWT, OAuth/OIDC | `/skills/authentication-session-security-standards.md` |
| Security review — cryptography, key management, secure randomness | `/skills/cryptography-standards.md` |
| Security review — multi-tenant data isolation | `/skills/multi-tenancy-security-standards.md` |
| Security review — business logic (pricing, workflow bypass, race conditions, replay) | `/skills/business-logic-security-standards.md` |
| Security review — containers, Kubernetes, CI/CD, cloud IAM | `/skills/deployment-infrastructure-security-standards.md` |
| Concurrency, singleton state, async processing, scheduled jobs, external-call retries/circuit breaking, caching | `/skills/resilience-standards.md` |
| Structured logging, metrics, distributed tracing, health/readiness, graceful shutdown | `/skills/observability-standards.md` |
| Performance investigation, N+1 queries, resource pool sizing | `/skills/performance-standards.md` |
| Async messaging (Kafka/RabbitMQ/SQS), event publication, dead-letter handling | `/skills/messaging-standards.md` |
| Webhook receivers/senders (signature verification, replay protection) | `/skills/webhook-standards.md` |
| WebSocket connections (bidirectional real-time) | `/skills/websocket-standards.md` |
| Server-Sent Events (server-to-client streaming) | `/skills/server-sent-events-standards.md` |
| GraphQL schema/resolver design | `/skills/graphql-api-standards.md` |
| gRPC service definitions/implementations | `/skills/grpc-standards.md` |
| SOAP/WSDL integrations | `/skills/soap-integration-standards.md` |

## Artifacts

Outputs and references, not rule files — the first four are templates to fill in and attach to a PR; the last is a tooling reference for setting up a project's CI.

| Purpose | File |
|---|---|
| Per-PR test checklist | `/skills/artifacts/pr-test-checklist.md` |
| Per-PR security findings log | `/skills/artifacts/security-review-checklist.md` |
| Test boilerplate snippets per stack | `/skills/artifacts/test-boilerplate-snippets.md` |
| "Definition of done" quick reference | `/skills/artifacts/definition-of-done.md` |
| CI tool stack reference (backend + frontend) | `/skills/artifacts/ci-quality-gates.md` |

## Protocol and Integration Scope

The core stack is REST + Spring Boot/React as declared above. The protocol-specific files (GraphQL, gRPC, SOAP, WebSockets, SSE, messaging, webhooks) exist for when the codebase actually uses them — reading `/skills/grpc-standards.md` for a project with no gRPC code is wasted context. Trigger the relevant file only when the task actually touches that protocol; don't apply gRPC/GraphQL conventions to a plain REST endpoint or vice versa.

## Trusted Sources / Authority Order

When a question concerns standard or framework behavior and the skill files above don't cover it, prefer sources in this order:

1. Official specification / standards body (e.g. IETF RFC 9110 for HTTP, the GraphQL Specification)
2. Official framework documentation (Spring Framework/Boot Reference Docs, React docs)
3. Official language documentation (Java Language Specification, Kotlin docs, TypeScript docs)
4. Official security guidance (OWASP ASVS, OWASP API Security Project)
5. Established engineering standards and this repo's own skill files
6. High-quality industry references
7. Blog posts/tutorials — supplementary only, never authoritative on their own

When this repo's own skill files conflict with a generic recommendation from a lower-priority source, the skill file wins unless following it would compromise correctness or security (see the Skill Index's own note: skill file beats router, but nothing beats correctness/security).

## Non-negotiable rules

1. Never assume — if a requirement, expected behavior, or edge case is unclear, ask the user before proceeding.
2. Never skip the plan-approval gate defined in `feature-development-workflow.md`.
3. Always self-review changes against the relevant security-review file(s) before declaring work done.
4. When a skill file and this index disagree, the skill file wins — this index only routes, it does not override rules.
5. Never declare work done, or a bug fixed, based on what a command *should* output — run it in this session and read the real result (`/skills/feature-development-workflow.md` §6; `/skills/systematic-debugging.md` for anything that isn't an obvious one-line fix).

## Notes for specific tools

- **Claude Code / Cursor**: you also have native skill/rule auto-triggering (`.claude/skills/*/SKILL.md`, `.cursor/rules/*.mdc`). Those point back to the same canonical files listed above — this table is your fallback if auto-trigger doesn't fire.
- **Codex / Cline / Windsurf / OpenHands / others**: you have no auto-trigger. Treat the table above as your primary lookup — always check it before starting a task.
