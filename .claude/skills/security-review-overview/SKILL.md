---
name: security-review-overview
description: Use when performing any security review — shared OWASP Top 10 checklist, severity/triage classification, CWE referencing format. Prerequisite for backend-security-review, frontend-security-review, and architecture-security-review. Trigger whenever the user asks for a security review, vulnerability scan, or "check this for security issues" on any part of the codebase.
---

# Security Review Overview

Shared rules for every security review, regardless of layer. Stack-specific files (`/.claude/skills/backend-security-review/SKILL.md`, `/.claude/skills/frontend-security-review/SKILL.md`, `/.claude/skills/architecture-security-review/SKILL.md`) build on top of this file — read this one first.

## 1. OWASP Top 10 (2021) — Baseline Checklist

Every review should at minimum check for these, before moving to stack-specific vulnerability classes:

| # | Category | What to look for |
|---|---|---|
| A01 | Broken Access Control | Missing authorization checks, IDOR (accessing another user's resource by changing an ID), privilege escalation paths |
| A02 | Cryptographic Failures | Sensitive data stored/transmitted unencrypted, weak/outdated algorithms, hardcoded keys |
| A03 | Injection | SQL/JPQL, command, LDAP, or expression-language injection — unsanitized input reaching an interpreter |
| A04 | Insecure Design | Missing threat modeling for a sensitive flow, business logic that can be abused (e.g. no rate limit on password reset) |
| A05 | Security Misconfiguration | Default credentials, verbose error messages leaking stack traces, unnecessary exposed endpoints/ports |
| A06 | Vulnerable and Outdated Components | Dependencies with known CVEs, unpatched frameworks |
| A07 | Identification and Authentication Failures | Weak session management, missing MFA where required, predictable tokens |
| A08 | Software and Data Integrity Failures | Unsigned/unverified deserialization, CI/CD pipeline trusting unverified artifacts |
| A09 | Security Logging and Monitoring Failures | No audit trail for sensitive actions (login, permission change, data export), secrets logged in plaintext — see `/.claude/skills/observability-standards/SKILL.md` §6 for the standard to build one against |
| A10 | Server-Side Request Forgery (SSRF) | Server making requests to attacker-supplied URLs without validation |

This list is the entry point, not the whole review — `/.claude/skills/backend-security-review/SKILL.md` and `/.claude/skills/frontend-security-review/SKILL.md` cover stack-specific issues that sit underneath these categories in more depth.

## 1a. OWASP API Security Top 10 (2023) — For API Surfaces

The Web Top 10 above is the general baseline; when the thing under review is an API (which is most of this stack — REST/GraphQL/gRPC), also check it against the list pentesters actually use for APIs specifically. Most map onto content that already exists elsewhere in this repo under a different name — this table exists so nothing gets missed by only thinking in Web Top 10 terms:

| # | Category | Where it's covered here |
|---|---|---|
| API1 | Broken Object Level Authorization (BOLA) | Same as IDOR — `/.claude/skills/backend-security-review/SKILL.md` §6 |
| API2 | Broken Authentication | `/.claude/skills/authentication-session-security-standards/SKILL.md` |
| API3 | Broken Object Property Level Authorization | Mass assignment + excessive data exposure — `/.claude/skills/backend-security-review/SKILL.md` §7, §10 |
| API4 | Unrestricted Resource Consumption | `/.claude/skills/api-design-standards/SKILL.md` §12; rate limiting — `/.claude/skills/architecture-security-review/SKILL.md` §6 |
| API5 | Broken Function Level Authorization | `/.claude/skills/architecture-security-review/SKILL.md` §2 (authorization architecture) |
| API6 | Unrestricted Access to Sensitive Business Flows | `/.claude/skills/business-logic-security-standards/SKILL.md` |
| API7 | Server-Side Request Forgery (SSRF) | `/.claude/skills/backend-security-review/SKILL.md` §22 |
| API8 | Security Misconfiguration | `/.claude/skills/backend-security-review/SKILL.md` §5; `/.claude/skills/deployment-infrastructure-security-standards/SKILL.md` |
| API9 | Improper Inventory Management | New — `/.claude/skills/api-design-standards/SKILL.md` §11 |
| API10 | Unsafe Consumption of APIs | New — `/.claude/skills/backend-security-review/SKILL.md` §24 |

API9 and API10 were genuine gaps (nothing in this repo previously addressed a forgotten old API version being left reachable, or blindly trusting a third party's response) — closed alongside this table.

## 2. Severity / Triage Classification

| Severity | Definition | Example |
|---|---|---|
| **Critical** | Remotely exploitable, no auth required, leads to RCE, full auth bypass, or mass data exposure | Unauthenticated SpEL injection endpoint |
| **High** | Significant impact, but requires some precondition (valid low-privilege account, specific config) | IDOR exposing another user's PII when authenticated as any user |
| **Medium** | Real risk, but requires unusual conditions or has limited blast radius | Verbose error message leaking internal package structure |
| **Low** | Defense-in-depth gap, best-practice deviation, minimal direct exploitability alone | Missing `Cache-Control` header on a non-sensitive response |
| **Informational** | Not itself exploitable, but worth recording — a hardening opportunity or something that strengthens a future finding | Verbose but non-sensitive version banner |

Triage by **actual exploitability and impact**, not just by which OWASP category it falls under — a theoretical A03 injection with no reachable user input is not automatically High. Weigh: is authentication required, is authorization/privilege required, is user interaction required, is it remotely exploitable, what's the confidentiality/integrity/availability impact, how many users/tenants are affected, and what's the realistic business impact if exploited.

## 2a. Confidence Classification

Severity says how bad a finding is *if true*; confidence says how sure you are it's actually true. Tag every finding with both, independently:

| Confidence | Definition |
|---|---|
| **Confirmed** | Evidence demonstrates the vulnerable flow end-to-end and its actual impact — traced from source to sink, control gap verified. |
| **Likely** | Strong evidence exists (the flow and missing control are both visible in code) but full exploitability wasn't safely demonstrable — e.g. no test environment available to prove it live. |
| **Potential** | A suspicious pattern exists (dangerous API, missing-looking check) but confirming it needs more context — runtime config, a code path not yet traced, or business-rule knowledge you don't have yet. |

**Never present a Potential or Likely finding as Confirmed.** Preserve uncertainty when evidence is incomplete rather than rounding up to sound more authoritative — a report full of overstated findings trains reviewers to stop trusting it.

## 2b. False-Positive Discipline

Do not report a finding when the evidence in front of you demonstrably rules it out. Common false-positive traps in this stack:

- SQL injection, when parameterization is demonstrably in place for that exact query.
- XSS, when contextual output encoding is correctly applied at that sink.
- CSRF, automatically flagged on a stateless bearer-token API with no cookie-based session.
- IDOR, when server-side ownership/permission enforcement is demonstrably present for that endpoint.
- SSRF, when the destination URL is not attacker-controlled (fully hardcoded or from a trusted allow-list).
- A dependency CVE, without verifying the actually-resolved version and whether the vulnerable code path is reachable.
- Actuator/management endpoint exposure, without checking what it actually discloses and what access control sits in front of it.
- A broad `permitAll()`, without checking whether the endpoint it applies to is actually sensitive.
- Missing security headers, without considering whether the response is browser-facing at all (a machine-to-machine JSON API has a different header calculus than a page the browser renders).
- A dangerous-looking API (reflection, `Random`, an HTTP client) reported as a vulnerability by itself, with no attacker-controlled input shown reaching it.

Existence of a dangerous pattern is a *starting point for investigation*, not a finding on its own — trace it to attacker-controlled input and an actual missing control before reporting it as such.

## 3. CWE Referencing

Every finding logged in `/.claude/skills/security-review-checklist/SKILL.md` must cite the relevant CWE (Common Weakness Enumeration) ID — it gives the finding a precise, unambiguous identity beyond "looks like SQLi."

Common ones that recur in this stack:

| Issue | CWE |
|---|---|
| SQL Injection | CWE-89 |
| Cross-Site Scripting (XSS) | CWE-79 |
| Insecure Deserialization | CWE-502 |
| Missing Authorization | CWE-862 |
| Hardcoded Credentials | CWE-798 |
| CSRF | CWE-352 |
| Server-Side Request Forgery | CWE-918 |
| Path Traversal | CWE-22 |
| Insecure Direct Object Reference (IDOR) | CWE-639 |

## 4. General Secure Coding Principles

- **Least privilege** — every component, service account, and DB user gets only the access it needs, nothing broader "to be safe for later."
- **Defense in depth** — don't rely on a single control (e.g. frontend validation alone); enforce the same rule server-side regardless of what the client claims.
- **Fail securely** — on error, deny by default rather than falling open (a broken auth check should reject, not silently allow).
- **Validate input, encode output** — validate at the trust boundary on the way in; encode/escape appropriately for the context on the way out (HTML, SQL, shell, etc. each need different encoding).
- **Never trust the client** — any check that matters (authorization, price calculation, ownership) must be re-verified server-side even if the client already enforced it.

## 5. Reporting Findings

Log every finding in `/.claude/skills/security-review-checklist/SKILL.md` with: severity, CWE reference, file/line, description, and suggested fix. Don't just narrate findings in prose — the checklist format is what makes a review actionable and trackable across a PR.
