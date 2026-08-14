---
name: graphql-api-standards
description: Use when designing or reviewing a GraphQL schema or resolver — field-level authorization, query depth/complexity limits, N+1 prevention via data loaders, schema evolution. Trigger whenever the user adds a GraphQL type/field/resolver or asks whether a GraphQL schema is well designed.
---

# GraphQL API Standards

Use GraphQL when clients genuinely benefit from flexible, typed queries over a graph of related data — not as a default replacement for REST. For REST-specific conventions (which most of this stack otherwise uses), see `/.claude/skills/api-design-standards/SKILL.md`.

## 1. Schema Design

Design the schema around the client's actual data needs, not a direct mirror of the database schema — **never expose database tables directly as the public GraphQL schema.** A schema field is a public contract, same durability expectations as a REST response field (see §5).

```graphql
# ❌ Mirrors the `orders` table directly, including internal columns
type Order {
  id: ID!
  internal_status_code: Int!
  created_by_batch_job_id: ID
}

# ✅ Models what a client actually needs, hides internal implementation
type Order {
  id: ID!
  status: OrderStatus!
  items: [OrderItem!]!
}
```

## 2. Field-Level Authorization

**Authorization must not exist only at the top-level query/endpoint.** GraphQL lets a client traverse into nested fields and connections that a single top-level check won't cover — a query can legitimately pass the entry-point check and still reach a field the requester shouldn't see (e.g. `order.customer.paymentMethods`).

```java
// ✅ Authorize at the field resolver, not just the root query
@SchemaMapping(typeName = "Order", field = "internalNotes")
public String internalNotes(Order order, @ContextValue Principal principal) {
    if (!authService.canViewInternalNotes(principal, order)) {
        throw new AccessDeniedException("Not authorized to view internal notes");
    }
    return order.getInternalNotes();
}
```

Apply the same object-level ownership check discipline as `/.claude/skills/backend-security-review/SKILL.md` §6 at every resolver that returns data scoped to a specific user/tenant, not just at the query root.

## 3. Query Depth and Complexity Limits

An unbounded GraphQL query can request deeply nested or extremely broad data in a single request, turning a small request into an expensive server-side computation — this is GraphQL's equivalent of an unbounded REST collection endpoint (`/.claude/skills/api-design-standards/SKILL.md` §5).

- Set a maximum query depth (reject queries nesting beyond N levels).
- Set a maximum query complexity/cost (weight fields, especially ones backed by expensive resolvers or list fields, and reject queries exceeding a budget).
- Apply rate limiting per client/token, same as any public endpoint (`/.claude/skills/architecture-security-review/SKILL.md` §6).

## 4. N+1 Prevention — Data Loaders

A naive resolver that fetches related data per-item inside a list resolution reproduces the classic N+1 problem (`/.claude/skills/performance-standards/SKILL.md` §2) — for every item in a list, one resolver call triggers one query.

```java
// ❌ One query per order to resolve its customer — N+1 for a list of orders
public Customer customer(Order order) {
    return customerRepository.findById(order.getCustomerId());
}

// ✅ Batch and cache within the request via a DataLoader
public CompletableFuture<Customer> customer(Order order, DataFetchingEnvironment env) {
    DataLoader<Long, Customer> loader = env.getDataLoader("customerLoader");
    return loader.load(order.getCustomerId());
}
```

Use a data loader (batches individual `.load()` calls within a request tick into one bulk query) for any field resolver that fetches by ID from a parent that can appear as a list.

## 5. Pagination

Use cursor-based (Relay-style `edges`/`node`/`pageInfo`) pagination for any list field that can grow — offset pagination on a graph field has the same drift problems described in `/.claude/skills/api-design-standards/SKILL.md` §5, compounded by nested list fields.

## 6. Schema Compatibility and Evolution

- Adding a field, adding an enum value (with client-side handling for unknown values), and adding an optional argument are backward-compatible.
- Removing a field, renaming a field, or changing a field's type/nullability are breaking changes — deprecate (`@deprecated` directive) with a clear migration path before removing, same discipline as `/.claude/skills/api-design-standards/SKILL.md` §10.
- Version the schema as a whole only as a last resort; GraphQL's field-level evolution model is usually enough without a REST-style `/v2` split.

## 7. Security-Specific Checks

Beyond §2's field-level authorization, a GraphQL-specific audit should also check:

- **Introspection exposure** — schema introspection reveals every type/field/mutation, including ones not surfaced in any client UI; disable it in production unless the API is intentionally public/self-documenting.
- **Batch and alias abuse** — a single GraphQL request can alias the same expensive field/mutation many times or batch many operations together, multiplying cost/side-effects past what §3's depth/complexity limits alone catch if they don't account for aliasing.
- **IDOR/BOLA through nested fields** — the same object-level check discipline as `/.claude/skills/backend-security-review/SKILL.md` §6 applies to every resolver returning tenant/user-scoped data, not just the root query (reiterating §2).
- Don't rely on hiding a field from documentation/schema as an authorization mechanism — if the field resolves, it's reachable by anyone who guesses or discovers the field name.

## 8. Consistent Error Semantics

Distinguish between GraphQL-protocol-level errors (malformed query, schema validation failure) and business/domain errors (order not found, insufficient permission) — surface domain errors as typed fields in the response payload (a `Result`/`Payload` union or an `errors` field on the payload type) rather than only the generic top-level `errors` array, so clients can handle them without string-matching error messages.
