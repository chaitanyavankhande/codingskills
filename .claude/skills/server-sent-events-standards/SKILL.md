---
name: server-sent-events-standards
description: Use when writing or reviewing Server-Sent Events (SSE) code — server-to-client event streams over plain HTTP. Trigger whenever the user adds an SSE endpoint, an EventSource-based client, or a streaming/notification feature that's one-directional (server pushes, client doesn't send back over the same channel).
---

# Server-Sent Events (SSE) Standards

Use SSE when communication is **server → client only** — live notifications, progress updates, streaming responses. It runs over plain HTTP (no protocol upgrade), which means it works through standard proxies/load balancers and browser tooling more easily than WebSockets, at the cost of being one-directional. If the client also needs to send messages back over the same channel, use `/.claude/skills/websocket-standards/SKILL.md` instead.

## 1. Authorization

Same rule as any other endpoint: authenticate and authorize before opening the stream, and re-verify access to the specific resource being streamed (`/.claude/skills/backend-security-review/SKILL.md` §6) — an SSE endpoint is a long-lived GET request, not a special case exempt from the usual checks.

```java
@GetMapping(value = "/orders/{orderId}/events", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public SseEmitter streamOrderEvents(@PathVariable Long orderId, @AuthenticationPrincipal UserDetails principal) {
    if (!orderService.belongsTo(orderId, principal.getUsername())) {
        throw new AccessDeniedException("Not authorized for this order's events");
    }
    return orderEventPublisher.subscribe(orderId);
}
```

## 2. Event IDs and Reconnection

Assign every event a monotonically increasing `id` field. Browsers' built-in `EventSource` automatically reconnects on disconnect and sends the last received event ID back via the `Last-Event-ID` header — the server must support resuming from that ID so the client doesn't miss events that occurred during the gap:

```text
id: 42
event: order-status-changed
data: {"orderId": 123, "status": "SHIPPED"}

```

On reconnect with `Last-Event-ID: 42`, replay events after 42 from a buffer/store rather than starting the stream from "now" and silently dropping what happened in between.

## 3. Keepalives

Send a periodic comment/heartbeat (`: keepalive\n\n`) on an interval shorter than any intermediate proxy's idle-connection timeout — an idle SSE connection with no traffic for too long gets silently dropped by many load balancers/proxies without either side receiving a clean close.

## 4. Bounded Event Size and Backpressure

Bound the size of any single event payload — SSE is not meant for large payloads (use a normal endpoint + a "ready" event pointing to it instead). If the consumer can't keep up with the event rate, define what happens (drop, coalesce, disconnect) rather than letting a per-connection buffer grow unbounded (`/.claude/skills/performance-standards/SKILL.md` §3).

## 5. Proxy and Load-Balancer Behavior

- Disable response buffering for the SSE endpoint at the proxy layer (e.g. nginx `proxy_buffering off`) — buffering defeats the purpose of a streaming response and delays delivery.
- Confirm the load balancer's idle timeout exceeds the keepalive interval (§3), and that it supports long-lived HTTP connections at all — some default configs assume short-lived request/response cycles.

## 6. Disconnect Handling

Clean up server-side subscriptions and any associated resources (listeners, publisher registrations) when the client disconnects — detect this via the emitter's completion/timeout/error callbacks (`SseEmitter#onCompletion`/`onTimeout`/`onError` in Spring), not just by letting the connection time out unnoticed.
