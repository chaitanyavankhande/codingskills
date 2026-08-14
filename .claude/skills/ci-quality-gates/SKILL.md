---
name: ci-quality-gates
description: Reference for the concrete CI tool stack that mechanically enforces this repo's rules — Spotless, ArchUnit, Error Prone, JaCoCo, CodeQL, Semgrep, OWASP Dependency-Check, Gitleaks, ESLint, tsc, SBOM and artifact signing, DAST. Use when setting up or reviewing a project's CI pipeline and quality gates.
---

# CI Quality Gates — Tool Reference

This is a **reference checklist of runnable infrastructure**, not a rule file — it names the concrete tools that mechanically enforce the standards already described in prose elsewhere in this repo. Wire these into CI once per project; don't re-explain what they check here, follow the cross-referenced skill file for the actual rule.

Same category as the [`claude-code-security-review`](https://github.com/anthropics/claude-code-security-review) GitHub Action referenced from `/.claude/skills/security-audit-workflow/SKILL.md` — runnable tooling is installed and configured, not absorbed as prose into a skill file (see the Architecture Principle in `project-plan-skill-files.md`).

## Backend (Spring Boot / Java / Kotlin)

| Purpose | Tool | Enforces |
|---|---|---|
| Formatting | [Spotless](https://github.com/diffplug/spotless) (+ Spring Java Format for Java) | Consistent style, applied automatically — not a human debate |
| Lint | Checkstyle (minimal ruleset) | Naming, Javadoc — Spotless already covers most formatting |
| Bug detection | Error Prone + [NullAway](https://github.com/uber/NullAway) | Catches NPE-class bugs and API misuse at compile time |
| Architecture | ArchUnit + `Spring Modulith verify()` | `/.claude/skills/backend-coding-standards/SKILL.md` §1a — layering/module boundaries as a build failure, not a review comment |
| Coverage | JaCoCo | `/.claude/skills/testing-overview/SKILL.md` §4 thresholds |
| SAST | CodeQL + Semgrep | `/.claude/skills/backend-security-review/SKILL.md` — catches the vulnerability classes in that file mechanically, not just at review time |
| Dependency/CVE scanning | OWASP Dependency-Check or Snyk (+ GitHub Dependabot) | `/.claude/skills/backend-coding-standards/SKILL.md` §13, `/.claude/skills/backend-security-review/SKILL.md` §9 |
| Secret scanning | Gitleaks (+ GitHub Push Protection) | `/.claude/skills/architecture-security-review/SKILL.md` §3 — catches a committed secret before merge, not after |
| Pre-commit | [Lefthook](https://lefthook.dev/) running Spotless + a quick unit-test subset | Fast local feedback before CI even runs |

## Frontend (React / TypeScript)

| Purpose | Tool | Enforces |
|---|---|---|
| Formatting | Prettier | Consistent style, applied automatically |
| Lint | ESLint (`eslint-plugin-react-hooks`, `eslint-plugin-jsx-a11y`) | `/.claude/skills/frontend-coding-standards/SKILL.md` §4 (Rules of Hooks), basic accessibility |
| Type safety | `tsc --noEmit` | `/.claude/skills/frontend-coding-standards/SKILL.md` §7 — a new `any` or type error fails the build, not just the editor's red squiggle |
| Dependency/CVE scanning | `npm audit` or Snyk | Same principle as the backend table — known-vulnerable dependencies block merge, not just get noted |
| E2E in CI | Playwright (headless, CI mode) | `/.claude/skills/frontend-integration-testing/SKILL.md` — the suite described there actually running on every PR |

## Software Supply Chain Integrity

Complements the dependency-CVE scanning already in the tables above (which checks dependencies for *known vulnerabilities*) with tooling that addresses OWASP A08, Software and Data Integrity Failures (`/.claude/skills/security-review-overview/SKILL.md` §1) — whether the artifact you deploy is actually the one you built, from the dependencies you think it has:

| Purpose | Tool | Enforces |
|---|---|---|
| Software Bill of Materials | [Syft](https://github.com/anchore/syft) / CycloneDX Maven or npm plugin | A complete, queryable inventory of every dependency actually shipped — dependency confusion (`/.claude/skills/backend-security-review/SKILL.md` §9, `/.claude/skills/frontend-security-review/SKILL.md` §5) and future CVE disclosures are both far faster to respond to with an SBOM already on hand than by reconstructing "what did we actually ship" after the fact |
| Artifact/image signing | [cosign](https://github.com/sigstore/cosign) (Sigstore) | Verifies the container image deployed is the exact one CI built — not tampered with or substituted between build and deploy |
| Build provenance | [SLSA](https://slsa.dev/) provenance generation (GitHub Actions/GitLab built-in attestation, or `slsa-github-generator`) | An auditable, tamper-evident record of how an artifact was built and from what source — what a supply-chain incident investigation needs and what "trust the CI pipeline" alone doesn't provide |

## Dynamic / Runtime Security Testing (DAST)

Everything in the two tables above is **static** — it reads code/config without running the app. A pentest finds a different class of bug: one that only exists in the running system's actual behavior (a security header missing on the real response, an endpoint reachable that shouldn't be, TLS config weaker than the code implies). Close that gap with a dynamic scan against a real running instance, not just static analysis:

| Purpose | Tool | Enforces |
|---|---|---|
| Baseline dynamic scan | [OWASP ZAP](https://www.zaproxy.org/) baseline/full scan, or [Nuclei](https://github.com/projectdiscovery/nuclei) | Runs against the deployed test/staging environment in CI post-deploy — catches missing security headers (`/.claude/skills/frontend-security-review/SKILL.md` §8), reachable debug/actuator endpoints (`/.claude/skills/backend-security-review/SKILL.md` §4), and other issues only visible on a live instance |
| TLS/cipher configuration scan | `testssl.sh` or `sslyze` | `/.claude/skills/deployment-infrastructure-security-standards/SKILL.md` §7 — verifies the *actual* negotiated TLS configuration, not just what the code/config claims |
| Authenticated API scan | ZAP or Nuclei run with a valid test-account session/token | Broken access control classes (`/.claude/skills/backend-security-review/SKILL.md` §6, OWASP API1) that an unauthenticated scan can't reach at all |

Run against a disposable test/staging environment only, never production — same non-destructive, authorized-scope discipline as `/.claude/skills/security-audit-workflow/SKILL.md` §6. A DAST finding still gets triaged through `/.claude/skills/security-review-overview/SKILL.md` §2/§2a like any other — a scanner's raw output is a lead to investigate, not an automatic finding.

## Wiring Principle

Every row above enforces a rule that already exists in prose somewhere in this repo — the tool doesn't introduce a new standard, it removes the option to silently violate an existing one. When adding a new tool here, link it to the skill file whose rule it enforces rather than letting this table become a second, drifting source of truth for what the rule actually is.
