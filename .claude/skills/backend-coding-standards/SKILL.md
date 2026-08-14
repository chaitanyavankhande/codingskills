---
name: backend-coding-standards
description: Use when writing or reviewing Spring Boot backend code in Java or Kotlin — layering, dependency injection, exception handling, DTO/entity separation, logging, validation, transaction boundaries and @Transactional semantics. Trigger whenever the user writes a controller, service, repository, or any backend production code (not test code).
---

# Backend Coding Standards (Spring Boot / Java / Kotlin)

For SOLID principles, design patterns, anti-patterns, DRY/YAGNI, and general code-quality review, see `/.claude/skills/code-review-standards/SKILL.md` — this file covers Spring/Java/Kotlin-specific conventions only.

## 1. Layering

Strict one-direction dependency flow:

```
Controller → Service → Repository → Database
```

- Controllers: HTTP concerns only (request mapping, status codes, DTO validation). No business logic.
- Services: business logic lives here. No `HttpServletRequest`, no JSON annotations.
- Repositories: data access only. No business logic.

A controller must never call a repository directly, and a service must never depend on a controller. If you find a service reaching "backwards" into web-layer types, that's a layering violation — fix it, don't work around it.

The service layer is also where transaction boundaries belong — see §14.

### 1a. Mechanical Enforcement (ArchUnit)

The rule above is prose — nothing stops a fast-moving change (human or agent) from violating it once and merging anyway. Don't rely on prose alone for a rule this fundamental: encode it as an ArchUnit test that fails the build on violation.

```java
@AnalyzeClasses(packages = "com.company.app", importOptions = ImportOption.DoNotIncludeTests.class)
class LayeringArchitectureTest {

    @ArchTest
    static final ArchRule layering = layeredArchitecture().consideringOnlyDependenciesInLayers()
        .layer("Controller").definedBy("..controller..")
        .layer("Service").definedBy("..service..")
        .layer("Repository").definedBy("..repository..")
        .whereLayer("Controller").mayNotBeAccessedByAnyLayer()
        .whereLayer("Repository").mayOnlyBeAccessedByLayers("Service");

    @ArchTest
    static final ArchRule servicesDontDependOnWebTypes = noClasses()
        .that().resideInAPackage("..service..")
        .should().dependOnClassesThat().resideInAnyPackage(
            "org.springframework.web..", "jakarta.servlet..");
}
```

Add this once per project, run it as part of the normal test suite (no separate CI stage needed) — it turns "a controller must never call a repository directly" from something a reviewer has to notice into something the build refuses to merge. If the codebase is organized as a modular monolith (see §8 — by-feature packages), add [Spring Modulith](https://spring.io/projects/spring-modulith)'s `ApplicationModules.of(AppApplication.class).verify()` alongside it to enforce module boundaries the same way, not just intra-module layering.

## 2. Dependency Injection

**Always constructor injection.** Never field injection (`@Autowired` on a field).

```java
// ❌ Bad
@Service
public class OrderService {
    @Autowired
    private PaymentGateway paymentGateway;
}

// ✅ Good
@Service
public class OrderService {
    private final PaymentGateway paymentGateway;

    public OrderService(PaymentGateway paymentGateway) {
        this.paymentGateway = paymentGateway;
    }
}
```

Kotlin — use primary constructor injection, `val` for immutability:

```kotlin
@Service
class OrderService(
    private val paymentGateway: PaymentGateway
)
```

Constructor injection makes dependencies explicit, enables `final`/`val` fields, and makes unit testing straightforward without reflection tricks (see `/.claude/skills/backend-unit-testing/SKILL.md`).

## 3. DTO / Entity Separation

**Never expose JPA entities directly through the API.** Always map to a dedicated DTO/response type.

```java
// ❌ Bad — leaks persistence structure, lazy-loading exceptions, internal fields
@GetMapping("/{id}")
public User getUser(@PathVariable Long id) {
    return userRepository.findById(id).orElseThrow();
}

// ✅ Good — explicit contract, decoupled from schema
@GetMapping("/{id}")
public UserResponse getUser(@PathVariable Long id) {
    var user = userRepository.findById(id).orElseThrow(() -> new UserNotFoundException(id));
    return UserResponse.from(user);
}
```

Use Java `record` / Kotlin `data class` for DTOs — immutable, concise, `equals`/`hashCode`/`toString` for free.

```java
public record UserResponse(Long id, String name, String email) {
    static UserResponse from(User user) {
        return new UserResponse(user.getId(), user.getName(), user.getEmail());
    }
}
```

Mapping: for simple cases, static factory methods (as above) are enough. For complex object graphs, use MapStruct rather than hand-rolled mapping sprawl.

## 4. Exception Handling

Use a centralized `@RestControllerAdvice` — don't scatter `try/catch` returning ad-hoc error bodies across controllers.

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(UserNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(new ErrorResponse("USER_NOT_FOUND", ex.getMessage()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex) {
        return ResponseEntity.badRequest()
            .body(new ErrorResponse("VALIDATION_FAILED", ex.getMessage()));
    }
}
```

- Define custom exceptions per meaningful failure case (`UserNotFoundException`, `InsufficientBalanceException`) — don't throw generic `RuntimeException`.
- Never leak stack traces or internal exception messages to the client response body.
- Error response shape must be consistent across the whole API (see `/.claude/skills/api-design-standards/SKILL.md`).

## 5. Validation

Use Bean Validation (`jakarta.validation`) on request DTOs, not manual `if` checks scattered in the controller/service:

```java
public record CreateUserRequest(
    @NotBlank String name,
    @Email String email,
    @Min(18) int age
) {}

@PostMapping
public ResponseEntity<UserResponse> createUser(@Valid @RequestBody CreateUserRequest request) { ... }
```

## 6. Null Handling

- Java: return `Optional<T>` from repository/service methods that may legitimately return nothing — never return `null` from a public method. Don't overuse `Optional` as a field type or method parameter.
- Kotlin: use nullable types (`User?`) and let the compiler enforce handling. **Never use `!!`** outside of tests/prototypes — it defeats the purpose of Kotlin's null safety. Use `?:`, `let`, or explicit exception-throwing instead.

```kotlin
// ❌ Bad
val user = userRepository.findById(id)!!

// ✅ Good
val user = userRepository.findById(id) ?: throw UserNotFoundException(id)
```

## 7. Logging

- Use SLF4J (`org.slf4j.Logger`), never `System.out.println` or `printStackTrace`.
- Log levels: `ERROR` (needs attention now), `WARN` (unexpected but handled), `INFO` (significant business events — order placed, user registered), `DEBUG` (developer diagnostics, off by default in prod).
- **Never log secrets, passwords, tokens, full card numbers, or other PII** at any level.
- Use structured/parameterized logging, not string concatenation:

```java
// ❌ Bad — string concat, and unconditionally builds the string even if DEBUG is off
log.debug("Processing order " + orderId + " for user " + userId);

// ✅ Good
log.debug("Processing order {} for user {}", orderId, userId);
```

For structured log fields, metrics, tracing, health checks, and graceful shutdown, see `/.claude/skills/observability-standards/SKILL.md`.

## 8. Package Structure

Organize by feature/domain, not by technical layer, for anything beyond a small service:

```
✅ Preferred (by feature)          ⚠️ Avoid at scale (by layer)
com.company.orders/                com.company.controllers/
  OrderController                    OrderController
  OrderService                       UserController
  OrderRepository                  com.company.services/
com.company.users/                   OrderService
  UserController                     UserService
  UserService                      com.company.repositories/
  UserRepository                     OrderRepository
                                      UserRepository
```

By-layer packaging forces navigating 3 packages to understand one feature; by-feature keeps related code together.

## 9. Configuration

- Externalize all environment-specific values (`application.yml` + profiles), never hardcode URLs, credentials, or environment-dependent constants in code.
- Use `@ConfigurationProperties` classes for grouped config rather than scattered `@Value("${...}")` injections.
- Secrets come from a secrets manager / environment variables — never committed to `application.yml` in plaintext (see `/.claude/skills/architecture-security-review/SKILL.md`).

## 10. Lombok (if used)

Acceptable for reducing boilerplate (`@Getter`, `@RequiredArgsConstructor` for `final` field constructor generation), but:
- Never use `@Data` on JPA entities (generates `equals`/`hashCode` over all fields including lazy associations — causes `LazyInitializationException` and broken `hashCode` contracts with Hibernate proxies).
- Prefer Java `record` over Lombok for immutable DTOs where the JDK version allows it — one less dependency, compiler-verified.

## 11. Money

**Never use `double`/`float` for monetary values.** Binary floating point cannot represent decimal fractions like `0.10` exactly, and the rounding error compounds across calculations — this is a correctness bug, not a style preference.

```java
// ❌ 0.1 + 0.2 != 0.3 in binary floating point — this WILL produce wrong totals
double price = 19.99;
double total = price * quantity;

// ✅ Exact decimal arithmetic, explicit scale and rounding
BigDecimal price = new BigDecimal("19.99");
BigDecimal total = price.multiply(BigDecimal.valueOf(quantity))
    .setScale(2, RoundingMode.HALF_UP);
```

Kotlin: same rule, `BigDecimal` — Kotlin's `Double`/`Float` have the identical binary representation problem.

Always construct `BigDecimal` from a `String` or `long`/`int`, never from a `double` literal (`new BigDecimal(0.1)` already carries the binary imprecision before you even start). Define currency, scale, and rounding mode explicitly at the boundary where a value enters the system — don't let each call site guess.

## 12. Date and Time

Use `java.time` (`javax.time`/`kotlinx.datetime` equivalents apply the same rules) — never the legacy `Date`/`Calendar` classes in new code.

| Type | Use for |
|---|---|
| `Instant` | A machine timestamp (event occurred at, created at) — always UTC internally |
| `LocalDate` | A date with no time/zone component (birth date, due date) |
| `LocalDateTime` | A date+time with no zone — use only when the zone is genuinely irrelevant to the value's meaning |
| `OffsetDateTime` | A timestamp where the offset itself is part of the contract (e.g. an API response a client needs to render in the original offset) |
| `ZonedDateTime` | Business rules that depend on a specific IANA time zone (e.g. "billing day resets at midnight in the customer's zone") |

Store and transmit timestamps in UTC by default; convert to a local zone only at the display/business-rule boundary that actually needs it. Never do timestamp arithmetic by hand (`+ 86400000` milliseconds) — use `Duration`/`Period` and let the library handle DST and leap seconds.

## 13. Dependency Management

Before adding a library, confirm the functionality isn't already available in the JDK, Kotlin stdlib, Spring, or an existing project dependency — a new dependency is a permanent maintenance and security-surface cost, not a free convenience.

- Prefer actively maintained libraries with a supported release cadence over abandoned ones, even if the abandoned one is more "elegant."
- Remove dependencies that are no longer used — an unused dependency still ships in the artifact and still needs patching.
- Keep transitive dependency trees in mind: adding one library can pull in a dozen others.
- Run dependency/CVE scanning in CI (see `/.claude/skills/backend-security-review/SKILL.md` §9) — this section is about hygiene and necessity, that one is about known-vulnerability triage.

## 14. Transaction Management

Transaction boundaries are a design decision, not an annotation you sprinkle where a test failed. Three of the most common production bugs in Spring applications come from getting this wrong, and all three fail *silently* — the code compiles, the happy path passes, and data integrity is quietly not what you think it is.

**The boundary belongs at the service layer** — the layer that owns a complete unit of business work (§1). Not the controller (which would hold a DB connection open for the entire HTTP request, including response serialization), and not the repository (where each individual save becomes its own transaction, so a multi-step operation can half-commit).

```java
// ✅ One business operation = one transaction, declared at the service layer
@Service
public class OrderService {
    @Transactional
    public OrderResponse placeOrder(PlaceOrderCommand command) {
        var order = orderRepository.save(...);
        inventoryRepository.reserve(...);   // both commit, or neither does
        return OrderResponse.from(order);
    }
}
```

**Self-invocation silently bypasses the transaction.** `@Transactional` works through a proxy — an internal call from one method to another in the *same* class never passes through that proxy, so the annotation does nothing at all:

```java
// ❌ processAll() has no transaction, and neither does processOne() when called this way —
// the annotation is silently inert. Nothing warns you.
@Service
public class BatchService {
    public void processAll(List<Item> items) {
        items.forEach(this::processOne);   // internal call — proxy not involved
    }

    @Transactional
    public void processOne(Item item) { ... }
}

// ✅ Cross the proxy boundary: put @Transactional on the entry point that's actually
// called from outside, or split the inner method into a separate injected bean
@Transactional
public void processAll(List<Item> items) { ... }
```

The same applies to `@Async`, `@Cacheable`, and `@PreAuthorize` — all proxy-based, all silently inert on self-invocation. When an annotation "isn't working," check whether the call crosses the proxy before assuming a configuration problem (`/.claude/skills/systematic-debugging/SKILL.md`).

**Rollback is not automatic for checked exceptions.** By default Spring rolls back on `RuntimeException`/`Error` only — a checked exception propagating out of a `@Transactional` method **commits**:

```java
// ❌ Throws, but the partial work above it commits anyway
@Transactional
public void transfer(...) throws InsufficientFundsException { ... }

// ✅ Declare it explicitly if checked exceptions must roll back
@Transactional(rollbackFor = InsufficientFundsException.class)
```

Prefer unchecked exceptions for business failures (§4 already recommends custom exceptions) so default behavior is the correct behavior.

**Keep transactions short, and keep slow I/O out of them.** An external HTTP call, a message publish, or a file upload inside a transaction holds a database connection for the full duration of that call — under load this exhausts the connection pool and takes the service down for reasons that look unrelated to the slow dependency (`/.claude/skills/performance-standards/SKILL.md` §2, `/.claude/skills/resilience-standards/SKILL.md` §4). Do the external call outside the transaction, or use the transactional outbox pattern (`/.claude/skills/messaging-standards/SKILL.md` §4) when the DB write and the external effect must be atomic.

Also:
- Use `@Transactional(readOnly = true)` on read-only service methods — lets the JPA provider skip dirty-checking and allows routing to a read replica where one exists.
- **Transactions do not cross threads.** Work handed to an executor runs outside the caller's transaction (`/.claude/skills/resilience-standards/SKILL.md` §2).
- Don't solve a concurrency bug by raising the isolation level reflexively — for check-then-act races on money/inventory, a single atomic conditional `UPDATE` or a unique constraint is usually the correct fix (`/.claude/skills/business-logic-security-standards/SKILL.md` §3).
