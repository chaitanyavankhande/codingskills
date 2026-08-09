# Security Review Checklist — Findings Log

Reference: `/skills/security-review-overview.md`. Log every finding here — don't leave findings only in inline review comments where they're hard to track to resolution.

## Findings

| # | Severity | CWE | File / Line | Description | Suggested Fix | Status |
|---|---|---|---|---|---|---|
| 1 | | | | | | Open |

Severity: **Critical / High / Medium / Low** — see `/skills/security-review-overview.md` §2 for definitions and triage guidance.

## Checklist Before Sign-off

- [ ] OWASP Top 10 baseline checked (`/skills/security-review-overview.md` §1)
- [ ] Backend-specific review completed, if backend code changed (`/skills/backend-security-review.md`)
- [ ] Frontend-specific review completed, if frontend code changed (`/skills/frontend-security-review.md`)
- [ ] Architecture-level review completed, if the change introduces a new trust boundary, integration, or touches auth/secrets (`/skills/architecture-security-review.md`)
- [ ] No secrets, credentials, or tokens present anywhere in the diff
- [ ] All Critical/High findings resolved, or explicitly accepted as a known risk with sign-off below

## Sign-off

| Reviewed by | Date | Critical/High findings outstanding? |
|---|---|---|
| | | |
