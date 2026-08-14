---
name: websocket-standards
description: Use when writing or reviewing WebSocket code — connection handling, channel/message authorization, backpressure, reconnect logic. Trigger whenever the user adds a WebSocket endpoint/handler or a client-side WebSocket connection for bidirectional real-time communication.
---

# WebSocket Standards

Use WebSockets when the system genuinely needs **bidirectional**, long-lived communication — client sends messages, not just receives them. If communication is server-to-client only, prefer `/.claude/skills/server-sent-events-standards/SKILL.md` instead — it's simpler infrastructure (plain HTTP, works through more proxies/load balancers without special handling) for the same one-way use case.

## 1. Authentication at Connection Establishment

Authenticate during the connection handshake, not per-message. A WebSocket connection typically can't carry a fresh `Authorization` header per message the way REST can — authenticate once at `CONNECT`/handshake time (session cookie, token in the handshake query/header, or a STOMP `CONNECT` frame) and bind the resulting principal to the connection for its lifetime.

```java
// ✅ Reject the handshake itself for an invalid/missing token — don't accept
// the connection and check authorization later on individual messages
@Override
public boolean beforeHandshake(ServerHttpRequest request, ServerHttpResponse response,
                                WebSocketHandler wsHandler, Map<String, Object> attributes) {
    var token = extractToken(request);
    if (!tokenService.isValid(token)) {
        response.setStatusCode(HttpStatus.UNAUTHORIZED);
        return false;
    }
    attributes.put("principal", tokenService.getPrincipal(token));
    return true;
}
```

**Cross-Site WebSocket Hijacking (CSWSH):** if the handshake authenticates via a cookie (browsers attach cookies to the WebSocket handshake request automatically, same as any other request to that origin), the handshake is exactly as vulnerable to a cross-site forgery as any cookie-authenticated HTTP request — a malicious page can open a WebSocket connection to your app and ride the victim's session, and standard CSRF tokens (`/.claude/skills/backend-security-review/SKILL.md` §12) usually aren't wired into the WS handshake path the way they are for form/AJAX submissions. Explicitly validate the `Origin` header against an allow-list during `beforeHandshake` when cookie-based auth is in play — don't rely on `SameSite` alone, since the WS handshake is a cross-origin-capable request some older browsers/proxy configurations don't apply it to consistently. This is unnecessary (though harmless) when the handshake auth is a bearer token/query param a malicious page can't silently attach — but confirm which mechanism is actually in use rather than assuming.

## 2. Per-Channel / Per-Message Authorization

Being authenticated on the connection doesn't mean authorized for every channel/topic the connection subscribes to afterward — re-check authorization at each subscription, the same object-level check discipline as `/.claude/skills/backend-security-review/SKILL.md` §6 (IDOR).

```java
// ❌ Any authenticated connection can subscribe to any order's updates
@SubscribeMapping("/topic/orders/{orderId}")
public void subscribe(@DestinationVariable Long orderId) { ... }

// ✅ Verify the connected principal actually owns/may access this order
@SubscribeMapping("/topic/orders/{orderId}")
public void subscribe(@DestinationVariable Long orderId, Principal principal) {
    if (!orderService.belongsTo(orderId, principal.getName())) {
        throw new AccessDeniedException("Not authorized for this order's updates");
    }
}
```

For STOMP over WebSocket specifically, this same check belongs in a `ChannelInterceptor` on `SUBSCRIBE`/`SEND` frames — don't assume the initial handshake authentication (§1) covers every destination a client subsequently subscribes to. In a multi-tenant system, apply the tenant-scoping discipline from `/.claude/skills/multi-tenancy-security-standards/SKILL.md` to every channel/topic name and payload, the same as any other tenant-scoped data access.

## 3. Payload Validation and Size Limits

Validate every inbound message the same as any other untrusted input (`/.claude/skills/security-review-overview/SKILL.md` §4) — a WebSocket message is client-controlled input, not an internal call. Bound maximum message size and reject oversized frames before they're fully buffered.

## 4. Rate Limiting and Backpressure

- Rate-limit inbound messages per connection — an open bidirectional channel is an easy target for a client to flood.
- Bound outbound send buffers per connection; if a slow client isn't draining fast enough, define what happens (drop oldest, disconnect, apply backpressure) rather than letting the buffer grow unbounded and exhaust server memory (`/.claude/skills/performance-standards/SKILL.md` §3).

## 5. Connection Lifecycle

- **Reconnect behavior:** clients will disconnect and reconnect (network blips, mobile backgrounding) — design the protocol so a client can resume/resync state after reconnecting rather than assuming a single unbroken session.
- **Duplicate and out-of-order messages:** apply the same assumptions as `/.claude/skills/messaging-standards/SKILL.md` §1 if messages carry business meaning — a reconnect-triggered resend shouldn't double-apply an action.
- **Disconnect handling:** clean up server-side subscriptions/resources on disconnect (including ungraceful ones — set a heartbeat/ping-pong timeout so a half-open TCP connection doesn't hold resources indefinitely).
- Bound total concurrent connections per instance (`/.claude/skills/performance-standards/SKILL.md` §3) and include connection count in metrics (`/.claude/skills/observability-standards/SKILL.md` §2).
