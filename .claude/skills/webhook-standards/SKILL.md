---
name: webhook-standards
description: Use when writing or reviewing a webhook receiver (incoming HTTP callback from a third party like Stripe/GitHub) or a webhook sender (outgoing callback to a customer-configured URL). Trigger whenever the user adds an endpoint meant to receive third-party callbacks, or builds a feature that delivers events to external URLs.
---

# Webhook Standards

For the async-processing side of handling an accepted webhook, see `/.claude/skills/messaging-standards/SKILL.md`. For general untrusted-input handling, see `/.claude/skills/backend-security-review/SKILL.md`.

## 1. Receiving Webhooks — Assume Hostile Input

A webhook endpoint is a public HTTP endpoint that anyone can call, not just the legitimate third party. Treat every request as **untrusted until verified**, the same as any other unauthenticated public endpoint:

```text
Receive
  ↓
Authenticate / verify signature   ← do this before touching the payload
  ↓
Validate payload shape
  ↓
Deduplicate (by event ID)
  ↓
Persist / enqueue
  ↓
Acknowledge (2xx) quickly
  ↓
Process asynchronously
```

## 2. Signature Verification

Verify the provider's signature on every request before processing — this is the actual authentication mechanism for webhooks, not IP allow-listing alone (source IPs change and are easy to spoof without it).

```java
// ✅ Verify using the shared secret and the provider's documented scheme
// (HMAC-SHA256 over the raw request body is the common pattern — e.g. Stripe, GitHub)
String expectedSignature = hmacSha256(rawRequestBody, webhookSecret);
if (!MessageDigest.isEqual(expectedSignature.getBytes(), providedSignature.getBytes())) {
    throw new InvalidWebhookSignatureException();
}
```

Use a constant-time comparison (`MessageDigest.isEqual`, not `String.equals`) to avoid a timing side-channel on the signature check. Verify against the **raw** request body bytes before any JSON parsing/reserialization — reserializing and re-signing can silently change byte-for-byte content (field order, whitespace) and break verification, or worse, mask tampering.

## 3. Replay Protection

A captured, valid, signed request can be replayed later unless you stop it:

- Check the event **timestamp** against the current time and reject requests outside a tolerance window (e.g. 5 minutes) — this bounds how old a replayed request can be.
- Deduplicate by the provider's **event ID** — store processed event IDs and skip (return 2xx, don't reprocess) on a repeat, the same idempotency pattern as `/.claude/skills/messaging-standards/SKILL.md` §2. Providers redeliver on timeout/non-2xx by design; this must be a normal, expected case, not an error path.

## 4. Respond Fast, Process Async

Acknowledge receipt (2xx) as soon as the payload is validated, signed, and durably queued — not after full business processing completes. Providers enforce their own timeout on the webhook call and will treat a slow response as a failure and retry, compounding load. Persist/enqueue synchronously, then hand off to async processing (`/.claude/skills/resilience-standards/SKILL.md` §2 or `/.claude/skills/messaging-standards/SKILL.md`).

## 5. Out-of-Order and Delayed Delivery

Don't assume events arrive in the order they occurred — a later event can arrive before an earlier one due to retries or provider-side delivery variance. If ordering matters for correctness (e.g. `subscription.created` must be processed before `subscription.updated`), either derive current state from the event payload itself (each event carries the full current state) rather than treating events as an ordered diff stream, or explicitly sequence using a version/sequence number in the payload if the provider supplies one.

## 6. Sending Webhooks (If This Service Delivers Them)

- Sign outgoing payloads the same way you'd want a provider to sign theirs (§2), so your customers can verify authenticity.
- Apply the same timeout/retry/backoff discipline as any external call (`/.claude/skills/resilience-standards/SKILL.md` §4) — with capped retry attempts and eventual dead-lettering/alerting, not infinite retry against a permanently-broken customer endpoint.
- Include an event ID and timestamp in every delivery so receivers can dedupe and replay-protect on their end.
