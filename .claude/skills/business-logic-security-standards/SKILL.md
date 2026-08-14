---
name: business-logic-security-standards
description: Use when writing or reviewing code for workflows involving money, inventory, coupons, or multi-step state transitions — price/quantity manipulation, workflow bypass, business-logic race conditions, replay/idempotency for payments and orders. Trigger whenever the user implements or reviews checkout, payment, order, coupon, or any multi-step approval/state-machine flow.
---

# Business Logic Security Standards

These vulnerabilities don't match a CWE-style technical pattern — the code can be free of injection/XSS/IDOR and still be exploitable because it trusts something it shouldn't or allows a sequence of operations it shouldn't. For race conditions from a general correctness angle, see `/.claude/skills/resilience-standards/SKILL.md` §1; this file covers the security-impact version of the same problem.

## 1. Never Trust Client-Supplied Price, Quantity, or Totals

```java
// ❌ Trusts the client-computed total — a modified request can pay $0.01 for anything
@PostMapping("/checkout")
public OrderResponse checkout(@RequestBody CheckoutRequest request) {
    return orderService.placeOrder(request.items(), request.total()); // total from client
}

// ✅ Server recomputes price/total from trusted server-side data (current catalog
// prices, applicable discounts) — client-supplied total is ignored, not just validated
@PostMapping("/checkout")
public OrderResponse checkout(@RequestBody CheckoutRequest request) {
    var total = pricingService.calculateTotal(request.items()); // authoritative
    return orderService.placeOrder(request.items(), total);
}
```

Any field that determines money owed, discount applied, or quantity reserved must be recomputed or re-validated server-side from trusted data — never taken as given from the request, even if the frontend "already validated it." Same principle for negative quantities (`quantity: -5` turning a purchase into a refund if unvalidated) — enforce sane bounds server-side.

## 2. Workflow / State-Transition Bypass

For any multi-step flow with a defined order:

```text
create order → pay → confirm payment → ship
```

Verify the server enforces valid transitions and rejects out-of-order or skipped steps — e.g. a `ship` action must check the order is actually in a `PAID` state, not just that the caller is authenticated and the order exists. Ask explicitly: **can the attacker skip, repeat, reorder, or directly forge a state transition** by calling a later-stage endpoint without having gone through the required earlier stage?

```java
// ❌ No state check — any authenticated request can trigger shipment regardless of payment status
@PostMapping("/orders/{id}/ship")
public void ship(@PathVariable Long id) {
    shippingService.ship(id);
}

// ✅ Explicit state-machine check before allowing the transition
@PostMapping("/orders/{id}/ship")
public void ship(@PathVariable Long id) {
    var order = orderRepository.findById(id).orElseThrow();
    if (order.getStatus() != OrderStatus.PAID) {
        throw new InvalidOrderStateException(order.getStatus());
    }
    shippingService.ship(id);
}
```

Also check for **client-controlled state**: a `status`/`approved`/`verified` field accepted directly from a request body (mass assignment, `/.claude/skills/backend-security-review/SKILL.md` §7) that should only ever be set by a server-side process.

## 3. Business-Logic Race Conditions

The classic **check-then-act** vulnerability: a permission/balance/inventory check followed by an action, with a window in between where a concurrent request can invalidate the assumption the check relied on.

```java
// ❌ Race window between check and act — two concurrent requests can both pass
// the balance check before either debits the account, overdrawing it
if (account.getBalance().compareTo(amount) >= 0) {
    account.debit(amount); // separate step — another thread's debit isn't reflected yet
}

// ✅ Atomic at the database level — the check and the update happen as one operation
UPDATE accounts SET balance = balance - :amount
WHERE id = :accountId AND balance >= :amount;
// then check the affected row count — 0 rows means the balance check failed
```

Look for this pattern anywhere money, inventory, or a limited-use resource (a coupon, a single-redemption invite) is checked and then acted on in separate steps — prefer a single atomic database operation (conditional `UPDATE`, unique constraint, `SELECT ... FOR UPDATE`) over application-level check-then-act, especially under concurrent/duplicate/rapid-retry requests (double-click, parallel payment retries).

## 4. Replay and Idempotency for State-Changing Operations

Payments, order placement, refunds, and coupon redemption must be safe against a request being sent twice — a network retry, a double-click, or a deliberate replay must not double-charge, double-ship, or double-redeem. Use an idempotency key (`/.claude/skills/api-design-standards/SKILL.md` §8) and enforce uniqueness on it server-side (a unique DB constraint on the idempotency key + operation, not just a "check if it exists first" step — which is itself the check-then-act race from §3).

## 5. Excessive Trust in Frontend Validation

Client-side controls are never security controls — see `/.claude/skills/frontend-security-review/SKILL.md` §10 for why. The business-logic-specific version: for **every** rule that matters (pricing, eligibility, ownership, approval state, not just the price/quantity case in §1), confirm the equivalent server-side enforcement actually exists rather than assuming it does because the frontend behaves correctly in normal use.
