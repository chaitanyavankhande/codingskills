---
name: performance-standards
description: Use when investigating slow endpoints, reviewing code for performance issues, or deciding whether an optimization is warranted — N+1 queries, missing indexes, unbounded queries/collections, resource pool sizing, hot-path allocation. Trigger whenever the user asks "why is this slow", requests a performance review, or is about to add caching/concurrency purely for speed.
---

# Performance Standards

## 1. Optimization Priority Order

Don't optimize out of order — most "performance problems" are actually one of the first three, not a genuine need for caching or concurrency tuning:

```
Correctness
    ↓
Correct algorithm (right Big-O for the actual data size)
    ↓
Correct database access (indexes, no N+1, bounded result sets)
    ↓
Correct network behavior (batching, avoiding redundant calls)
    ↓
Caching (/.claude/skills/resilience-standards/SKILL.md §5)
    ↓
Concurrency optimization
```

**Measure before optimizing.** A profiler/APM trace showing where time actually goes beats intuition — the code that "feels slow" is frequently not where the time is spent.

## 2. Common Culprits to Check For

- **N+1 queries** — a loop that issues one query per iteration instead of one query for the whole batch. The single most common backend performance bug.
```java
// ❌ N+1 — one query per order to fetch its customer
orders.forEach(order -> order.getCustomer().getName());

// ✅ One query, fetch join or entity graph
@Query("SELECT o FROM Order o JOIN FETCH o.customer WHERE o.status = :status")
List<Order> findByStatusWithCustomer(@Param("status") Status status);
```
- **Missing indexes** — see `/.claude/skills/database-migration-standards/SKILL.md` §5 for what to index and how to add indexes without locking writes on large tables.
- **Unbounded queries** — `findAll()` on a table that can grow without limit. Always paginate (`/.claude/skills/api-design-standards/SKILL.md` §5) or add a `WHERE`/`LIMIT` bound.
- **Unbounded queues/thread pools** — see `/.claude/skills/resilience-standards/SKILL.md` §2, §4.
- **Repeated remote calls** that could be batched into one — e.g. calling an external API once per item in a loop instead of a bulk endpoint.
- **Unnecessary serialization** — mapping an entire entity graph to JSON when only three fields are used downstream.
- **Connection-pool exhaustion** — more concurrent DB/HTTP calls in flight than the pool allows, causing callers to queue or time out; size pools to actual concurrent demand, not a guess.
- **Excessive logging** in a hot path — string formatting and I/O on every iteration of a tight loop.
- **Excessive object allocation in hot paths** — allocating short-lived objects (boxed primitives, intermediate collections) inside a loop that runs millions of times; usually only worth addressing once profiling actually points here.

## 3. Resource Bounding

Every pool of a scarce resource needs an explicit, sized bound — DB connections, HTTP client connections, thread pools, in-memory queues, WebSocket connections (`/.claude/skills/websocket-standards/SKILL.md`), file descriptors. An unbounded resource pool isn't "flexible," it's a failure mode waiting for enough load to trigger it (OOM, connection storm against a downstream dependency).

Set bounds based on actual expected concurrency and downstream capacity — a connection pool larger than what the database can handle just moves the bottleneck without fixing it.

## 4. Adversarial Resource Exhaustion

Some "performance" issues are actually attacker-triggerable denial of service, not organic load — treat unbounded resource consumption from untrusted input as a security finding, not just a tuning opportunity:

- Unbounded request bodies/file uploads, huge page sizes, and deep JSON nesting — bound them explicitly (`/.claude/skills/api-design-standards/SKILL.md` §5, `/.claude/skills/deployment-infrastructure-security-standards/SKILL.md`).
- Regex catastrophic backtracking on attacker-controlled input — see `/.claude/skills/backend-security-review/SKILL.md` §21.
- Archive/zip bombs and XML entity expansion on user-supplied files — see `/.claude/skills/backend-security-review/SKILL.md` §14 (File Upload) and §11 (XXE).
- GraphQL query complexity — see `/.claude/skills/graphql-api-standards/SKILL.md` §3.

## 5. Do Not Prematurely Optimize

Complex caching, micro-optimized algorithms, or manual memory-layout tricks introduced before profiling shows they're needed add real present-day complexity for a performance problem that may not exist. If two implementations are equally correct and readable, prefer the simpler one even if the more complex one is theoretically faster — revisit only when measurement says the simple one is actually the bottleneck.
