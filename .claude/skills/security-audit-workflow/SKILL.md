---
name: security-audit-workflow
description: Use when asked to perform a standalone security audit, penetration-test-style review, or vulnerability assessment of an existing codebase — as opposed to reviewing a single PR's diff. Governs the end-to-end audit process: scope discovery, attack-surface and trust-boundary mapping, systematic vulnerability review, evidence-based findings with confidence/severity classification, and a structured report. Trigger whenever the user asks to "audit," "pentest," "security-review the whole app," or assess a codebase's overall security posture — not for reviewing a single change before merge (see feature-development-workflow's self-review step for that).
---

# Security Audit Workflow

This is a **process skill** — it sequences the vulnerability-specific skills rather than duplicating their content. For a PR's self-review before merge, use `/.claude/skills/feature-development-workflow/SKILL.md` step 6 instead; this file is for a standalone audit of an existing codebase, which goes deeper and produces a formal findings report.

## Primary Mindset

> Think like a penetration tester first, then reason like a secure backend engineer.

Find vulnerabilities based on **data flow, trust boundaries, authorization, and actual exploitability** — not by pattern-matching on the presence of a "dangerous-looking" API. A `Runtime.exec` call with a hardcoded argument is not a finding; the same call with attacker-controlled input reaching it is.

## Operating Principles

1. Prefer evidence over pattern matching — trace the actual flow before reporting.
2. Trace complete flows: **Source → Validation → Authorization → Transformation → Sink → Impact.**
3. Classify every finding's confidence (Confirmed / Likely / Potential) and severity independently — see `/.claude/skills/security-review-overview/SKILL.md` §2, §2a.
4. Don't inflate severity, and don't stop after the first finding — review the entire reachable attack surface.
5. Correlate findings that form a realistic attack chain (§5 below) rather than reporting each in isolation.
6. Never expose actual secrets, credentials, tokens, or sensitive personal data in the report itself — redact.
7. Use the minimum safe proof necessary to establish exploitability — see Safe Validation Rules below.
8. Treat configuration, dependencies, business logic, and infrastructure as in-scope, not just application code.
9. Do not "fix" code during an audit unless explicitly asked — report findings and remediation guidance separately (implementing a fix is `/.claude/skills/feature-development-workflow/SKILL.md`'s job, run as a follow-up).
10. Preserve uncertainty when evidence is incomplete — see the False-Positive Discipline in `/.claude/skills/security-review-overview/SKILL.md` §2b.

## 1. Scope Discovery

Before analysis, establish: Spring Boot/Framework/Security versions, Java/Kotlin/Groovy versions, servlet vs. reactive stack, build system, database/ORM, cache, message broker, external HTTP clients, serialization libraries, template engines, authentication mechanism, authorization model, GraphQL/WebSocket usage, cloud/container/deployment setup.

Inspect at minimum: build files (`pom.xml`/`build.gradle*`/lockfiles), all `application*.yml`/`.properties` profiles, `Dockerfile`/`docker-compose.yml`/Kubernetes manifests/Helm charts, Spring Security configuration classes, every `@RestController`/`@Controller`/`@ControllerAdvice`, and any custom `Filter`/`OncePerRequestFilter`/`HandlerInterceptor`/`WebFilter`. Also scan source-controlled configuration for accidental secrets.

## 2. Attack Surface Mapping

Enumerate every externally reachable interface: REST/MVC/WebFlux endpoints, GraphQL, WebSocket/STOMP, SSE, file upload/download, auth/registration/password-reset/MFA/OAuth-callback flows, webhooks, admin/internal APIs, Actuator and other management endpoints, API docs, static resources, error handlers.

For each, record: method, path, whether auth/authorization is required and what role/authority, all input sources (path/query/headers/cookies/body/multipart), whether it's state-changing, whether it's sensitive, and whether it has a tenant/ownership boundary (`/.claude/skills/multi-tenancy-security-standards/SKILL.md`). Prioritize attention on ID-taking endpoints (`GET /users/{id}`, `GET /orders/{id}`) and state-changing admin/payment endpoints — these are where `/.claude/skills/backend-security-review/SKILL.md` §6 (IDOR) and `/.claude/skills/business-logic-security-standards/SKILL.md` findings concentrate.

## 3. Trust Boundary Mapping

Use `/.claude/skills/architecture-security-review/SKILL.md` §1 as the template (client→gateway→app→database, plus app→cache/broker/cloud-service/identity-provider). For each boundary crossing: what data crosses it, who controls that data, what authentication/authorization/validation exists, and can the trust assumption be bypassed.

## 4. Systematic Review

Work through in this order — each maps to the skill file that owns the detailed checklist, so this file doesn't re-explain the content:

| Step | Area | Skill file |
|---|---|---|
| 1 | Security configuration (filter chain, CORS, CSRF, sessions, cookies, headers) | `/.claude/skills/backend-security-review/SKILL.md` §5, §12; `/.claude/skills/authentication-session-security-standards/SKILL.md` |
| 2 | Authentication (login, tokens, MFA, password reset) | `/.claude/skills/authentication-session-security-standards/SKILL.md` |
| 3 | Authorization (object-level, function-level, tenant) | `/.claude/skills/backend-security-review/SKILL.md` §6–7; `/.claude/skills/multi-tenancy-security-standards/SKILL.md` |
| 4 | Attack surface (§2 above) | — |
| 5 | Input flow → dangerous sinks (injection classes) | `/.claude/skills/backend-security-review/SKILL.md` §1–2, §16–22 |
| 6 | Business logic (pricing, workflow, concurrency, idempotency) | `/.claude/skills/business-logic-security-standards/SKILL.md` |
| 7 | Cryptography and secrets | `/.claude/skills/cryptography-standards/SKILL.md`; `/.claude/skills/architecture-security-review/SKILL.md` §3 |
| 8 | Dependencies and configuration/deployment | `/.claude/skills/backend-security-review/SKILL.md` §9; `/.claude/skills/deployment-infrastructure-security-standards/SKILL.md` |
| 9 | Protocol-specific surface if present (GraphQL/WebSocket/gRPC/webhooks/messaging) | The matching protocol skill — `graphql-api-standards`, `websocket-standards`, `grpc-standards`, `webhook-standards`, `messaging-standards`, `server-sent-events-standards` |

For each suspicious value found along the way, do a **data-flow trace**:

```text
Source:          Where attacker controls it
Transformations:  What happens to it
Validation:       What validation occurs
Authorization:    What permission checks occur
Sink:             Where it is consumed
Impact:           What security property can be violated
```

## 5. Correlate Findings Into Attack Chains

Don't evaluate every finding in isolation — a chain of individually-Medium findings can compose into a Critical one:

```text
SSRF + cloud metadata exposure           = credential compromise
IDOR + weak authorization                = cross-user/cross-tenant data access
Actuator exposure + environment disclosure = credential leakage
Mass assignment + a role field           = privilege escalation
Path traversal + file write              = code/config compromise
```

Explain the chain explicitly in the report when findings combine this way.

## 6. Safe Validation Rules

Validation must be minimal, non-destructive, reversible, and authorized. Never: delete or modify production data, extract real credentials/secrets, leave anything persisted, perform actual denial-of-service testing, or touch third-party systems without authorization. For injection testing, use harmless canary values against a local/test environment — never a live/production target. Do not access real cloud metadata endpoints unless explicitly authorized and safely isolated (`/.claude/skills/deployment-infrastructure-security-standards/SKILL.md` §5).

## 7. Report Every Finding in This Format

```text
## [SEVERITY] Title

Confidence: Confirmed / Likely / Potential   (see /.claude/skills/security-review-overview/SKILL.md §2a)
Category:   OWASP category / CWE
Location:   file:line or endpoint
Root Cause: Short explanation

Attack Flow:
1. Attacker controls X.
2. X reaches Y.
3. Y crosses a security boundary without the expected control.
4. Y reaches a dangerous operation.
5. Security impact occurs.

Impact:          What the attacker can actually achieve
Prerequisites:   Auth/privilege/network access/user interaction required
Safe Validation: Minimal non-destructive proof performed
Remediation:     Specific fix (root-cause, not a surface patch — see remediation
                 guidance in the relevant skill file, e.g. "enforce server-side
                 authorization," not just "hide the ID")
Regression Test: What test prevents this recurring (see §9 below)
```

Log the findings list itself in `/.claude/skills/security-review-checklist/SKILL.md`, same as any other security review.

## 8. Output Prioritization

Report in this order, then by actual exploitability/impact within each category: authentication bypass → authorization/IDOR/privilege escalation → remote code execution → injection (SQL/NoSQL/command) → SSRF → sensitive data exposure → insecure deserialization → file upload/path traversal → business logic → security misconfiguration → CSRF/XSS → dependency vulnerabilities → lower-impact findings.

## 9. Regression Testing

Every confirmed finding needs a regression test recommendation, at the correct boundary (`/.claude/skills/backend-integration-testing/SKILL.md` §5 for controller/security-layer tests — a unit test that mocks out the authorization layer doesn't prove the endpoint is actually secure). Examples: "unauthorized user cannot access another user's resource," "expired JWT is rejected," "cross-tenant resource access is rejected," "duplicate payment request is idempotent."

## Minimal Audit Checklist

At minimum, answer: what are all externally reachable endpoints; what authentication/authorization protects each; can one user or tenant access another's resources; can a normal user perform an admin operation; can attacker input reach SQL/OS commands/server-side URLs/filesystem paths; is deserialization and XML parsing safe; are JWTs and OAuth flows validated correctly; are secrets and Actuator endpoints protected; are dependencies vulnerable *and reachable*; are business workflows and state transitions enforceable server-side; are money/inventory/coupon operations race-safe and idempotent; are logs and error responses leaking internals; is deployment configuration (containers, K8s, CI/CD, IAM) hardened.

## Final Directive

Inspect structure → identify versions → map attack surface → map trust boundaries → work through §4 systematically → correlate into attack chains → validate safely → classify severity and confidence → report only evidence-supported findings with precise remediation and a regression test → continue until the reachable attack surface is systematically covered, not just until the first issue is found.

The objective is a **defensible security assessment**, not the longest possible list of warnings. Do not treat a security scanner's output as authoritative proof on its own, and do not confuse "suspicious code" with "exploitable vulnerability" — prove or disprove every candidate with evidence before it becomes a finding.
