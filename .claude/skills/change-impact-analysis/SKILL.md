---
name: change-impact-analysis
description: Use before modifying EXISTING code that other code already depends on — changing a method/function signature, return type, nullability, default value, thrown exception, or ordering guarantee; changing the serialized shape of a DTO/entity/event/API response; renaming, moving, or deleting any symbol referenced elsewhere; or editing shared/common/base/util code, a widely-used React component or hook, a config key, or an existing DB column. Maps every dependent call site and consumer and returns a short blast-radius report. Trigger it at feature-development-workflow step 2 (Investigate), and before applying a systematic-debugging root-cause fix. Do NOT trigger for a brand-new file, a new endpoint or component added alongside existing ones, an edit confined to a private/local symbol with no outside references, test-only edits, comments, formatting, or log-message wording.
context: fork
agent: Explore
background: false
---

# Change Impact Analysis

This is a **process skill** that runs in a forked, read-only subagent — searching and reading happen in a throwaway context, and only the report in §6 returns to the session that called you. You cannot and must not edit code. You produce a report; the calling session acts on it.

**Cost discipline is the point of this skill.** An impact analysis that consumes a session's budget has failed even if its findings were correct. Budget: **~15 tool calls**. If you hit it, emit the report with what you have and mark it `TRUNCATED` — a partial report delivered beats a complete one that ate the session. Do not invoke other process skills (`/.claude/skills/feature-development-workflow/SKILL.md`, `/.claude/skills/systematic-debugging/SKILL.md`) from inside this fork; return the report and let the caller route.

## 0. Scope the Target

Write down the exact symbols about to change, as `path/File.ext:Symbol`. Take them from the caller's plan, the conversation, or this skill's invocation arguments.

- **Cap: 5 targets.** More than 5 distinct symbols changing at once is itself the finding — return `DO-NOT-EDIT-IN-PLACE` with "change is too broad to analyze as one unit; split it."
- **If the target isn't determinable, stop.** Return `NEEDS-INPUT` naming what you'd need. Never fall back to scanning the repo for "things that might be affected" — that is the single most expensive mistake available here.

## 1. Triage — What the Toolchain Already Catches for Free

**Do not search yet, and do not run builds or test suites** — this skill usually runs *before* the edit exists, so there is nothing to compile, and the calling session has to run the suite itself afterward regardless. Instead, classify each target by what the toolchain *will* catch once the edit lands, and spend search budget only on the residue.

| Change to the target | Caught mechanically by | Semantic search needed? |
|---|---|---|
| Signature, parameter list, return type, generic bound, or name — ordinary typed Java/Kotlin/TS | `javac`/`kotlinc`, `tsc --noEmit` | **No.** Count call sites to size the change; stop. |
| Deleting or moving a symbol | Same | **No.** Count only. |
| Nullability, in a NullAway / Kotlin-null-safe / `strictNullChecks` module | Compiler | No, if the boundary is typed end to end. **Yes** at any `any` / platform-type / `!!` boundary. |
| Same signature, different behavior or semantics | Nothing | **Yes.** |
| Anything bound by string or reflection | Nothing | **Yes** — see `references/compiler-blind-spots.md` |
| Serialized shape (JSON/proto/Avro/DB column) | Nothing — persisted and in-flight data has no compiler | **Yes**, plus §4 boundary routing. |

A green build proves the *shape* still fits. It proves nothing about *meaning*, and nothing at all about data already written or messages already in flight.

## 2. What a Green Build Still Hides

For every target that landed in a "Yes" row, check it against this list. Each line is "what changed → who breaks."

- **Behavior under the same signature** — returns a different value for the same input. Every caller that branches on that value.
- **Default value or nullability** — callers that never null-checked because it was never null.
- **Thrown exception type, or throw-vs-return-empty** — `catch` blocks that no longer match, and `@ControllerAdvice` handlers that now map it to a different status code.
- **Ordering or sort stability** — pagination cursors, "first result wins" logic, snapshot/golden tests.
- **Serialized shape** — rows already written, messages already queued, caches already populated, clients already deployed. Nothing in this list is fixable by editing a call site.
- **Transaction boundary** — moving a call inside/outside `@Transactional`, or changing propagation, changes what rolls back for every caller (`/.claude/skills/backend-coding-standards/SKILL.md` §14).
- **Cache key or TTL** — a shared key whose value shape changed serves stale, wrong-shaped entries to every other reader until eviction (`/.claude/skills/resilience-standards/SKILL.md` §5).
- **Authorization or tenant scope** — a query gaining or losing a tenant/owner predicate is a security incident, not a bug (`/.claude/skills/multi-tenancy-security-standards/SKILL.md`).
- **Idempotency or retry semantics** — retries that were safe stop being safe (`/.claude/skills/messaging-standards/SKILL.md` §2).
- **Log/metric/span names** — dashboards and alerts key on these strings; renaming one silently blinds an alert (`/.claude/skills/observability-standards/SKILL.md`).

## 3. Search Discipline

Per-symbol-kind recipes, exclusion globs, and how to disambiguate a generic name are in `references/search-recipes.md`. These rules always apply:

1. **Count before you read.** Get hit counts for every target first (`rg -c`, or Grep with `output_mode: "count"`). The count decides the strategy and costs ~1 line per file.
2. **Read context, never files.** `-C 3` on a hit. Widen to a ~30-line targeted read only for a hit you genuinely cannot classify from 3 lines. Never open a whole file "for context" — that is plan work, and it belongs to the caller.
3. **One primary pass per target.** If the name is generic (`execute`, `handle`, `get`, `Item`) and returns >100 hits, re-scope by qualifying it (declaring type, import path, `.methodName(`) rather than reading the hits.
4. **Search the non-code consumers too** — OpenAPI specs, `.proto`, GraphQL SDL, migrations, `application*.yml`, JSON/e2e fixtures. A dependent living in YAML breaks exactly as hard as one living in Java.
5. **Follow the type, not just the name.** For an interface or abstract method, also search implementations/overrides; for a DTO field, also search the field name as a bare string (Jackson, JPA, fixtures).

### Fan-out thresholds

| Direct call sites | Do |
|---|---|
| 0 | Verify the search was right (typo? generic name? reflective binding?). If genuinely 0, the symbol is local → `SAFE-IN-PLACE`, stop. |
| 1–10 | Read all with `-C 3`. Classify each. |
| 11–30 | Group by module; read one representative per *distinct usage shape*, max 10 reads. Report the groups, not every line. |
| >30 | **Stop searching.** Fan-out is the finding. |

**High fan-out is a verdict, not a workload.** More than ~30 dependents means editing in place turns an approved small change into a repo-wide migration. Return `DO-NOT-EDIT-IN-PLACE`: add the new form alongside, keep the old one delegating to it, deprecate, migrate call sites as separately tracked work. This is the expand–contract shape `/.claude/skills/database-migration-standards/SKILL.md` §3 already prescribes for schemas, applied to code.

## 4. Consumers You Cannot Grep

If the target sits on one of these boundaries, "0 call sites in this repo" is **not** a safe answer — the consumers are outside the repo, or already persisted. Say so explicitly and route to the skill that owns the compatibility rules. Do not restate those rules here.

| Boundary crossed | Compatibility rules |
|---|---|
| REST request/response shape, path, status code | `/.claude/skills/api-design-standards/SKILL.md` §7, §10, §11 |
| DB column, table, constraint | `/.claude/skills/database-migration-standards/SKILL.md` §3 |
| Protobuf / gRPC method | `/.claude/skills/grpc-standards/SKILL.md` §1 |
| Kafka/RabbitMQ/SQS message payload | `/.claude/skills/messaging-standards/SKILL.md` §7 |
| GraphQL schema | `/.claude/skills/graphql-api-standards/SKILL.md` §6 |
| WSDL / XSD contract | `/.claude/skills/soap-integration-standards/SKILL.md` §1 |

Whatever this section concludes is what fills the `## Breaking changes` slot in the PR template (`/.claude/skills/git-commit-pr-standards/SKILL.md` §5).

## 5. Obligatory Edits vs. Passenger Changes

`/.claude/skills/feature-development-workflow/SKILL.md`'s Change Scope Discipline forbids widening the diff, and this skill routinely finds call sites the plan never mentioned. These do not conflict — they are about different things:

- Change Scope Discipline forbids **optional** changes — the refactor, the rename, the cleanup that "could be removed without losing required behavior." Those are passengers.
- A call site that won't compile, or will silently misbehave, after the approved change is **not optional**. Removing it from the diff loses required behavior — it ships a broken change. That isn't scope creep; it's the change's true size, which the plan under-described.

The rules that follow:

- **Adapt mechanically, nothing more.** In a dependent file, do only the minimum to keep its *existing* behavior working against the new form. No renaming, restructuring, or improving anything while you're in there — those are still passengers.
- **If a dependent needs a behavior change** rather than a mechanical adaptation, that's a new requirement, not an adaptation — it goes back to the gate.
- **Timing decides the cost.** Run at Investigate (step 2), dependents land in the plan before the gate and there's nothing to reconcile. Surfacing mid-implementation means Rule 4 applies unchanged: stop, state the delta in one line ("the approved change also requires updating A, B, C — approve?"), and wait. Never silently widen.
- **Prefer not breaking them at all.** Adding the new form alongside the old keeps the diff small *and* non-breaking; at high fan-out it's mandatory (§3).

## 6. Report — Return Exactly This

```text
## Impact: <target symbol(s)>

Verdict: SAFE-IN-PLACE | NEEDS-PLAN-UPDATE | DO-NOT-EDIT-IN-PLACE | NEEDS-INPUT

Dependents: <n> found  (searched: <patterns used>)
- path/File.java:120 — <how it uses it, ≤8 words>
- path/Other.tsx:44 — <…>
  (max 8 lines; beyond that, group: "+12 more in billing/*, same usage shape")

Compiler/tsc catches: <all of it | signature only | nothing — reflective/string-bound>

Silent breakage (build stays green):
- <what changed> → <who breaks> → <what to check>
  (0–4 lines; omit the section entirely if none)

Cross-boundary: <none | REST GET /api/v1/orders response — api-design-standards §10>
Ungreppable consumers: <none | external v1 clients; rows persisted before this change; in-flight OrderPlaced messages>

Unplanned edits required: <none | OrderExportJob.java, BillingService.kt, orders.spec.ts>
Verify after change: <./gradlew test (full) · tsc --noEmit · OrderServiceTest, OrderExportJobIT>
```

Omit any line whose value is `none`, except `Verdict`. Never return prose around this block, a narration of your search, or the contents of a file you read — the caller wants the block and nothing else.

## 7. Verdicts

| Verdict | Meaning | Caller does |
|---|---|---|
| `SAFE-IN-PLACE` | No dependents outside the planned files, or every dependent is compiler-caught and already in the plan. | Proceed. |
| `NEEDS-PLAN-UPDATE` | Real dependents exist that the plan doesn't name. | Add them to the plan's **Impact / dependents** field. Before the gate: just add them. After the gate: back to the user (`feature-development-workflow` Rule 4). |
| `DO-NOT-EDIT-IN-PLACE` | Fan-out >~30, or the change breaks a contract with consumers outside this repo. | Don't modify in place. Add-alongside + deprecate + migrate, per §4's owning skill. |
| `NEEDS-INPUT` | Target not determinable. | Name the target and re-run. |
