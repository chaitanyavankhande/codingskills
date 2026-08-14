---
name: code-review-standards
description: Use when reviewing code for general quality — SOLID principles, design patterns, anti-patterns, DRY, YAGNI, naming, complexity, duplication, dead code. Distinct from security review. Trigger whenever the user asks for a code review, a PR review, or "does this look clean/well-designed", for either backend or frontend code.
---

# Code Review Standards

Language-agnostic code quality principles, shared across backend (Java/Kotlin) and frontend (TypeScript). Referenced by `/.claude/skills/backend-coding-standards/SKILL.md` and `/.claude/skills/frontend-coding-standards/SKILL.md` rather than duplicated in each. This file covers **design quality** — for security-specific review, see `/.claude/skills/security-review-overview/SKILL.md` instead; for a specific PR's test coverage, see `/.claude/skills/testing-overview/SKILL.md`.

## 1. Core Philosophy: Code Is a Liability, Not an Asset

Every line written is a line the team must read, test, debug, and maintain forever. Value is delivered by what the code *does*, not by how much of it exists. When two implementations are equally readable and correct, prefer the shorter one.

```java
// ❌ More lines, adds no clarity
public boolean isEligible(User user) {
    if (user.getAge() >= 18) {
        return true;
    } else {
        return false;
    }
}

// ✅ Same behavior, fewer lines, equally clear
public boolean isEligible(User user) {
    return user.getAge() >= 18;
}
```

This is **not** license to write dense, clever one-liners that trade readability for brevity:

```java
// ❌ Terse but unreadable — this is not the goal
var r = u.stream().filter(x -> x.a() >= 18 && x.c().equals("US")).map(x -> x.n()).toList();

// ✅ Concise AND readable — this is the goal
List<String> eligibleUserNames = users.stream()
    .filter(user -> user.getAge() >= 18 && user.getCountry().equals("US"))
    .map(User::getName)
    .toList();
```

Fewer lines is a tiebreaker, never the primary goal — clarity wins whenever the two are in tension.

## 2. SOLID Principles

**S — Single Responsibility.** A class/function should have one reason to change.
```java
// ❌ OrderService doing business logic AND email AND PDF generation
class OrderService {
    void placeOrder(Order o) { /* business logic */ sendConfirmationEmail(o); generateInvoicePdf(o); }
}

// ✅ Each concern owns its own reason to change
class OrderService { void placeOrder(Order o) { /* business logic only */ } }
class EmailService { void sendConfirmation(Order o) { ... } }
class InvoiceGenerator { void generate(Order o) { ... } }
```

**O — Open/Closed.** Open for extension, closed for modification — adding behavior shouldn't require editing existing, tested code.
```java
// ❌ Every new discount type means editing this method again
BigDecimal calculateDiscount(Tier tier) {
    return switch (tier) {
        case PREMIUM -> TEN_PERCENT;
        case VIP -> TWENTY_PERCENT;
        // adding REGIONAL means touching this switch again
    };
}

// ✅ New discount type = new class, zero edits to existing code (Strategy pattern, §3)
interface DiscountStrategy { BigDecimal calculate(Order order); }
```

**L — Liskov Substitution.** A subtype must be usable anywhere its base type is expected, without breaking correctness.
```java
// ❌ Violates LSP — callers of Bird.fly() break when given a Penguin
class Penguin extends Bird {
    @Override void fly() { throw new UnsupportedOperationException(); }
}
// ✅ Model the actual capability, don't force an inherited method that can't be honored
interface Flyable { void fly(); }
class Sparrow implements Flyable { ... }
class Penguin { /* no fly() — it was never a Flyable */ }
```

**I — Interface Segregation.** Don't force a class to depend on methods it doesn't use.
```java
// ❌ A Robot forced to implement eat() it doesn't need
interface Worker { void work(); void eat(); }

// ✅ Split by actual capability
interface Workable { void work(); }
interface Eatable { void eat(); }
class Robot implements Workable { ... }
class Human implements Workable, Eatable { ... }
```

**D — Dependency Inversion.** Depend on abstractions, not concrete implementations — this is why `/.claude/skills/backend-coding-standards/SKILL.md` §2 mandates constructor injection against interfaces.
```java
// ❌ Hard-coded to one concrete gateway — can't swap or mock cleanly
class OrderService { private final StripeGateway gateway = new StripeGateway(); }

// ✅ Depends on an abstraction, concrete impl is injected
class OrderService {
    private final PaymentGateway gateway; // interface
    OrderService(PaymentGateway gateway) { this.gateway = gateway; }
}
```

These apply to frontend design too — SRP maps directly to "one component, one job" (`/.claude/skills/frontend-coding-standards/SKILL.md` §1), and DIP maps to depending on a custom hook's abstraction rather than a concrete fetch call scattered across components.

## 3. Useful Design Patterns in This Stack

Not an exhaustive catalog — the ones that actually recur in Spring Boot/React work:

| Pattern | Use case | Where it shows up here |
|---|---|---|
| **Strategy** | Swappable algorithm/behavior selected at runtime | Discount calculation, payment method handling |
| **Builder** | Constructing complex objects step by step | Test fixtures (`/.claude/skills/testing-overview/SKILL.md` §7), complex DTOs |
| **Factory** | Centralize object creation logic | Creating the right `NotificationSender` per channel |
| **Repository** | Abstract data access behind an interface | Already provided by Spring Data JPA — don't reinvent it |
| **Decorator** | Add behavior without modifying the original | Wrapping a service call with caching or retry logic |
| **Adapter** | Convert a third-party API's shape to your own interface | Wrapping an external payment SDK behind `PaymentGateway` |
| **Custom Hook** | Frontend equivalent of extracting reusable logic | `useUser`, `useDebounce` (`/.claude/skills/frontend-coding-standards/SKILL.md` §4) |

Reach for a pattern because it solves a real problem you have — not to look "properly engineered." An unnecessary Factory around a single `new SomeClass()` call is over-engineering, not good design.

**Before introducing an abstraction, ask:**
1. Is there already an abstraction for this in the codebase?
2. Is there actual variation today, not just a hypothetical future one?
3. Is that variation likely to change independently?
4. Does the abstraction reduce coupling, or just add a layer to jump through?
5. Does it improve testability or is the class testable fine without it?
6. Does it prevent a real class of bug, or just look more "correct"?

If the honest answer to most of these is no, skip the abstraction.

**Before choosing a specific pattern, ask:** *what concrete problem does this pattern solve here* — not "the pattern exists," "it looks elegant," or "SOLID can be cited to justify it."

**Common misfires to reject in review:**

| Situation | Don't reach for | Because |
|---|---|---|
| An `if`/`else` exists | Strategy | Not every branch is a variation point — ask if the behavior is actually expected to vary independently first |
| An object gets created | Factory | `new Order()` doesn't need a factory around it |
| Something happens before/after a method | Decorator by default | Consider AOP/interceptor/filter first for genuinely cross-cutting concerns; Decorator is for composable business behavior |
| Two classes share a few lines | Inheritance | Ask if there's a genuine substitutable (LSP) relationship — otherwise composition, or just tolerate the duplication (Rule of Three, §4) |
| A service has exactly one Spring bean instance | Singleton pattern | That's just default Spring bean scope, not a reason to hand-roll `getInstance()` |
| DIP is cited | A new interface | A one-implementation interface with no real seam (no second implementation, no test-double need) is indirection, not inversion |

## 4. DRY — Don't Repeat Yourself (Correctly Understood)

DRY is about **duplicated knowledge/logic**, not duplicated-looking code. Two pieces of code that happen to look similar today but represent different business rules should stay separate — merging them creates a false coupling that breaks when one rule changes and the other shouldn't.

**Rule of Three:** don't abstract on the first duplication. Tolerate it once, watch it on the second occurrence, and extract the abstraction on the third — by then the actual shared shape is clear, rather than guessed.

```java
// Two validation methods that look alike today...
boolean isValidEmail(String s) { return s.contains("@") && s.length() < 255; }
boolean isValidUsername(String s) { return s.matches("\\w+") && s.length() < 255; }
// ...are NOT the same knowledge. Forcing them into one "isValidString(s, pattern)"
// helper because they're both "string + length check" often costs more than it saves.
```

## 5. YAGNI — You Aren't Gonna Need It

Don't build for hypothetical future requirements. Build what the current, confirmed requirement needs.

```java
// ❌ Generic plugin architecture for a feature with exactly one implementation today,
// built speculatively "in case we need more payment providers later"
interface PaymentProviderRegistry { void register(String key, PaymentProvider p); ... }

// ✅ A direct implementation. Extract the abstraction later, when a second
// real provider actually shows up (see Rule of Three, §4).
class StripePaymentService { ... }
```

Speculative generality adds real, present-day maintenance cost for a future that may never arrive — and if it does arrive, refactoring toward the abstraction with two real examples in hand produces a better abstraction than guessing upfront.

## 6. Anti-Patterns to Flag in Review

| Anti-pattern | What it looks like | Why it's a problem |
|---|---|---|
| **God class/component** | One class/component doing data fetching, business logic, and rendering/formatting | Impossible to test or change in isolation |
| **Anemic domain model** | Entities with only getters/setters, all logic pushed into services | Not always wrong (pragmatic in many Spring apps), but worth naming when business rules that clearly belong to an entity end up scattered across services instead |
| **Shotgun surgery** | One logical change requires editing 10 unrelated files | Signal of poor cohesion — related things aren't grouped together |
| **Magic numbers/strings** | `if (status == 3)` instead of `if (status == Status.SHIPPED)` | Unreadable, error-prone on change |
| **Premature optimization** | Complex caching/micro-optimization before profiling shows it's needed | Adds complexity for a problem that may not exist |
| **Copy-paste programming** | Duplicating a block instead of extracting it (once past the Rule of Three) | Bug fixes applied to one copy, forgotten in the other |
| **Callback hell** (frontend) | Deeply nested `.then().then().then()` chains | Use `async`/`await` instead |
| **Scope creep** | Diff includes renames, reformatting, or refactoring unrelated to the requirement | Hides the actual change, makes review harder, risks unreviewed regressions in code that wasn't supposed to move — see `/.claude/skills/feature-development-workflow/SKILL.md` Change Scope Discipline |
| **Abstraction explosion** | Interfaces/factories/wrapper layers added for a single implementation "to be safe" | Adds indirection and cognitive load with no present benefit — see the decision checklist below |
| **Primitive obsession** | A `String`/`int` standing in for a concept with its own rules (e.g. raw `String email` instead of an `Email` value object with validation) | Validation/formatting logic scatters everywhere instead of living in one place |
| **Boolean blindness** | `createUser(name, true, false, true)` | Call sites are unreadable without jumping to the signature — use named params (Kotlin) or a small enum/options object |
| **Hidden global/static mutable state** | A static field or singleton holding request-specific data | Breaks under concurrency, makes tests order-dependent — see `/.claude/skills/backend-coding-standards/SKILL.md` and `/.claude/skills/resilience-standards/SKILL.md` §1 |
| **Distributed monolith / shared-DB coupling** | Two independently-deployed services reading/writing the same database tables | Neither can actually be deployed or scaled independently — the split added operational cost without the isolation benefit |
| **Over-engineered CRUD** | Full hexagonal/DDD layering (ports, adapters, aggregates) on a feature that's a single table with three fields | Match architectural weight to actual complexity — see `/.claude/skills/backend-coding-standards/SKILL.md` §1 (Layering) |

## 7. Naming, Complexity, and Dead Code

- **Naming:** intention-revealing names over abbreviations (`calculateTotalPrice`, not `calcTP`). Avoid meaningless suffixes (`UserManager`, `DataInfo`) that describe nothing about actual responsibility.
- **Function length:** a rough guide, not a hard rule — if a method needs a scroll to read top-to-bottom, or mixes multiple levels of abstraction, extract sub-methods.
- **Nesting depth:** prefer guard clauses/early returns over deeply nested `if`s (aim for ≤3 levels).
```java
// ❌ Deep nesting
if (user != null) {
    if (user.isActive()) {
        if (user.hasPermission("ADMIN")) {
            // do the thing
        }
    }
}
// ✅ Guard clauses
if (user == null || !user.isActive() || !user.hasPermission("ADMIN")) {
    return;
}
// do the thing
```
- **Dead code:** delete unused imports, variables, methods, and commented-out code blocks. Git history is the archive — a codebase is not.
