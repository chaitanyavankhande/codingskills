---
name: architecture-security-review
description: Use when reviewing system-level or design-level security — trust boundaries, auth/authz architecture, secrets management, threat modeling. Trigger whenever the user asks for a security review of a design/architecture, a new service, a new integration, or a data flow — not a single file's code.
---

# Architecture Security Review

Prerequisite: read `/skills/security-review-overview.md` first for the OWASP baseline, severity classification, and CWE referencing format. This file covers design-level review — issues that live in how systems talk to each other, not in a single function's code. Use alongside `/skills/backend-security-review.md`/`/skills/frontend-security-review.md` for code-level findings.

## 1. Trust Boundaries

Identify every point where trust level changes, and confirm a control exists at each one:

```
Browser (untrusted) ──► API Gateway ──► Backend service ──► Database
                          ↑ boundary 1     ↑ boundary 2       ↑ boundary 3
```

- **Boundary 1 (client → server):** Never trust anything from the client — user ID, role, price, quantity — without server-side re-verification, even if the client "already checked."
- **Boundary 2 (service → service):** Internal services still need authentication between them — "it's internal" is not a control. Confirm service-to-service calls are authenticated (mTLS, signed service tokens, or equivalent), not just "reachable only from inside the VPC."
- **Boundary 3 (application → database):** Application DB credentials should carry least-privilege grants (no `DROP`/`ALTER` for a service account that only needs `SELECT`/`INSERT`/`UPDATE`).

For any new feature, diagram where data crosses a boundary and confirm a control exists at each crossing — don't just review the code within one box.

**Host and forwarded-header trust:** `Host`, `X-Forwarded-Host`, `X-Forwarded-Proto`, and `X-Forwarded-For` are client-influenceable unless a trusted proxy explicitly overwrites them before the request reaches the app. Don't build absolute URLs (password-reset links, OAuth callback URLs) or make security decisions from these headers unless the deployment's proxy configuration guarantees they're set by the proxy, not passed through from the client. Spring's `ForwardedHeaderFilter` should only be enabled when there's an actual trusted proxy in front rewriting these headers.

**Request smuggling awareness:** when multiple layers parse HTTP (proxy, load balancer, application server) with inconsistent `Transfer-Encoding`/`Content-Length` handling, requests can be smuggled between them. This needs infrastructure-level configuration review, not just application code — don't claim it from code review alone without inspecting the proxy chain, but do flag mismatched/duplicate `Transfer-Encoding`/`Content-Length` handling if the application terminates HTTP itself (embedded Tomcat/Netty behind a proxy).

## 2. Auth / Authz Architecture

**Authentication (who are you):**
- Centralized identity provider (OAuth2/OIDC) preferred over bespoke auth per service.
- Token lifecycle: short-lived access tokens, longer-lived refresh tokens, explicit revocation path (what happens when a user is deactivated — do outstanding tokens still work until they expire?).
- MFA for any account with elevated privilege (admin, financial operations).
- For implementation-level correctness (password hashing, session fixation, JWT/cookie validation, OAuth/OIDC flow details), see `/skills/authentication-session-security-standards.md` — this section covers the design choice, that file covers getting the implementation right.

**Authorization (what are you allowed to do):**
- Prefer RBAC (role-based) for straightforward permission sets; ABAC (attribute-based — e.g. "own resource only") when role alone isn't a fine-grained-enough model.
- Authorization checks belong at the service layer, enforced consistently — not duplicated ad-hoc per controller with drift between them (ties to `/skills/backend-security-review.md` §6 on IDOR, but at the design level: is there *one* authorization model, or five different ad-hoc checks across the codebase?).
- Deny by default — a new endpoint with no explicit authorization rule should be inaccessible, not open until someone remembers to lock it down.

## 3. Secrets Management

- No secrets (API keys, DB passwords, signing keys) committed to source control, ever — including in `application.yml`/`.env` files checked into git, even in a "private" repo.
- Use a secrets manager (Vault, AWS Secrets Manager, GCP Secret Manager, etc.) with runtime injection, not baked into container images or CI config in plaintext.
- Rotation: confirm there's an actual process for rotating credentials, not just initial secure storage — a leaked secret that's never rotated stays exploitable indefinitely.
- Least privilege on secret access itself — not every service needs read access to every secret.

### 3a. AI Coding Agent Scope

An AI coding agent (Claude Code, Codex, Cursor, or similar working in this repo) is a credential-access surface like any other tool, not an exception to the rules above — apply least privilege to what it can physically read and run, not just to what it's instructed not to do:

- **Profile-based isolation:** the agent should only ever run against `application-test.yml`/`application-dev.yml` (Testcontainers-backed or otherwise disposable), never `application-prod.yml`. Keep prod config physically out of reach rather than relying on the agent choosing not to open it.
- **Agent-specific ignore files:** exclude prod config, `.env` files, and any real credential material via `.claudeignore`/`.cursorignore` (or the equivalent for the tool in use) in addition to `.gitignore` — a file can be gitignored and still readable by an agent with filesystem access unless it's also excluded from the agent's own context.
- **Never hand an agent production credentials or a production database connection**, even for "just this one investigation" — the only environment an agent should be able to reach is a disposable Testcontainers stack or a read-only staging replica with synthetic data.
- If the application exposes runtime introspection to an agent (e.g. Spring AI's MCP server support, `@McpTool`-annotated methods, referenced in `/skills/systematic-debugging.md`), that exposure is itself a trust boundary per §1 above — put authentication in front of it and scope it to non-production the same way.

## 4. Threat Modeling — STRIDE Checklist

For any new significant feature or service, walk through each category and ask "could this happen here, and what stops it?":

| Threat | Question to ask |
|---|---|
| **S**poofing | Can someone impersonate a user or service? |
| **T**ampering | Can data be modified in transit or at rest without detection? |
| **R**epudiation | Can a user deny having performed an action, with no audit trail to disprove it? |
| **I**nformation Disclosure | Can data be exposed to someone who shouldn't see it? |
| **D**enial of Service | Can the system be made unavailable by excessive/malicious load? |
| **E**levation of Privilege | Can a low-privilege actor gain higher privilege? |

This doesn't need to be a heavyweight formal exercise for every PR — reserve full STRIDE walkthroughs for new services, new external integrations, or features touching payments/auth/PII. Smaller changes can reference the existing threat model for the system they extend.

## 5. Data Classification

Not all data carries the same risk — review whether handling matches classification:

| Class | Examples | Handling |
|---|---|---|
| Public | Marketing content | No special controls |
| Internal | Business metrics, internal docs | Access limited to employees, not exposed externally |
| Confidential | Customer PII, financial records | Encrypted at rest and in transit, access-logged, least-privilege access |
| Restricted | Auth credentials, payment card data | Strongest controls — encryption, strict access control, compliance scope (PCI-DSS if card data) |

Flag any Confidential/Restricted data flowing through a path (logs, third-party analytics, error tracking tools) that wasn't designed to handle that classification.

## 6. System-Level Defense in Depth

- Rate limiting on public endpoints, especially auth (login, password reset, OTP verification) — prevents brute-force and credential-stuffing. Key the limiter off something the client can't trivially rotate: an authenticated request should be limited by account/API-key identity, not IP alone, and if `X-Forwarded-For` or similar is used as part of the key at all, it must come from a trusted proxy that overwrites it, per the forwarded-header trust rule in §1 — an attacker-controlled `X-Forwarded-For` value defeats a per-IP limit keyed on it. See `/skills/api-design-standards.md` §12 for request/batch-level resource consumption limits, the complementary control.
- WAF or equivalent in front of public-facing services for baseline protection against known attack patterns.
- Network segmentation — database and internal services not directly reachable from the public internet, only through the application layer.
- Monitoring/alerting on anomalous patterns (spike in failed auth attempts, unusual data export volume) — ties to OWASP A09 (`/skills/security-review-overview.md` §1).

## 7. Referenced By

- `/skills/feature-development-workflow.md` — invoked for any new service, integration, or design with a non-trivial trust boundary
