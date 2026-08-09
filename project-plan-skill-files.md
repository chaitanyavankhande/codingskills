# Project Plan: Skill Files for Spring Boot + React/TS Development

## Goal
Build a set of reusable "skill" instruction files that teach coding agents (Claude Code, Codex, Cursor, Cline, Windsurf, OpenHands, and future tools) how to:
- Write unit and integration tests correctly (backend + frontend)
- Follow coding standards (backend + frontend)
- Review code for security vulnerabilities (OWASP + stack-specific + architecture-level)
- Run a disciplined, non-assuming feature-development workflow

Stack: **Backend** — Spring Boot, Java, Kotlin. **Frontend** — React, TypeScript.

## Architecture Principle
One canonical content file per skill = single source of truth. Each coding tool has its own way of discovering skills:

| Tool | Discovery mechanism | Auto-trigger? |
|---|---|---|
| Claude Code | `.claude/skills/*/SKILL.md` (YAML frontmatter: name, description) | Yes |
| Cursor | `.cursor/rules/*.mdc` (frontmatter: globs) | Yes |
| Codex CLI | `AGENTS.md` | No — reads whole file |
| Cline | `.clinerules/` | No |
| Continue.dev | `.continuerules` / config yaml | No |
| Windsurf | `.windsurfrules` | No |
| OpenHands | `AGENTS.md` (same convention as Codex) | No |

To avoid duplicating content across tools, each tool gets a thin "pointer" file (frontmatter + "see /skills/xyz.md"), while the actual rules live once in `/skills/`. `AGENTS.md` acts as the universal router/index, read by every tool as fallback context, and as the primary router for tools with no auto-trigger.

```
/skills/                                   ← canonical content, single source of truth
  testing-overview.md
  backend-unit-testing.md
  backend-integration-testing.md
  frontend-unit-testing.md
  frontend-integration-testing.md
  backend-coding-standards.md
  frontend-coding-standards.md
  security-review-overview.md
  backend-security-review.md
  frontend-security-review.md
  architecture-security-review.md
  feature-development-workflow.md
  resilience-standards.md                  ← concurrency, async, scheduled jobs, retries/circuit breaking, caching
  observability-standards.md                ← structured logging, metrics, tracing, health, graceful shutdown
  performance-standards.md                  ← N+1, indexes, resource bounding, optimization priority
  messaging-standards.md                    ← Kafka/RabbitMQ-style async messaging
  webhook-standards.md                      ← webhook receivers/senders
  websocket-standards.md                    ← bidirectional real-time
  server-sent-events-standards.md           ← server-to-client streaming
  graphql-api-standards.md                  ← GraphQL schema/resolver design
  grpc-standards.md                         ← gRPC service design
  soap-integration-standards.md             ← SOAP/WSDL integrations
  security-audit-workflow.md                ← standalone codebase security audit process (orchestration, like feature-development-workflow.md)
  authentication-session-security-standards.md ← password/session/JWT/cookie/OAuth security
  cryptography-standards.md                 ← algorithm/key/randomness choices
  multi-tenancy-security-standards.md       ← tenant isolation across queries/cache/storage/jobs
  business-logic-security-standards.md      ← price/workflow manipulation, business-logic race conditions
  deployment-infrastructure-security-standards.md ← containers, K8s, CI/CD, cloud IAM

.claude/skills/<name>/SKILL.md             ← frontmatter + pointer to /skills/<name>.md
.cursor/rules/<name>.mdc                   ← frontmatter + pointer to /skills/<name>.md
AGENTS.md                                  ← root router: task → which skill file table
```

## Full File List (37 files: 32 skills + 1 router + 4 artifact templates)

### Router (1)
- **AGENTS.md** — Table mapping "task → which skill file to read." Universal fallback/router for every tool.

### Testing (5)
- **testing-overview.md** — Shared cross-cutting rules: test pyramid, naming conventions, coverage thresholds, CI gate policy.
- **backend-unit-testing.md** — Java/Kotlin unit tests: JUnit5, Mockito/MockK, AssertJ, Given-When-Then, mock philosophy.
- **backend-integration-testing.md** — Spring Boot integration tests: @SpringBootTest, Testcontainers, WireMock, test slices.
- **frontend-unit-testing.md** — React+TS component tests: Vitest/Jest, RTL, mocking hooks/API calls.
- **frontend-integration-testing.md** — Frontend integration/e2e: Playwright/Cypress, MSW, user-flow testing.

### Coding Standards (2)
- **backend-coding-standards.md** — Layering, DI, exception handling, DTO/entity separation, logging.
- **frontend-coding-standards.md** — Component structure, state management, hooks patterns, folder structure, prop typing.

### Security Review (4)
- **security-review-overview.md** — Shared OWASP Top 10 checklist, severity/triage classification, CWE referencing.
- **backend-security-review.md** — Java/Kotlin/Groovy + Spring-specific vulns: deserialization, SpEL injection, actuator exposure, Spring Security misconfig, dependency CVEs.
- **frontend-security-review.md** — TS/React-specific vulns: XSS, prototype pollution, insecure token storage, CSRF, dependency risks.
- **architecture-security-review.md** — Trust boundaries, auth/authz architecture, secrets management, threat modeling.

### Orchestration (1)
- **feature-development-workflow.md** — End-to-end process: understand requirement → ask clarifying doubts (never assume) → investigate FE/BE code → produce change plan → **STOP for user approval** → implement using skills above → self-review using security skills.

### Additional Standards (4)
- **code-review-standards.md** — General code quality review: readability, duplication, naming, cyclomatic complexity, dead code. Distinct from security review.
- **api-design-standards.md** — REST API conventions: versioning, request/response DTO shape, pagination, error response format, HTTP status usage.
- **database-migration-standards.md** — Flyway/Liquibase migration rules, JPA entity/schema design, migration naming, rollback safety.
- **git-commit-pr-standards.md** — Commit message format, PR title/description template, branch naming conventions.

### Production Operations (3)
- **resilience-standards.md** — Spring singleton state/concurrency safety, async processing, scheduled jobs, external-call timeouts/retries/backoff/circuit breaking, caching.
- **observability-standards.md** — Structured logging fields, metrics (Micrometer), distributed tracing (OpenTelemetry), health/readiness, graceful shutdown.
- **performance-standards.md** — Optimization priority order, N+1 queries, missing indexes, unbounded queries/queues, resource pool bounding.

### Protocols & Integration (7)
- **messaging-standards.md** — Async messaging (Kafka/RabbitMQ/SQS): idempotency, dedup, DLQ, ordering, transactional outbox, commands vs events, schema evolution.
- **webhook-standards.md** — Webhook receivers/senders: signature verification, replay protection, respond-fast/process-async.
- **websocket-standards.md** — Bidirectional real-time: auth on connect, per-channel authz, backpressure, reconnect handling.
- **server-sent-events-standards.md** — Server-to-client streaming: event IDs/reconnection, keepalives, proxy behavior.
- **graphql-api-standards.md** — Schema design, field-level authorization, query depth/complexity limits, data loaders, schema evolution.
- **grpc-standards.md** — Protobuf compatibility, deadlines, retry semantics, streaming lifecycle, error mapping.
- **soap-integration-standards.md** — WSDL contract discipline, SOAP faults, XXE, integration boundary isolation.

### Security Audit & Deep Security Coverage (6)
- **security-audit-workflow.md** — Orchestration for a standalone, pentest-style codebase audit (distinct from the lightweight PR self-review in `feature-development-workflow.md`): scope discovery, attack-surface/trust-boundary/data-flow mapping, evidence-based findings with confidence + severity classification, attack-chain correlation, structured report format, regression-test recommendations.
- **authentication-session-security-standards.md** — Password hashing, brute-force/enumeration protection, session fixation/invalidation, cookie flags, Spring Security headers, JWT validation specifics, MFA, OAuth/OIDC flow security (redirect URI, state, nonce, PKCE, code reuse).
- **cryptography-standards.md** — No custom crypto, secure randomness (SecureRandom vs Random), symmetric encryption mode/IV handling, key management/rotation, algorithm selection table.
- **multi-tenancy-security-standards.md** — Tenant ID derivation and enforcement across queries, cache keys, object storage paths, background jobs, search indexes, event consumers.
- **business-logic-security-standards.md** — Client-supplied price/quantity trust, workflow/state-transition bypass, check-then-act race conditions in money/inventory flows, replay/idempotency for payments and orders.
- **deployment-infrastructure-security-standards.md** — Container hardening (non-root, no baked secrets), Kubernetes pod security/RBAC/network policy, CI/CD secret exposure, cloud IAM least-privilege, SSRF via cloud metadata endpoints.

### Artifact Templates (4, not skills)
- **pr-test-checklist.md** — Per-PR checklist verifying tests meet standards.
- **security-review-checklist.md** — Per-PR findings log: severity, CWE ref, file/line, fix suggestion.
- **test-boilerplate-snippets.md** — Ready-to-paste starter templates per stack.
- **definition-of-done.md** — Quick-reference "done" criteria.

## Status
All 37 files drafted and delivered: 32 skill files + `AGENTS.md` router + 4 artifact templates. Canonical content lives in `/skills/`; `AGENTS.md` is the universal router at repo root.

**Later addition (2026-08-09, round 2):** a second user-supplied file, a Spring Boot/JVM security **audit methodology** (pentest-style codebase assessment, distinct in kind from the prescriptive coding-standards content already here) was reviewed. Its audit process/evidence discipline (confidence classification, false-positive guardrails, attack-chain correlation, structured finding format) was genuinely new and became `security-audit-workflow.md`, a second top-level orchestration file alongside `feature-development-workflow.md`. Its vulnerability catalog overlapped partly with existing security files — the overlapping parts (SQLi, SpEL, deserialization, actuator, IDOR, mass assignment, dependency CVEs) were left alone; 11 genuinely missing vulnerability classes (CSRF, path traversal, file upload/download, command/LDAP/template injection, log injection, open redirect, ReDoS, code-level SSRF) were added as new sections to `backend-security-review.md`; and five coherent clusters too large to fold into existing files became new dedicated files: `authentication-session-security-standards.md`, `cryptography-standards.md`, `multi-tenancy-security-standards.md`, `business-logic-security-standards.md`, `deployment-infrastructure-security-standards.md`. The source file itself was not added to the repo, same reasoning as round 1 below.

**Later addition (2026-08-09, round 1):** a user-supplied third-party backend skill file (ChatGPT-authored) was reviewed against this repo. Its substance largely overlapped with what already existed here (SOLID, DRY/YAGNI, DI, DTOs, REST conventions, migrations, security) — that overlap was left alone to avoid a second source of truth. Genuinely new, missing content was extracted and merged into existing files (change-scope discipline in `feature-development-workflow.md`, decision checklists in `code-review-standards.md`, money/date-time/dependency-management in `backend-coding-standards.md`) or split into 10 new dedicated files covering production-operations concerns (`resilience-standards.md`, `observability-standards.md`, `performance-standards.md`) and protocol/integration coverage (`messaging-standards.md`, `webhook-standards.md`, `websocket-standards.md`, `server-sent-events-standards.md`, `graphql-api-standards.md`, `grpc-standards.md`, `soap-integration-standards.md`). The source file itself was not added to the repo — see Architecture Principle above on one-canonical-file-per-skill.

**Not yet built:** the thin per-tool pointer files (`.claude/skills/<name>/SKILL.md` with frontmatter, `.cursor/rules/<name>.mdc`) that give Claude Code and Cursor native auto-trigger on top of the canonical content. Every tool already works today by reading `AGENTS.md` + the linked `/skills/*.md` files directly — the pointer files are a pure enhancement for auto-discovery in those two tools specifically.

## Open Decisions / Not Yet Finalized
- Exact coverage % thresholds for CI gates
- Exact tool choices to lock in per stack (e.g. Vitest vs Jest, Playwright vs Cypress)
- Whether Groovy needs its own file split later if usage grows
