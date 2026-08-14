---
name: resilience-standards
description: Use when writing or reviewing code that touches shared/concurrent state, background work, or external dependencies — Spring singleton bean state, async processing, scheduled jobs, timeouts/retries/circuit breakers for network calls, or caching. Trigger whenever the user adds a scheduled job, an @Async method, a call to another service, a retry loop, or a cache.
---

# Resilience Standards (Concurrency, Async, External Calls, Caching)

Covers how backend code behaves under concurrency and failure — not the happy path. For database transaction boundaries and `@Transactional` semantics, see `/.claude/skills/backend-coding-standards/SKILL.md` §14. For structured logging/metrics/tracing of these same code paths, see `/.claude/skills/observability-standards/SKILL.md`.

## 1. Concurrency and Singleton State

Spring `@Service`/`@Component`/`@Repository` beans are singletons by default — **one shared instance handles every concurrent request.** Never store request-specific mutable state in a field.

```java
// ❌ Race condition — concurrent requests overwrite each other's payment method
@Service
class PaymentService {
    private PaymentMethod currentMethod;

    void pay(PaymentMethod method, PaymentRequest request) {
        this.currentMethod = method; // shared mutable field, not thread-safe
        ...
    }
}

// ✅ Request-specific data stays local to the method call
@Service
class PaymentService {
    PaymentResult pay(PaymentMethod method, PaymentRequest request) {
        ...
    }
}
```

Prefer immutable fields and local variables. For genuinely shared state that must be mutable (a counter, a cache), use the appropriate concurrency primitive deliberately — `AtomicInteger`, `ConcurrentHashMap`, explicit locks — not a plain field, and not a primitive added without first identifying the actual race being prevented.

## 2. Async Processing

For `@Async` methods and any explicitly spawned background work:

- Use a bounded, named `ThreadPoolTaskExecutor` — never the default `SimpleAsyncTaskExecutor` (unbounded thread creation) in production.
- Bound the queue too — an unbounded queue in front of a bounded pool just moves the resource exhaustion from threads to memory.
- Handle exceptions explicitly (`AsyncUncaughtExceptionHandler` or a try/catch inside the async method) — an uncaught exception in an `@Async void` method disappears silently by default.
- **Spring's `@Transactional` does not propagate to a new thread.** Work submitted to an executor runs outside the calling thread's transaction — don't assume it commits/rolls back with the caller (`/.claude/skills/backend-coding-standards/SKILL.md` §14).
- Propagate request-scoped context (trace ID, security principal) deliberately if the async work needs it — it isn't inherited automatically.
- Define shutdown behavior: on application shutdown, in-flight async work should either complete within a bounded grace period or be explicitly abandoned, not hang the shutdown indefinitely (see `/.claude/skills/observability-standards/SKILL.md` §5).

## 3. Scheduled Jobs

`@Scheduled` methods should be:

- **Idempotent** — a job that runs twice (manual re-trigger, missed-then-caught-up schedule) must not double-process.
- **Bounded** — cap execution time; a runaway job shouldn't block the next scheduled invocation indefinitely.
- **Safe against overlap** — if a job might still be running when the next trigger fires, either make concurrent runs safe or explicitly prevent overlap (`@Scheduled` + a lock flag, or `ShedLock` for multi-instance deployments).

In any multi-instance deployment, a naive `@Scheduled` job runs on **every instance simultaneously** unless coordinated — use a distributed lock (e.g. ShedLock, a DB-backed lock row) so the job runs once per trigger, not once per instance.

## 4. External Calls — Timeouts, Retries, Circuit Breaking

Every outbound network call (HTTP client, gRPC stub, DB driver) needs a **deliberate** timeout — an unset timeout is an unbounded wait that can exhaust a thread pool one hung call at a time.

```java
// ❌ No timeout configured — a hung downstream call ties up this thread forever
RestClient client = RestClient.create();

// ✅ Explicit connect/read timeouts
RestClient client = RestClient.builder()
    .requestFactory(ClientHttpRequestFactorySettings.defaults()
        .withConnectTimeout(Duration.ofSeconds(2))
        .withReadTimeout(Duration.ofSeconds(5))
        .buildRequestFactory())
    .build();
```

**Retry only what's actually retryable:**

| Retry | Don't retry |
|---|---|
| Network timeouts | Validation failures (400) |
| 502/503/504 | Authentication/authorization failures (401/403) |
| Connection reset | Permanent business rule rejections (409 on a genuine conflict) |

Blindly retrying every error risks a **retry storm** — amplifying load on an already-struggling downstream service. Use exponential backoff with jitter (not fixed-interval retry) so concurrent callers don't all retry in lockstep, and cap the maximum number of attempts.

Use a circuit breaker (Resilience4j is the standard choice in the Spring ecosystem) when a downstream dependency fails often enough that continuing to call it wastes resources and delays failure — trip the circuit, fail fast, and define a fallback (cached/default response, or a clear error) while it's open.

Retry-sensitive operations (payments, order placement) must be **idempotent** on the receiving end — see `/.claude/skills/api-design-standards/SKILL.md` §8. A client-side retry policy is unsafe without it.

## 5. Caching

Cache only when there's a measured or clearly anticipated reason — caching is a correctness concern, not just a performance one, and an incorrect cache is worse than no cache.

For every cache, define explicitly:

- **Key** — what uniquely identifies the cached value (get the tenant/user scoping right, see below).
- **TTL** — how long a stale value is acceptable.
- **Invalidation** — what event(s) must evict or refresh the entry.
- **Failure behavior** — if the cache backend is unavailable, does the request fail or fall through to the source of truth?
- **Maximum size** — an unbounded in-memory cache is a memory leak with extra steps.

Be especially careful caching:

- **Authorization data** — a cached "is this user an admin" check that outlives a permission revocation is a security bug, not a performance win.
- **Tenant- or user-specific data** — a cache key missing the tenant/user ID leaks one user's data to another; see `/.claude/skills/multi-tenancy-security-standards/SKILL.md` §3 for the full pattern and how this compounds across storage/queries/search, not just caches.
- **Rapidly changing data** — verify the TTL is actually shorter than the data's real-world change frequency.

A cache is also a potential **poisoning** vector — if an attacker can influence what gets cached under a key other users will hit (e.g. a cache key derived from an unvalidated header), they can serve other users manipulated content. Derive cache keys only from trusted, server-controlled values.
