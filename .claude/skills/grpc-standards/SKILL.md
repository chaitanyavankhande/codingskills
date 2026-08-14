---
name: grpc-standards
description: Use when writing or reviewing gRPC service definitions or implementations — protobuf schema compatibility, deadlines, streaming lifecycle, error mapping. Trigger whenever the user adds/changes a .proto file, a gRPC service method, or asks about service-to-service RPC design.
---

# gRPC Standards

Use gRPC for strongly-typed, low-latency service-to-service communication — internal service mesh calls, not typically a public browser-facing API (browsers can't call gRPC directly without a gateway translation layer like grpc-web).

## 1. Protobuf Compatibility

**Never casually break a protobuf contract.** Protobuf's wire format tolerates specific safe changes and breaks on others:

```protobuf
// ✅ Safe — new optional field, old clients ignore it, new clients see default if absent
message Order {
  int64 id = 1;
  string status = 2;
  string priority = 3; // newly added
}

// ❌ Breaking — reusing a field number after removal, or changing a field's type,
// silently corrupts data for any client still on the old or new definition
message Order {
  int64 id = 1;
  int32 status = 2; // was `string status = 2` — same number, different type
}
```

- Never reuse a field number that was ever used, even after removing the field — mark it `reserved` instead.
- Adding a new field with a new number is safe. Removing a field requires marking its number/name `reserved` so it can never be reassigned.
- Changing a field's type or its number is a breaking change — treat protobuf field numbers as permanent once shipped, same durability as a database column once migrated (`/.claude/skills/database-migration-standards/SKILL.md` §2).

## 2. Deadlines and Timeouts

Every gRPC call must set an explicit deadline — an unbounded call is the same resource-exhaustion risk as any unbounded network call (`/.claude/skills/resilience-standards/SKILL.md` §4).

```java
// ✅ Explicit deadline on the call
orderServiceStub.withDeadlineAfter(3, TimeUnit.SECONDS).getOrder(request);
```

Propagate deadlines across service hops where it makes sense (a downstream call shouldn't get a longer deadline than the time remaining on the inbound request) so a slow chain fails fast rather than each hop independently waiting its own full timeout.

## 3. Authentication and Authorization

Authenticate service-to-service calls the same as any trust boundary crossing (`/.claude/skills/architecture-security-review/SKILL.md` §1, Boundary 2) — mTLS or signed service tokens, not "reachable only inside the cluster network" as the sole control. Enforce authorization per-method (interceptor-based) consistently, not ad hoc per handler.

**Server Reflection** (`grpc.reflection.v1.ServerReflection`) is gRPC's equivalent of GraphQL introspection (`/.claude/skills/graphql-api-standards/SKILL.md` §7) — if enabled, it lets any client that can reach the port enumerate every service, method, and message definition without a `.proto` file, turning "obscure but not documented publicly" into a fully self-describing attack surface. Enable it for local development and internal debugging only; disable it in any environment reachable outside the development team, the same discipline as Actuator endpoint exposure (`/.claude/skills/backend-security-review/SKILL.md` §4).

## 4. Retry Semantics

Apply the same retryable/non-retryable classification as any external call (`/.claude/skills/resilience-standards/SKILL.md` §4) — gRPC status codes make this explicit:

| Retry | Don't retry |
|---|---|
| `UNAVAILABLE`, `DEADLINE_EXCEEDED` (if idempotent) | `INVALID_ARGUMENT`, `PERMISSION_DENIED`, `NOT_FOUND` |
| `RESOURCE_EXHAUSTED` (with backoff) | `FAILED_PRECONDITION` |

Use gRPC's built-in retry policy configuration (service config) rather than hand-rolled retry loops where possible, and ensure retried calls are idempotent on the server side.

## 5. Streaming Lifecycle

For streaming RPCs (server-streaming, client-streaming, bidirectional):

- Define what happens on client disconnect mid-stream (cancel server-side work promptly — don't let it run to completion for a client that's gone).
- Bound stream duration and message rate, same resource-bounding discipline as `/.claude/skills/performance-standards/SKILL.md` §3.
- Handle backpressure explicitly — a fast producer and a slow consumer on a streaming RPC needs flow control, not an unbounded buffer.

## 6. Error Mapping

Map internal exceptions to appropriate gRPC status codes deliberately (don't let every failure surface as `UNKNOWN` or `INTERNAL`) — use `Status` with a clear code and a safe, non-leaking message (no stack traces, no internal class names, same rule as `/.claude/skills/backend-coding-standards/SKILL.md` §4). Use `google.rpc.ErrorInfo` or a similar structured detail message for machine-readable error metadata rather than encoding error codes into the message string.

## 7. Observability

Propagate trace context across gRPC calls the same as HTTP (`/.claude/skills/observability-standards/SKILL.md` §3) — OpenTelemetry's gRPC instrumentation handles this automatically when wired in; don't rely on manual propagation per call site.
