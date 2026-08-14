---
name: security-review-checklist
description: Fill-in findings log for a security review — severity, CWE reference, file/line, description, suggested fix, and sign-off. Use when recording the output of any security review or audit, so findings are tracked to resolution rather than left in review comments.
---

# Security Review Checklist — Findings Log

Reference: `/.claude/skills/security-review-overview/SKILL.md`. Log every finding here — don't leave findings only in inline review comments where they're hard to track to resolution.

## Findings

| # | Severity | CWE | File / Line | Description | Suggested Fix | Status |
|---|---|---|---|---|---|---|
| 1 | | | | | | Open |

Severity: **Critical / High / Medium / Low** — see `/.claude/skills/security-review-overview/SKILL.md` §2 for definitions and triage guidance.

## Checklist Before Sign-off

- [ ] OWASP Top 10 baseline checked (`/.claude/skills/security-review-overview/SKILL.md` §1)
- [ ] Backend-specific review completed, if backend code changed (`/.claude/skills/backend-security-review/SKILL.md`)
- [ ] Frontend-specific review completed, if frontend code changed (`/.claude/skills/frontend-security-review/SKILL.md`)
- [ ] Architecture-level review completed, if the change introduces a new trust boundary, integration, or touches auth/secrets (`/.claude/skills/architecture-security-review/SKILL.md`)
- [ ] No secrets, credentials, or tokens present anywhere in the diff
- [ ] All Critical/High findings resolved, or explicitly accepted as a known risk with sign-off below

## Sign-off

| Reviewed by | Date | Critical/High findings outstanding? |
|---|---|---|
| | | |
