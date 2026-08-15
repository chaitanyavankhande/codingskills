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

## Full File List (39 files: 33 skills + 1 router + 5 artifact templates)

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

### Orchestration (2)
- **feature-development-workflow.md** — End-to-end process: understand requirement → ask clarifying doubts (never assume) → investigate FE/BE code → produce change plan → **STOP for user approval** → implement using skills above → self-review using security skills.
- **systematic-debugging.md** — Root-causing process for bug fixes and failing tests: reproduce deterministically → isolate the true root cause (not the symptom) → hypothesize and fix at the right layer → verify with a real command run + a regression test. Includes a three-strikes-escalate rule for repeated failed fix attempts.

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

### Artifact Templates (5, not skills)
- **pr-test-checklist.md** — Per-PR checklist verifying tests meet standards.
- **security-review-checklist.md** — Per-PR findings log: severity, CWE ref, file/line, fix suggestion.
- **test-boilerplate-snippets.md** — Ready-to-paste starter templates per stack.
- **definition-of-done.md** — Quick-reference "done" criteria.
- **ci-quality-gates.md** — Concrete CI tool stack reference (Spotless, ArchUnit, JaCoCo, CodeQL+Semgrep, Dependency-Check, Gitleaks for backend; ESLint, tsc, npm audit, Playwright CI for frontend), each row cross-referenced to the skill file whose rule it mechanically enforces.

## Status
All content is delivered as Claude Code skills: 33 topic skills + 5 artifact-template skills, each a self-contained `.claude/skills/<name>/SKILL.md`, plus `CLAUDE.md` at the repo root holding project-wide context (stack, non-negotiable rules, trusted-source order). Discovered and triggered natively by Claude Code — no router file, no build step. (Built originally as a portable `/skills/` + `AGENTS.md` router architecture across six rounds — see round 7 immediately below for why and how that changed.)

**Later addition (2026-08-14, round 8 — impact analysis, and a token-cost lesson):** real use surfaced the largest remaining functional gap: a change made under these skills broke code elsewhere, because **nothing in the repo told an agent to find out what depends on the code it was about to modify.** Verified before building: no skill mentioned callers, usages, dependents, or references in the "who else uses this" sense (every existing hit for "caller"/"downstream" meant a *runtime* request originator or a network service), and the repo contained **zero search-tooling guidance of any kind** — grep/ripgrep/find-references appeared nowhere. `feature-development-workflow`'s Investigate step was entirely inward-looking ("what will I change") with no outward-looking counterpart. Added `change-impact-analysis`.

The second half of the lesson was about cost. A first version of this skill, written independently outside the repo, *worked* — it caught the impact — but consumed nearly a whole session's token budget on a very small change. The diagnosis shaped the design: a skill's body stays resident in context for the rest of the session once invoked, grep output is unbounded, and verifying call sites by reading whole files costs hundreds of lines that never leave context. So the skill runs **forked** (`context: fork`, `agent: Explore`, `background: false`) — searching happens in a throwaway context and only a compact report returns — and its method is triage-first: rather than *running* the toolchain (it fires before the edit exists, and the caller must run the suite itself regardless), it classifies each target by what the compiler *will* catch, then spends search budget only on the residue. Search discipline is count-before-read (`rg -c` first, then `-C 3`, never whole files), with fan-out >~30 returned as a verdict — `DO-NOT-EDIT-IN-PLACE`, meaning add-alongside-and-migrate — rather than as a workload.

Two structural problems fell out of the same root cause and were fixed alongside it. First, `feature-development-workflow`'s trigger keyed on how a request was *phrased* ("in prose rather than a specific isolated code snippet") rather than on the risk of the change, so a one-line typo fix pulled the full plan-gate cascade while a one-line edit to a 50-caller utility got no dependency check at all — diff size and blast radius are different axes and only the wrong one was modelled. Re-gated on risk. Second, **no skill anywhere required running the full existing test suite** — every rule was scoped to changed code or delegated to CI — so impact analysis would only have half-closed the loop; added to §6 Verification-before-completion.

A genuine tension had to be resolved rather than papered over: Change Scope Discipline forbids widening the diff, and impact analysis routinely finds call sites the plan never mentioned. The resolution is that these govern different things — Change Scope Discipline forbids *optional* changes (passengers), while a call site that won't compile after the approved change isn't optional, it's the change's true size, which the plan under-described. The structural anchor is a new **Impact / dependents** field in the step-3 plan template, so dependents are approved *at* the gate rather than argued about after it; discovered later, Rule 4 applies unchanged.

Explicitly rejected: duplicating the compatibility rules already owned by `api-design-standards` §7/§10/§11, `database-migration-standards` §3, `grpc-standards` §1, `messaging-standards` §7, `graphql-api-standards` §6, and `soap-integration-standards` §1 — the new skill routes to them by boundary instead; a `testing-overview` §5 home for the full-suite rule (that section is CI *gate policy*, and CI already runs everything — the gap was what the agent runs locally); and running builds or test suites inside the fork (slow, and the read-only Explore agent shouldn't). This round also sets the repo's **first precedent for sibling reference files** inside a skill directory (`references/compiler-blind-spots.md`, `references/search-recipes.md`) — justified because they are pure progressive disclosure: the fork can reach a `SAFE-IN-PLACE` verdict without loading either.

**Later addition (2026-08-14, round 7 — collapsed to Claude Code only):** the multi-tool portability goal behind the original Architecture Principle above (one canonical `/skills/*.md` file, generated per-tool output for whichever tools actually auto-trigger) was reconsidered and dropped: in practice this repo is only ever used through Claude Code, and the "Not yet built" per-tool pointer-file layer noted below was never going to get built for tools with no real users. Rather than keep maintaining `scripts/build-claude-skills.sh` (added, then debugged across several follow-up rounds — a hardcoded-description drift bug in its artifact handling was found and fixed the same week) for a portability goal nobody was drawing on, the generator and the canonical `/skills/` tree it read from were retired entirely. `.claude/skills/<name>/SKILL.md` — until this round, generated output with a `DO NOT EDIT` banner — became the sole, hand-maintained source: all 373 `/skills/<name>.md`-style cross-references across the 38 files were mechanically rewritten to `/.claude/skills/<name>/SKILL.md`, the generated-file banners were stripped, and the four references to `AGENTS.md`'s now-gone Skill Index (in `feature-development-workflow` and `security-audit-workflow`) were reworded by hand, since native auto-discovery replaces what that index did — there is no longer a routing table to point at. `AGENTS.md` itself, a router with no router left to serve, was replaced by `CLAUDE.md`, retaining only the content that was never about routing in the first place: stack description, non-negotiable rules, and trusted-source authority order. `README.md` was rewritten to match. This is a deliberate scope narrowing, not a bug fix — the portable architecture is fully recoverable from git history if multi-tool support is ever wanted again, not gone.

**Later addition (2026-08-10, round 6 — trim pass + certified-practitioner review):** two passes with opposite goals. First, a bloat review asked what could be *removed*: the "Referenced By" backlink sections at the bottom of four files were deleted after checking them against reality — `architecture-security-review.md`'s listed 1 file when 18 actually referenced it, `security-review-overview.md`'s listed 3 of 10, `testing-overview.md`'s listed 4 of 10, `code-review-standards.md`'s listed 3 of 6. Every one was materially stale, which is the argument against hand-maintained backlink indexes in general: `grep -rl` answers the same question in a second and never drifts. The verbatim restatement of "client-side validation is not a security control" in `business-logic-security-standards.md` §5 was collapsed to a cross-reference (kept its unique contribution — generalizing beyond §1's price/quantity case). Two self-corrections from earlier rounds: the Claude-Code-specific `.claude/agents/` YAML added to `database-migration-standards.md` §10 violated this repo's own portability-first principle and was rewritten as the tool-agnostic constraint, and `AGENTS.md`'s artifact-table caption ("these are fill-in templates") was made accurate after `ci-quality-gates.md`, a reference doc rather than a template, joined that table. Deliberately kept after review: `artifacts/test-boilerplate-snippets.md` and the SOLID examples in `code-review-standards.md` §2 — low value to an agent, real value to a human reading this repo as an engineering handbook, which is an audience this repo explicitly serves.

Second, a review through the lens of what a Spring-certified backend engineer and an experienced frontend lead would check for surfaced two genuine, load-bearing absences that five prior rounds had missed because every one of them had been looking through a security lens:
1. **Transaction management was entirely absent** — no guidance on where `@Transactional` belongs, the proxy self-invocation trap that silently makes the annotation inert, the default no-rollback-on-checked-exception behavior, or keeping slow I/O out of transactions. In a repo that covers payments, order state machines, and check-then-act races in depth, this was the largest remaining hole. `resilience-standards.md` had even been cross-referencing two files "for transaction boundaries" that never covered the topic — a broken pointer nobody had followed. Added `backend-coding-standards.md` §14 and fixed the dangling reference.
2. **Accessibility was entirely absent** from `frontend-coding-standards.md` — present only incidentally via RTL's `getByRole` query priority and one ESLint plugin row. Added §12 (semantic HTML over ARIA, labels, keyboard operability, focus management, alt text, color independence, WCAG 2.2 AA), tied back to the existing `getByRole` testing discipline, which is the same property checked from the other side.

Both were appended as new trailing sections rather than inserted mid-file, deliberately: roughly ten cross-references elsewhere in the repo point at `backend-coding-standards.md` §3/§4/§7/§8/§9/§13 by number, and renumbering to insert a section thematically would have silently broken all of them.

**Later addition (2026-08-10, round 5 — pentest council, second pass):** round 4 scoped its review to the core security files (`security-review-overview.md`, `backend-security-review.md`, `frontend-security-review.md`, `architecture-security-review.md`, auth/crypto/deployment-infra) but hadn't yet touched the protocol-specific files (`graphql-api-standards.md`, `grpc-standards.md`, `websocket-standards.md`, `server-sent-events-standards.md`, `messaging-standards.md`, `soap-integration-standards.md`) or `multi-tenancy-security-standards.md`, `business-logic-security-standards.md`, `observability-standards.md`. This round read all of them in full specifically to check for protocol-specific and infrastructure-adjacent attack classes a code-standards checklist tends to miss. `multi-tenancy-security-standards.md`, `business-logic-security-standards.md`, `graphql-api-standards.md` (introspection and batching/alias abuse were already explicitly covered in §7), and `soap-integration-standards.md` had no gaps — left unchanged. Seven genuine gaps were found and closed, all within existing files:

1. **Object storage exposure** — a public S3/GCS bucket is one of the most common real-world breaches and wasn't covered anywhere. Added `deployment-infrastructure-security-standards.md` §8.
2. **Dependency confusion / typosquatting** — distinct from the already-covered known-CVE scanning (a *malicious* package resolving instead of the intended one, not a vulnerable version of the right one). Added to `backend-security-review.md` §9 (Maven/internal-groupId angle) and `frontend-security-review.md` §5 (npm scoped-package angle).
3. **No software-supply-chain integrity tooling** — SBOM generation, artifact signing, and build provenance (the practical answer to OWASP A08, already listed but never operationalized). Added a new section to `artifacts/ci-quality-gates.md`.
4. **gRPC Server Reflection left enabled in production** — the gRPC analog of GraphQL introspection, which *was* already covered; this one wasn't. Added to `grpc-standards.md` §3.
5. **Cross-Site WebSocket Hijacking (CSWSH)** — the existing handshake-auth guidance covered token/cookie validation but not `Origin` header validation specifically, which matters when the auth mechanism is a cookie (standard CSRF tokens usually aren't wired into the WS handshake path). Added to `websocket-standards.md` §1.
6. **No broker-level access control** — `messaging-standards.md` covered consumer/producer application logic in depth (idempotency, retries, ordering) but never who's allowed to produce/consume on the broker itself, or that message payload deserialization carries the same risk as an HTTP body. Added §6.
7. **No standard for security audit logging** — `security-review-overview.md` §1 (OWASP A09) has always listed "no audit trail for sensitive actions" as a thing to check for, but no file explained how to build one, distinct from general operational logging. Added `observability-standards.md` §6 and linked the A09 row to it.

No new files this round either — every finding fit as a section or a few paragraphs within a file that already existed and already owned that topic, consistent with the "cover the gap in existing files first" principle established since round 1.

**Later addition (2026-08-10, round 4 — pentest council review):** the existing security content (`security-review-overview.md`, `backend-security-review.md`, `frontend-security-review.md`, `architecture-security-review.md`, `authentication-session-security-standards.md`, `cryptography-standards.md`, `deployment-infrastructure-security-standards.md`, `security-audit-workflow.md`) was reviewed from the perspective a hands-on penetration tester brings that a secure-coding checklist doesn't: a web-app pentester's lens (API-specific attack classes, parameter-handling edge cases pentesters fuzz for), a network pentester's lens (what's actually negotiated on the wire, not what the code claims), and an API/attack-surface lens (what's reachable that shouldn't be). Most candidate findings turned out to already be covered — JWT alg-confusion, OAuth PKCE/state/nonce, security headers, constant-time signature comparison (already in `webhook-standards.md` §2), and TLS version/cert-validation basics (already in `cryptography-standards.md` §5–6) were all already present and were left alone. Five genuine gaps were closed, all as additions to existing files — no new file was needed this round:

1. **No API-specific baseline.** The repo only checked against the OWASP Web Top 10; APIs (most of this stack) get pentested against OWASP API Security Top 10 (2023) specifically, a different list. Added `security-review-overview.md` §1a mapping all 10 API categories to existing coverage, which surfaced the two genuinely missing ones below.
2. **Improper API inventory management (API9)** — nothing stopped an old API version or a forgotten debug endpoint from staying reachable indefinitely. Added `api-design-standards.md` §11.
3. **Unrestricted resource consumption (API4)** — pagination caps existed, but no request-body-size or batch-array-size caps, and rate limiting was a single unenforced bullet. Added `api-design-standards.md` §12, and tightened the rate-limiting bullet in `architecture-security-review.md` §6 to flag limiting keyed on spoofable headers (a real, common pentest bypass).
4. **Unsafe consumption of third-party APIs (API10)** — every existing rule assumed the untrusted input was *inbound from a user*; a third-party API response or webhook payload gets the same blind trust a user request would never get. Added `backend-security-review.md` §24, plus §23 for HTTP Parameter Pollution (a classic pentest finding on duplicate query params that was simply never covered) and a tightened CORS example in §5 (origin-reflection via `allowedOriginPatterns` grants the same access as a literal wildcard but isn't caught by a text search for `"*"`).
5. **No network-layer TLS/mTLS coverage.** `cryptography-standards.md` covered algorithm/version *choice*; nothing covered what's actually enforced at the ingress/load-balancer/service-mesh layer, which is exactly what a network pentester scans for and application code review can't see. Added `deployment-infrastructure-security-standards.md` §7.

A sixth addition closed the loop operationally: `artifacts/ci-quality-gates.md` previously listed only static tools (SAST). Added a "Dynamic / Runtime Security Testing (DAST)" section — OWASP ZAP/Nuclei against a live test/staging deploy, plus a TLS-scan tool (`testssl.sh`/`sslyze`) — because everything in this repo up to this point only ever reads code; a pentest council's core objection would be "you have no control that actually tests the running system."

**Explicitly out of scope, and why:** external reconnaissance (subdomain enumeration, OSINT, DNS zone transfer testing) and physical/wireless/social-engineering attack vectors were considered and rejected — these are activities a human security team performs against a live target, not something expressible as a rule an AI coding agent follows while writing code in this repository. Post-exploitation/lateral-movement methodology was also rejected for the same reason — `security-audit-workflow.md` already scopes itself to a codebase assessment, not a red-team engagement, and that boundary was kept intentionally rather than blurred.

**Later addition (2026-08-10, round 3):** a research pass compared this repo against the current AI-coding-agent skill ecosystem (obra/superpowers, Anthropic's official skills repo, and 2026 Spring Boot + AI-agent field guides) to find genuinely missing content, not to chase naming trends — several viral single-behavior community skills (Ponytail's minimal-code ladder, Grill Me's requirement interrogation) turned out to already be equivalently, and more rigorously, covered by this repo's existing Change Scope Discipline and Understand-phase category sweep in `feature-development-workflow.md`, so nothing was changed there. Four real gaps were found and closed:
1. **Architecture enforcement was prose-only.** `backend-coding-standards.md` §1's layering rule ("a controller must never call a repository directly") had no mechanical backing — added §1a with an ArchUnit + Spring Modulith `verify()` example that turns it into a CI-enforced gate instead of a review-time reminder.
2. **No systematic debugging process existed**, only the happy-path feature workflow — added `systematic-debugging.md` (reproduce → isolate root cause → hypothesize & fix → verify, with a three-strikes-escalate rule), wired into `feature-development-workflow.md` steps 2, 5, and 6 and into `AGENTS.md`'s index and non-negotiable rules.
3. **"Confirm tests pass" was not enforced strongly enough** — a session could claim verification without having actually run a command. Tightened `feature-development-workflow.md` §6 and `definition-of-done.md` to require the actual command having been run and its real output read, added a frontend screenshot self-check, and added `AGENTS.md` non-negotiable rule 5.
4. **AI-agent-specific execution/credential scope was unaddressed** — added §3a to `architecture-security-review.md` (profile-based isolation, agent ignore files, no prod credentials ever) and §10 to `database-migration-standards.md` (least-privilege subagent example for schema changes specifically, since that's the highest-blast-radius operation an agent can be asked to perform unsupervised).

Two smaller additions closed lower-priority gaps: `frontend-coding-standards.md` §11 (design-token/component-library consistency, against generic AI-generated UI output) and a new artifact, `artifacts/ci-quality-gates.md` (the concrete backend/frontend CI tool stack — Spotless/ArchUnit/JaCoCo/CodeQL+Semgrep/Dependency-Check/Gitleaks and ESLint/tsc/npm audit/Playwright — each row cross-referenced to the rule it mechanically enforces, same "runnable infra is referenced, not absorbed as prose" principle as the existing `claude-code-security-review` Action reference).

Explicitly rejected as out of scope: Caveman-style output-token compression (a personal chat-productivity toggle, not a team coding standard) and a standalone Spring AI MCP-server-exposure file (folded into `systematic-debugging.md`'s "Tools for Root-Causing" instead, as one option among several rather than a dedicated skill — too infra-specific and 2026-frontier to warrant its own file yet).

**Later addition (2026-08-09, round 2):** a second user-supplied file, a Spring Boot/JVM security **audit methodology** (pentest-style codebase assessment, distinct in kind from the prescriptive coding-standards content already here) was reviewed. Its audit process/evidence discipline (confidence classification, false-positive guardrails, attack-chain correlation, structured finding format) was genuinely new and became `security-audit-workflow.md`, a second top-level orchestration file alongside `feature-development-workflow.md`. Its vulnerability catalog overlapped partly with existing security files — the overlapping parts (SQLi, SpEL, deserialization, actuator, IDOR, mass assignment, dependency CVEs) were left alone; 11 genuinely missing vulnerability classes (CSRF, path traversal, file upload/download, command/LDAP/template injection, log injection, open redirect, ReDoS, code-level SSRF) were added as new sections to `backend-security-review.md`; and five coherent clusters too large to fold into existing files became new dedicated files: `authentication-session-security-standards.md`, `cryptography-standards.md`, `multi-tenancy-security-standards.md`, `business-logic-security-standards.md`, `deployment-infrastructure-security-standards.md`. The source file itself was not added to the repo, same reasoning as round 1 below.

**Later addition (2026-08-09, round 1):** a user-supplied third-party backend skill file (ChatGPT-authored) was reviewed against this repo. Its substance largely overlapped with what already existed here (SOLID, DRY/YAGNI, DI, DTOs, REST conventions, migrations, security) — that overlap was left alone to avoid a second source of truth. Genuinely new, missing content was extracted and merged into existing files (change-scope discipline in `feature-development-workflow.md`, decision checklists in `code-review-standards.md`, money/date-time/dependency-management in `backend-coding-standards.md`) or split into 10 new dedicated files covering production-operations concerns (`resilience-standards.md`, `observability-standards.md`, `performance-standards.md`) and protocol/integration coverage (`messaging-standards.md`, `webhook-standards.md`, `websocket-standards.md`, `server-sent-events-standards.md`, `graphql-api-standards.md`, `grpc-standards.md`, `soap-integration-standards.md`). The source file itself was not added to the repo — see Architecture Principle above on one-canonical-file-per-skill.

**Not yet built, then superseded (see round 7 above):** the thin per-tool pointer files (`.claude/skills/<name>/SKILL.md` with frontmatter, `.cursor/rules/<name>.mdc`) that would have given Claude Code and Cursor native auto-trigger on top of the canonical `/skills/` content. This was never built as originally scoped — round 7 replaced the whole premise instead of finishing it, generating self-contained (not pointer) Claude Code skills and then making that generated output the permanent source once Cursor/Codex/Cline/Windsurf/OpenHands support was dropped.

## Open Decisions / Not Yet Finalized
- Exact coverage % thresholds for CI gates
- Exact tool choices to lock in per stack (e.g. Vitest vs Jest, Playwright vs Cypress)
- Whether Groovy needs its own file split later if usage grows
