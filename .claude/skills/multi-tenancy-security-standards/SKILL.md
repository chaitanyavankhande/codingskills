---
name: multi-tenancy-security-standards
description: Use when writing or reviewing code in a multi-tenant application — tenant isolation in queries, caches, object storage, background jobs, search indexes, and event consumers. Trigger whenever the user works on a feature in a system where data is partitioned by tenant/organization/workspace and cross-tenant access would be a security incident.
---

# Multi-Tenancy Security Standards

For single-user object-level authorization (can user A see user B's resource), see `/.claude/skills/backend-security-review/SKILL.md` §6 (IDOR) — this file covers the tenant-boundary version of the same problem, which recurs in more places than a single repository query.

## 1. The Core Pattern

Every place tenant-scoped data is read, written, cached, or queued needs the tenant ID **enforced**, not just present as an available field:

```java
// ❌ Fetches by ID alone — any authenticated user from any tenant who knows/guesses
// a document ID can read it
Document doc = documentRepository.findById(documentId);

// ✅ Tenant ID is part of the query, derived from the authenticated context —
// never from a client-supplied parameter
Document doc = documentRepository.findByIdAndTenantId(documentId, currentTenantId());
```

**Derive the tenant ID from the authenticated principal/session context, never from a client-supplied header, query param, or request body field** — a client-controlled `tenantId` is exactly as trustworthy as a client-controlled `role` (`/.claude/skills/backend-security-review/SKILL.md` §7, Mass Assignment).

## 2. Repository-Level Enforcement

Prefer enforcing tenant scoping structurally rather than remembering it per query:

- A Hibernate `@Filter`/`@FilterDef` applied automatically to tenant-scoped entities, or a base repository interface that injects the tenant clause, removes the "did this one query forget it" risk that a manual `WHERE tenant_id = ?` on every call site carries.
- If enforcing manually, code review must specifically check **every** new query against a tenant-scoped table — this is exactly the kind of check that's easy to get right 95% of the time and catastrophic the other 5%.

## 3. Cache Keys

```text
❌ cache key = "profile:" + userId          — fine only if userId is already globally unique
                                                AND cannot collide across tenants
✅ cache key = tenantId + ":profile:" + userId
```

Any cache key must include the tenant ID unless the keyed value is provably tenant-independent — see `/.claude/skills/resilience-standards/SKILL.md` §5 for the general caching discipline this extends.

## 4. Object Storage Paths

```text
❌ s3://bucket/documents/{documentId}.pdf
✅ s3://bucket/tenants/{tenantId}/documents/{documentId}.pdf
```

A predictable, tenant-agnostic storage path relies entirely on the access-control layer never having a bug. A tenant-prefixed path means even a broken/missing authorization check on the retrieval endpoint doesn't automatically leak cross-tenant — defense in depth, not a replacement for the actual authorization check.

## 5. Background Jobs and Async Processing

A job/task queued for tenant A must carry the tenant ID as explicit job data, not rely on "whatever tenant context was active when it was queued" being implicitly available when it runs later, possibly on a different thread/worker with no request context at all (`/.claude/skills/resilience-standards/SKILL.md` §2). Verify the tenant ID on the job payload is trusted (set server-side when queued) rather than reconstructed from potentially-stale or client-influenced data at execution time.

## 6. Search Indexes and Event Consumers

- Search index documents (Elasticsearch/OpenSearch/etc.) need the same tenant-scoping discipline as database queries — a search query without a tenant filter clause returns cross-tenant results, and an index that doesn't store tenant ID per document can't even be filtered after the fact.
- Message/event consumers (`/.claude/skills/messaging-standards/SKILL.md`) processing tenant-scoped events must carry and check tenant ID through the whole pipeline — a consumer that fans out work across tenants in a shared worker pool needs to keep each unit of work's tenant context explicit, not ambient.

## 7. What to Check in Review

For any new query, cache read/write, storage path construction, job enqueue, search query, or event handler touching tenant-scoped data, ask: **where does the tenant ID in this operation come from, and can a client influence it?** If the answer is "yes" or "not sure," that's the finding.
