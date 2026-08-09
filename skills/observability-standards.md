---
name: observability-standards
description: Use when adding or reviewing logging, metrics, distributed tracing, health/readiness endpoints, or shutdown handling for a backend service. Trigger whenever the user asks to instrument code, add a metric, wire up tracing, add a health check, or handle graceful shutdown. For log statement basics (levels, no secrets, parameterized logging) see backend-coding-standards.md §7 — this file covers structured fields and the metrics/tracing/health/shutdown layers above that.
---

# Observability Standards

For log level discipline and what never to log, see `/skills/backend-coding-standards.md` §7 first — this file covers structured log fields plus metrics, tracing, health, and shutdown, which sit on top of basic logging.

## 1. Structured Logging Fields

Every log line in a production service should carry enough structured context to correlate it with a specific request/operation, not just a human-readable message:

```text
timestamp   level   service   environment
traceId     spanId  requestId
operation   duration   status   errorType
```

Use a structured logging format (JSON via Logback's `logstash-logback-encoder` or equivalent) rather than free-text lines that need regex-parsing later. `traceId`/`spanId` in particular are what let you jump from "this request was slow" in a metric straight to the exact log lines for that request (§3).

Avoid logging every method entry/exit (noise that drowns the signal) and avoid high-volume logs in hot paths — log at operation boundaries (request received, external call made, business event occurred) not at every line of internal logic.

## 2. Metrics

Metrics should answer an operational question at a glance, not just prove instrumentation exists. Core set for most services:

```text
request_count
request_latency
request_errors
db_pool_usage
queue_depth / consumer_lag   (if messaging is used — see /skills/messaging-standards.md)
cache_hit_ratio              (if caching is used — see /skills/resilience-standards.md §5)
```

**Avoid high-cardinality labels** — `userId`, `requestId`, `orderId` as a metric label/tag explodes the number of distinct time series and can overwhelm or bankrupt the metrics backend. Those identifiers belong in logs and trace spans (where each event is one record), not in metric labels (where every distinct value creates a new time series). Use Micrometer as the standard abstraction in Spring Boot so the underlying backend (Prometheus, Datadog, etc.) can be swapped without touching instrumentation code.

## 3. Distributed Tracing

Propagate `traceId`/span context across every hop a request makes — HTTP calls, messaging, gRPC — so a single request can be followed end-to-end across services. OpenTelemetry is the standard vendor-neutral instrumentation to reach for; Spring Boot's Micrometer Tracing integrates with it directly.

Never put sensitive data (PII, secrets, full request bodies) into trace span attributes — spans are exported to a tracing backend and often have looser access control than application logs.

## 4. Health and Readiness

These answer different questions and should not be conflated:

| Probe | Question | Consequence if failing |
|---|---|---|
| **Liveness** | Should this process be restarted? | Orchestrator kills and restarts the pod/instance |
| **Readiness** | Should this instance receive traffic right now? | Orchestrator stops routing new requests here, without restarting |

Don't make liveness depend on every external dependency (a downstream DB blip shouldn't trigger a restart storm across every instance) — use readiness for "temporarily can't serve traffic because a dependency is down," and reserve liveness for "this process itself is stuck/deadlocked and needs a restart." Spring Boot Actuator's `/actuator/health/liveness` and `/actuator/health/readiness` groups map directly to this distinction — configure them deliberately rather than leaving the default `/actuator/health` as both.

## 5. Graceful Shutdown

On shutdown signal, in order:

1. Stop accepting new incoming requests/connections.
2. Stop schedulers and message consumers (see `/skills/resilience-standards.md` §3–4) so no new work starts.
3. Allow in-flight work to finish, within a bounded grace period — don't wait forever.
4. Close resources (DB connection pools, HTTP clients, file handles) explicitly.
5. Never let acknowledged-but-unprocessed messages/jobs get lost — for messaging consumers, this means not acking until processing genuinely completed (see `/skills/messaging-standards.md` §1).

Spring Boot's `server.shutdown=graceful` plus a configured `spring.lifecycle.timeout-per-shutdown-phase` gives this behavior for the web layer; scheduled jobs and async executors need their own bounded shutdown handling (`ThreadPoolTaskExecutor#setWaitForTasksToCompleteOnShutdown`).
