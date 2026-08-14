---
name: api-design-standards
description: Use when designing or reviewing REST API endpoints — resource naming, HTTP methods/status codes, versioning, pagination, error response shape, idempotency. Trigger whenever the user adds a new endpoint, designs a new API, or asks whether an API "looks RESTful" or consistent.
---

# API Design Standards (REST)

This file covers REST specifically. For other API styles, see `/.claude/skills/graphql-api-standards/SKILL.md`, `/.claude/skills/grpc-standards/SKILL.md`, or `/.claude/skills/soap-integration-standards/SKILL.md`. For real-time/async delivery, see `/.claude/skills/websocket-standards/SKILL.md`, `/.claude/skills/server-sent-events-standards/SKILL.md`, `/.claude/skills/webhook-standards/SKILL.md`, or `/.claude/skills/messaging-standards/SKILL.md`.

## 1. Resource Naming

Nouns, not verbs. Plural resource names. Hierarchy reflects containment.

```
✅ GET    /api/v1/orders
✅ GET    /api/v1/orders/{orderId}
✅ GET    /api/v1/orders/{orderId}/items
✅ POST   /api/v1/orders

❌ GET    /api/v1/getOrders
❌ POST   /api/v1/createOrder
❌ GET    /api/v1/order/{orderId}       // singular, inconsistent with collection
```

Actions that don't map cleanly to CRUD on a resource (e.g. "cancel an order") become a sub-resource or explicit action, not a verb bolted onto the resource:

```
✅ POST /api/v1/orders/{orderId}/cancellations
✅ POST /api/v1/orders/{orderId}:cancel   (acceptable alternative — pick one convention per API)
❌ POST /api/v1/cancelOrder/{orderId}
```

## 2. HTTP Methods

| Method | Use | Idempotent? |
|---|---|---|
| `GET` | Retrieve a resource/collection | Yes |
| `POST` | Create a resource, or a non-idempotent action | No |
| `PUT` | Full replace of a resource | Yes |
| `PATCH` | Partial update of a resource | No (unless implemented to be) |
| `DELETE` | Remove a resource | Yes |

Idempotent means calling it N times has the same effect as calling it once — this matters for client retry safety. Don't mark an endpoint `PUT` if it isn't actually idempotent in implementation.

## 3. HTTP Status Codes

| Code | Meaning | When |
|---|---|---|
| `200 OK` | Success with body | GET, successful PUT/PATCH returning the resource |
| `201 Created` | Resource created | Successful POST — include `Location` header |
| `204 No Content` | Success, no body | Successful DELETE, or PUT/PATCH with no return body |
| `400 Bad Request` | Malformed/invalid request | Failed validation |
| `401 Unauthorized` | Missing/invalid authentication | No valid token/session |
| `403 Forbidden` | Authenticated but not authorized | Valid user, insufficient permission |
| `404 Not Found` | Resource doesn't exist | Invalid ID, or hiding existence from unauthorized callers |
| `409 Conflict` | State conflict | Duplicate creation, optimistic-lock version mismatch |
| `422 Unprocessable Entity` | Semantically invalid | Well-formed but business-rule violation (optional — 400 is acceptable too, pick one convention) |
| `500 Internal Server Error` | Unhandled server fault | Never expose the underlying exception details in the body |

Don't return `200 OK` with an error payload inside the body — use the status code to carry the outcome; the client shouldn't need to parse the body to know if the call succeeded.

## 4. Consistent Error Response Shape

Every error response across the entire API uses the same shape, set once in `GlobalExceptionHandler` (`/.claude/skills/backend-coding-standards/SKILL.md` §4):

```json
{
  "code": "ORDER_NOT_FOUND",
  "message": "Order with id 123 does not exist",
  "timestamp": "2026-08-08T10:15:00Z",
  "traceId": "abc-123-def"
}
```

`code` is a stable machine-readable identifier clients can branch on — never make clients parse `message` text to determine error type (message text can change; `code` shouldn't).

## 5. Pagination

Envelope every collection response consistently:

```json
{
  "data": [ ... ],
  "page": { "number": 0, "size": 20, "totalElements": 143, "totalPages": 8 }
}
```

- Offset-based (`?page=0&size=20`) is simplest and fine for most admin/internal UIs.
- Cursor-based (`?cursor=xyz&limit=20`) for large or frequently-changing datasets where offset pagination would skip/duplicate rows as data shifts underneath it — use when this is a real concern, not by default.
- Always cap `size`/`limit` server-side (e.g. max 100) — never let a client request an unbounded page size.

## 6. Filtering & Sorting

```
GET /api/v1/orders?status=PLACED&sort=createdAt,desc
```

Consistent query param naming across endpoints (`sort`, `filter`, not `orderBy` on one endpoint and `sort` on another). Validate sort fields against an allow-list server-side — never pass a client-supplied field name directly into a dynamic `ORDER BY` (SQL injection risk — see `/.claude/skills/backend-security-review/SKILL.md` §1).

## 7. Versioning

URI versioning (`/api/v1/...`) is the simplest to reason about and debug — prefer it over header-based versioning unless there's a specific reason (e.g. an existing convention already in place).

- Additive, backward-compatible changes (new optional field, new endpoint) don't require a version bump.
- Breaking changes (removing/renaming a field, changing a field's type or meaning) require a new version — never silently break existing clients on `v1`.
- Deprecate old versions with a clear sunset date communicated in advance, not an abrupt removal.

## 8. Idempotency for Non-Idempotent Operations

For `POST` operations where duplicate execution is dangerous (payments, order placement), support an idempotency key so a client retry after a timeout doesn't double-execute:

```
POST /api/v1/payments
Idempotency-Key: 7f3d2a1e-...
```

Server stores the key against the result for a window (e.g. 24h) and returns the original response for a repeated key instead of re-executing.

## 9. API Documentation

Use OpenAPI/Swagger annotations (`springdoc-openapi`) on every public endpoint — request/response schemas, status codes, and auth requirements should be derivable from the code, not maintained separately in a wiki that drifts out of date.

## 10. Backward Compatibility Discipline

- New fields: optional, with sensible defaults — existing clients ignoring the new field must keep working.
- Never repurpose an existing field's meaning or type in place — add a new field and deprecate the old one instead.
- Removing a field or endpoint: deprecate first (documented, communicated), remove only in a new major version after a defined grace period.

## 11. API Inventory & Deprecation Hygiene

A pentest's attack-surface mapping (`/.claude/skills/security-audit-workflow/SKILL.md` §2) routinely finds endpoints nobody remembered were still live — an old `/api/v1/` handler left running after `v2` shipped, a debug/test endpoint that was never removed before going to prod, an internal admin route with no documented owner. This is its own OWASP API Security category (API9:2023, Improper Inventory Management, referenced from `/.claude/skills/security-review-overview/SKILL.md` §1a) because "forgotten but reachable" code doesn't get the same security attention as anything actively worked on — it's exactly where a weaker/older auth check survives.

- **One inventory, kept current.** The OpenAPI spec generated per §9 is the inventory — every reachable endpoint, across every still-supported version, should be derivable from it. An endpoint that exists in code but isn't in that spec is itself a finding.
- **Deprecating a version means actually removing it**, not just stopping active development on it — §7/§10's "deprecate, communicate, remove after a grace period" applies to whole API versions, not only individual fields. A `v1` still reachable two years after `v2` shipped, with no active maintenance and an older auth model, is a live liability, not a harmless leftover.
- **Debug, test, and "temporary" endpoints never ship to a reachable environment.** If a diagnostic endpoint was added to unblock local development, it's removed before merge, or explicitly gated behind an environment check (`/.claude/skills/backend-security-review/SKILL.md` §4 on Actuator exposure is the same principle applied to a different mechanism).
- **Every endpoint has a clear owner and purpose.** An endpoint nobody can explain the purpose of during a review is a candidate for removal, not for being left alone because removing it feels riskier than leaving it.

## 12. Resource Consumption Limits

Pagination caps (§5) cover unbounded response *size*; this covers unbounded request *cost* — OWASP API4:2023 Unrestricted Resource Consumption (`/.claude/skills/security-review-overview/SKILL.md` §1a). An endpoint with no limits lets a single client (malicious or just buggy) degrade the service for everyone else, without needing to find a "real" vulnerability at all.

- **Cap request body size** at the framework/gateway level (`server.tomcat.max-http-form-post-size`/equivalent, or the reverse proxy in front of it) — not just at the individual field-validation level, so an oversized payload is rejected before it's fully parsed.
- **Cap array/batch size on any endpoint that accepts a list** (bulk create, bulk update, "import these 10,000 rows") — an unbounded batch is a way to force a single request to do an unbounded amount of work server-side, bypassing per-request rate limiting entirely.
- **Bound expensive operations explicitly**: a search/filter endpoint with unbounded query complexity, a report-generation endpoint with no result-size cap, or a file-processing endpoint with no input-size cap are all the REST-shaped equivalent of the GraphQL query-depth/complexity limits already required in `/.claude/skills/graphql-api-standards/SKILL.md`.
- **Actual rate limiting**, not just size caps, on top of the baseline in `/.claude/skills/architecture-security-review/SKILL.md` §6 — implement with a real limiter (Resilience4j `RateLimiter`, Bucket4j, or the API gateway's built-in limiter) rather than an ad hoc counter, and apply it per-client-identity (API key/user/tenant) in addition to per-IP, since per-IP alone is bypassed by any distributed client and by IP-spoofable headers (see the tightened guidance in `/.claude/skills/architecture-security-review/SKILL.md` §6).
