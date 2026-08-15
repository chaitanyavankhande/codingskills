---
name: systematic-debugging
description: Use whenever a test fails unexpectedly, a bug is reported, or behavior doesn't match what the code appears to say — anything beyond an immediately obvious one-line fix. Governs root-causing before fixing: reproduce deterministically, isolate the true root cause (not the first plausible one), fix at the right layer, verify with a regression test. Trigger this instead of guessing-and-rerunning when the first fix attempt doesn't work, or immediately for anything non-trivial (intermittent failures, wrong output with no obvious cause, "works on my machine").
---

# Systematic Debugging

This is a **process skill**, like `/.claude/skills/feature-development-workflow/SKILL.md` — it doesn't add new coding/testing rules, it governs how to approach an existing bug or failing test before touching code. Trigger it from `/.claude/skills/feature-development-workflow/SKILL.md` step 6 (Self-Review) whenever that step surfaces a failure that isn't an immediate, obvious one-line fix, or any time a bug is reported directly.

## Why This Exists

The default failure mode without a process is: change something plausible, rerun, see if it's still broken, change something else plausible, repeat. This finds shallow bugs fast and wastes enormous time on anything deeper — because "plausible" isn't the same as "actually the cause," and each blind iteration teaches nothing if the hypothesis was never stated.

## The Process

```
1. REPRODUCE  →  2. ISOLATE ROOT CAUSE  →  3. HYPOTHESIZE & FIX  →  4. VERIFY
```

### 1. Reproduce

Get a deterministic, minimal reproduction before changing any code. "It fails sometimes" or "it's broken in prod" is not yet reproduced.

- Find the exact input, sequence, or condition that triggers it — not a vague description of the symptom.
- Reduce to the smallest case that still fails: fewer steps, smaller input, one component instead of the whole flow.
- For intermittent/flaky failures, find the actual non-deterministic factor (timing, ordering, shared state, external dependency) rather than re-running until it happens to pass and calling it fixed — see `/.claude/skills/backend-integration-testing/SKILL.md` §7 and `/.claude/skills/frontend-integration-testing/SKILL.md` §8 on flakiness, which apply here identically.

If it can't be reproduced yet, that's the current task — not "try a fix and see if the reported symptom comes back."

### 2. Isolate the Root Cause

The first plausible explanation is often the *symptom's location*, not its *cause*. Trace backward through the call chain, data flow, or dependency graph until you reach where the actual wrong decision, wrong state, or wrong assumption was introduced.

```
Symptom: "Order total is wrong on the confirmation page"
Shallow stop: "The frontend formats the total incorrectly" (it doesn't — it renders what it received)
Trace back: frontend received wrong total from API → API returned what OrderService computed →
OrderService computed it correctly from the DTO it got → DTO mapping dropped the discount field →
Root cause: OrderMapper#toDto() silently omits `discountAmount`
```

Techniques:
- **Binary search the change history** — if this used to work, `git bisect` (or reasoning about what changed between last-known-good and now) narrows the search space faster than reading the whole diff.
- **Binary search the data/call path** — add a checkpoint halfway through the flow, confirm which half is wrong, repeat inside that half.
- **Read real output, don't assume it** — print/log the actual intermediate values at each hop rather than assuming a function did what its name implies. A function called `calculateDiscount` that has a bug is not calculating a discount correctly, regardless of its name.
- **Don't stop at the first thing that would explain the symptom** — confirm it by tracing forward from the suspected cause to the observed symptom, not just backward reasoning that sounds plausible.

### 3. Hypothesize & Fix

State the hypothesis explicitly before changing code: "the root cause is X, which I expect produces symptom Y because Z." If you can't state it this precisely, you're not ready to fix it yet — go back to step 2.

- **Fix at the root cause, not the symptom's location.** Defense-in-depth means adding a check at the layer where the bad value was consumed *in addition to* fixing where it originated — it does not mean patching only the consuming layer and leaving the root cause in place. A null check that suppresses a crash without fixing why the value was null is a suppressed symptom, not a fix.
- **Change one thing at a time.** Changing three suspected causes simultaneously and rerunning means a pass tells you nothing about which one mattered — you'll be back here next time with the same uncertainty.
- Cross-check the fix against `/.claude/skills/code-review-standards/SKILL.md` and the relevant coding-standards file — a rushed debugging fix is still production code.

### 4. Verify

Re-run the exact reproduction from step 1 against the fix. Then add a regression test that fails on the pre-fix code and passes on the post-fix code — a bug fixed without a test that would catch its reintroduction is a bug that will come back (see `/.claude/skills/testing-overview/SKILL.md`).

**Verification means running the actual command and reading its real output — not stating that it should now work.** "This should fix it" is a hypothesis, not a verification. Before declaring a bug fixed or a task done, the exact test/build command must have actually been executed in this session and its real output checked, matching the tightened rule in `/.claude/skills/feature-development-workflow/SKILL.md` §6.

**A root-cause fix has the widest blast radius of any change you make.** Step 3 sends you upstream of the symptom on purpose, which means the code you changed is code everything downstream depends on — the one reproduction you fixed is one consumer of it. Before declaring the bug fixed, check what else depends on what you changed (`/.claude/skills/change-impact-analysis/SKILL.md`) and re-run the full suite, not just the reproduction plus the new regression test. A green reproduction proves you fixed this bug; it does not prove you didn't cause the next one.

## The Three-Strikes Rule

If three consecutive fix attempts at the same reported symptom have each failed to resolve it, stop iterating on fixes and treat that as a signal, not bad luck:

- The root cause identified in step 2 was probably wrong — go back and re-isolate rather than trying a fourth variant of the same fix.
- If re-isolation keeps landing back on the same spot and still doesn't resolve it, the problem is likely architectural (a wrong abstraction, a race condition inherent to the current design, a layering violation — see `/.claude/skills/backend-coding-standards/SKILL.md` §1a) rather than a local bug. Escalate: stop and raise it with the user/team rather than continuing to iterate silently. This mirrors the hard gate in `/.claude/skills/feature-development-workflow/SKILL.md` §4 — course-correcting after three blind attempts is cheap; a fourth, fifth, and sixth attempt at the same wrong theory is not.

## Tools for Root-Causing

Prefer evidence over inference wherever it's available:

- **Structured logs and traces** (`/.claude/skills/observability-standards/SKILL.md`) — a request/trace ID that follows a single request across service boundaries turns "where did this go wrong" from guesswork into a lookup.
- **Actual command output** — stack traces, failing assertion diffs, and request/response bodies from the real run, not a summary of what you expect them to say.
- **Live application introspection, where available** — if the service exposes runtime state via Spring AI's MCP server support (`@McpTool`-annotated methods, see the Spring AI reference docs), query real running state (real error logs, real DB rows, real cache contents) directly instead of only reasoning from static source code. Never point this at a production instance or real credentials — the same test/dev-only scope from `/.claude/skills/architecture-security-review/SKILL.md` §3a applies.
- **The failing test itself** — a failing test's exact assertion diff is usually more precise than the bug report that led to it; start from there when one exists.
