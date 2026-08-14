---
name: messaging-standards
description: Use when writing or reviewing asynchronous messaging code — Kafka/RabbitMQ/SQS producers and consumers, event publication, dead-letter handling. Trigger whenever the user adds a message consumer/listener, publishes an event to a broker, or designs a workflow that spans multiple services via messages.
---

# Messaging Standards (Kafka / RabbitMQ / Async Events)

For webhook-specific delivery (HTTP callbacks to/from third parties rather than a broker), see `/.claude/skills/webhook-standards/SKILL.md`. For the atomic DB-write + event-publish pattern, see §4 below.

## 1. Consumers Must Assume the Worst

A message consumer cannot assume delivery is clean. Design for all of these simultaneously:

- **Duplicate delivery** — most brokers guarantee at-least-once, not exactly-once, delivery. The same message can arrive twice.
- **Delayed delivery** — a message can arrive minutes or hours after it was published (broker backlog, consumer downtime).
- **Consumer restarts mid-processing** — a message can be redelivered after a partial, uncommitted side effect.
- **Producer retries** — the producer itself may have retried, so "the same logical event" can arrive as multiple physically distinct messages.
- **Broker failures** — don't assume the broker is always available; define what the producer does when publish fails (block, buffer, drop with alerting — pick deliberately).
- **Poison messages** — a malformed or perpetually-failing message that would otherwise block the whole partition/queue if retried forever.

## 2. Idempotency and Deduplication

Every consumer must be safe to run twice on the same message. The standard pattern: track a processed/dedup key (message ID, or a business key derived from the payload) and skip reprocessing on a repeat.

```java
@KafkaListener(topics = "order-placed")
public void onOrderPlaced(OrderPlacedEvent event) {
    if (processedEventRepository.existsById(event.eventId())) {
        return; // already handled — safe no-op, not an error
    }
    // process, then record the event ID as processed in the SAME transaction
    processOrder(event);
    processedEventRepository.save(new ProcessedEvent(event.eventId()));
}
```

Do this atomically with the business side effect (same DB transaction) — recording "processed" in a separate step after the fact reopens the exact race this is meant to close.

## 3. Retry Policy and Dead-Letter Handling

- Classify failures the same way as `/.claude/skills/resilience-standards/SKILL.md` §4: retry transient failures (broker hiccup, downstream timeout), don't retry permanent ones (deserialization failure, business-rule rejection that will never succeed on redelivery).
- Cap retry attempts, then route to a dead-letter topic/queue rather than retrying forever or dropping silently — a poison message retried indefinitely can block an entire partition behind it.
- Alert on dead-letter volume — a DLQ that silently accumulates is a failure mode nobody's watching.
- Never acknowledge (commit the offset / ack the message) before the required durable processing has actually completed — an early ack followed by a crash loses the message permanently.

## 4. Ordering, Concurrency, and the Transactional Outbox

- State any ordering assumption explicitly (e.g. "events for the same order are processed in order because they share a partition key") — don't assume global ordering across a topic/queue unless the broker and partitioning strategy actually guarantee it for your key.
- Bound consumer concurrency (max in-flight messages per consumer) the same way as any other resource pool — see `/.claude/skills/performance-standards/SKILL.md` §3.
- When a database write and an event publication must be atomic (the classic "did the order save but the event didn't publish, or vice versa" problem), use the **Transactional Outbox** pattern instead of publishing directly inside the DB transaction:

```text
One DB transaction:
    update business state
    insert outbox event row

Separate publisher process:
    read unpublished outbox rows
    publish to the broker
    mark row as published
```

This guarantees the event is never lost relative to the DB write, at the cost of at-least-once delivery to the consumer (handled by idempotency, §2).

## 5. Commands vs Events — Keep the Distinction Clear

```text
Commands (request to do something)      Events (a fact that already happened)
PlaceOrder                              OrderPlaced
CapturePayment                          PaymentCaptured
CancelSubscription                      SubscriptionCancelled
```

A command can be rejected; an event cannot (it already happened — a "rejection" is itself a different event, e.g. `OrderRejected`). Naming and modeling should make this distinction obvious at a glance, not require reading the handler to figure out which one you're looking at.

## 6. Broker Access Control

Everything above assumes the broker itself only accepts connections from trusted producers/consumers — that's an infrastructure control this file's application-level guidance depends on, not something idempotency/retry logic can substitute for:

- Kafka: use ACLs (`kafka-acls`) or an equivalent (Confluent RBAC) scoping which principal can produce/consume/create on which topic — a broker reachable with no authentication, or with authentication but no per-topic authorization, lets anyone who reaches it publish forged events or read every topic's contents, same trust-boundary principle as `/.claude/skills/architecture-security-review/SKILL.md` §1, Boundary 2 (internal reachability is not itself a control).
- RabbitMQ: scope user permissions per-vhost and per-exchange/queue pattern rather than a single broad-access broker user shared by every service.
- Encrypt broker connections (TLS) and don't rely on network segmentation alone as the only control — `/.claude/skills/deployment-infrastructure-security-standards/SKILL.md` §7 applies to broker traffic the same as any other service-to-service call.
- Message payload deserialization is exactly as risky as any other untrusted-input deserialization (`/.claude/skills/backend-security-review/SKILL.md` §3) — a compromised or misbehaving producer (or, absent broker ACLs, any producer at all) can publish a payload a consumer will deserialize. Apply the same allow-listed/restricted deserialization discipline to Avro/JSON/Protobuf message bodies as to an HTTP request body.

## 7. Message Schema Evolution

Treat message schemas as a versioned contract, same discipline as `/.claude/skills/api-design-standards/SKILL.md` §7 (API versioning):

- Prefer additive, backward-compatible changes (new optional field) over breaking ones.
- Include a schema version or use a schema registry (e.g. for Avro/Protobuf-based topics) so producers and consumers can evolve independently.
- Never silently repurpose a field's meaning — add a new field and deprecate the old one.
- Include a stable event ID, event name, timestamp, and the relevant aggregate/resource identifier in every event payload as a baseline.
