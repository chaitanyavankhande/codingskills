# CLAUDE.md

Project context for Claude Code working in this repository.

Stack: **Backend** — Spring Boot, Java, Kotlin. **Frontend** — React, TypeScript.

This repository is a set of Claude Code skills (`.claude/skills/*/SKILL.md`) that teach Claude how to write, test, and review code for this stack the way a disciplined senior engineering team would. Claude discovers and triggers them natively based on each skill's `description` — this file holds the project-wide context and rules that apply regardless of which skill is active.

## Where to start

- **New feature or bug fix, driven by a requirement?** The `feature-development-workflow` skill governs the entire process end to end — understand, investigate, plan, a hard approval gate before any code is written, implement, self-review. Trigger it first, before writing code.
- **Standalone security audit, not a single PR's diff?** The `security-audit-workflow` skill governs that process end to end instead.
- **A bug or unexpected test failure?** The `systematic-debugging` skill governs root-causing before fixing.
- **About to modify existing code that other code calls?** The `change-impact-analysis` skill maps the dependents before you edit. It runs in a forked read-only subagent and returns a short report, so it's cheap enough to run by default on anything that isn't a brand-new file.

Everything else — coding standards, testing, API design, protocol-specific rules, the full security-review suite — is a skill Claude triggers automatically when the task at hand matches its description. There's no manual index to consult; if a skill doesn't fire when it should, ask for it by name.

## Protocol and Integration Scope

The core stack is REST + Spring Boot/React. The protocol-specific skills (`graphql-api-standards`, `grpc-standards`, `soap-integration-standards`, `websocket-standards`, `server-sent-events-standards`, `messaging-standards`, `webhook-standards`) exist for when the codebase actually uses that protocol — triggering `grpc-standards` for a project with no gRPC code is wasted context. Apply the relevant skill only when the task actually touches that protocol; don't apply gRPC/GraphQL conventions to a plain REST endpoint or vice versa.

## Trusted Sources / Authority Order

When a question concerns standard or framework behavior and no skill covers it, prefer sources in this order:

1. Official specification / standards body (e.g. IETF RFC 9110 for HTTP, the GraphQL Specification)
2. Official framework documentation (Spring Framework/Boot Reference Docs, React docs)
3. Official language documentation (Java Language Specification, Kotlin docs, TypeScript docs)
4. Official security guidance (OWASP ASVS, OWASP API Security Project)
5. Established engineering standards and this repo's own skills
6. High-quality industry references
7. Blog posts/tutorials — supplementary only, never authoritative on their own

When a skill's own content conflicts with a generic recommendation from a lower-priority source, the skill wins unless following it would compromise correctness or security.

## Non-Negotiable Rules

1. Never assume — if a requirement, expected behavior, or edge case is unclear, ask the user before proceeding.
2. Never skip the plan-approval gate defined in the `feature-development-workflow` skill.
3. Always self-review changes against the relevant security-review skill(s) before declaring work done.
4. When a skill's own content and this file disagree, the skill wins — this file sets baseline project context, it does not override a skill's specific guidance.
5. Never declare work done, or a bug fixed, based on what a command *should* output — run it in this session and read the real result (the `feature-development-workflow` skill §6; the `systematic-debugging` skill for anything that isn't an obvious one-line fix).
6. Never modify existing code that other code depends on without first knowing what depends on it — the `change-impact-analysis` skill. "The build is green" is not that knowledge: reflection, serialized data, and in-flight messages have no compiler.
