---
name: backend-unit-testing
description: Use when writing or reviewing Java/Kotlin unit tests for Spring Boot backend code — JUnit5, Mockito/MockK, AssertJ, mocking philosophy, parameterized tests. Trigger whenever the user asks to write, fix, or review a unit test for a service, component, util, or any backend class in isolation (no Spring context, no DB, no network).
---

# Backend Unit Testing (Java / Kotlin)

Prerequisite: read `/.claude/skills/testing-overview/SKILL.md` first for naming, coverage, and CI rules shared across all test types. This file covers what's specific to backend **unit** tests — isolated, no Spring context, no database, no network, milliseconds to run.

## 1. Toolchain

| Purpose | Java | Kotlin |
|---|---|---|
| Test runner | JUnit 5 (Jupiter) | JUnit 5 (Jupiter) |
| Mocking | Mockito | MockK (preferred over Mockito for Kotlin — handles `final` classes, coroutines, data classes cleanly) |
| Assertions | AssertJ (`assertThat`) | AssertJ or Kotlin's `kotlin.test` / MockK matchers — AssertJ preferred for consistency with Java modules |
| Parameterized tests | `@ParameterizedTest` + `@ValueSource`/`@CsvSource`/`@MethodSource` | Same |

Do not mix JUnit4 and JUnit5 in the same module. Do not use raw Mockito `Mockito.mock()` static calls when `@Mock`/`@InjectMocks` + `MockitoExtension` is available — keep setup declarative.

## 2. What to Mock (and What Not To)

**Mock:**
- Collaborators injected via constructor (other services, repositories, external clients)
- Anything that does I/O (DB, HTTP, filesystem, clock/time)

**Do NOT mock:**
- The class under test itself
- Simple value objects / DTOs / data classes — construct them for real
- Static utility methods you own, unless there's no way to avoid it (and if you find yourself needing `mockStatic`, treat it as a design smell — consider injecting the dependency instead)
- Types you don't own (e.g. don't mock `List` or `Optional` — use real instances)

**Rule of thumb:** mock at the boundary of the class under test, not inside it. If a test needs 6+ mocks to set up, the class likely has too many responsibilities — flag it rather than just writing the test.

## 3. Structure — Given-When-Then

```java
@ExtendWith(MockitoExtension.class)
class DiscountServiceTest {

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private DiscountService discountService;

    @Test
    void calculateDiscount_whenUserIsPremium_appliesTenPercent() {
        // Given
        var user = new User(id: 1L, tier: Tier.PREMIUM);
        when(userRepository.findById(1L)).thenReturn(Optional.of(user));

        // When
        var discount = discountService.calculateDiscount(1L, new BigDecimal("100.00"));

        // Then
        assertThat(discount).isEqualByComparingTo("10.00");
    }
}
```

Kotlin/MockK equivalent:

```kotlin
class DiscountServiceTest {

    private val userRepository: UserRepository = mockk()
    private val discountService = DiscountService(userRepository)

    @Test
    fun `calculateDiscount when user is premium applies ten percent`() {
        // Given
        val user = User(id = 1L, tier = Tier.PREMIUM)
        every { userRepository.findById(1L) } returns Optional.of(user)

        // When
        val discount = discountService.calculateDiscount(1L, BigDecimal("100.00"))

        // Then
        assertThat(discount).isEqualByComparingTo("10.00")
    }
}
```

Note: Kotlin backtick test names (`` `should do x when y` ``) are acceptable and preferred for readability — they don't need to follow the Java `methodName_condition_result` convention strictly, but must still clearly state the scenario and expectation.

## 4. One Behavior Per Test

Split tests by scenario, not by method:

```java
// ❌ Bad — tests two unrelated behaviors, unclear failure diagnosis
@Test
void testDiscount() {
    assertThat(service.calculateDiscount(premiumUser, amount)).isEqualTo(...);
    assertThat(service.calculateDiscount(regularUser, amount)).isEqualTo(...);
}

// ✅ Good — one scenario per test
@Test
void calculateDiscount_whenUserIsPremium_appliesTenPercent() { ... }

@Test
void calculateDiscount_whenUserIsRegular_appliesNoDiscount() { ... }
```

## 5. Exception & Edge Case Testing

Always test:
- The happy path
- At least one failure/exception path (invalid input, not-found, business-rule violation)
- Boundary values (0, negative, null/empty where applicable, max values)

```java
@Test
void withdraw_whenBalanceInsufficient_throwsInsufficientBalanceException() {
    var account = new Account(new BigDecimal("50.00"));

    assertThatThrownBy(() -> account.withdraw(new BigDecimal("100.00")))
        .isInstanceOf(InsufficientBalanceException.class)
        .hasMessageContaining("insufficient");
}
```

## 6. Parameterized Tests for Multiple Inputs

Use `@ParameterizedTest` instead of copy-pasted near-identical tests:

```java
@ParameterizedTest
@CsvSource({
    "PREMIUM, 10.00",
    "REGULAR, 0.00",
    "VIP,     20.00"
})
void calculateDiscount_appliesCorrectRatePerTier(Tier tier, BigDecimal expectedDiscount) {
    var user = new User(id: 1L, tier: tier);
    when(userRepository.findById(1L)).thenReturn(Optional.of(user));

    assertThat(discountService.calculateDiscount(1L, new BigDecimal("100.00")))
        .isEqualByComparingTo(expectedDiscount);
}
```

## 7. Verifying Interactions (Sparingly)

Only verify a mock interaction when the interaction itself IS the behavior being tested (e.g. "sends a notification"), not as a substitute for asserting the return value.

```java
@Test
void placeOrder_sendsConfirmationEmail() {
    orderService.placeOrder(order);

    verify(emailService).sendConfirmation(order.getCustomerEmail());
}
```

Avoid `verifyNoMoreInteractions()` as a blanket habit — it makes tests brittle against unrelated future changes. Use it only when over-invocation is itself the risk being guarded against.

## 8. Test Class Organization

- One test class per production class (`DiscountService` → `DiscountServiceTest`)
- Group related scenarios with `@Nested` classes when a class has multiple distinct behavior groups
- Keep setup in `@BeforeEach` minimal and obvious — if setup is complex, extract a builder/factory (see `/.claude/skills/testing-overview/SKILL.md` §7)

## 9. Common Anti-Patterns to Reject in Review

- Tests with no assertions (or assertions that always pass, e.g. `assertThat(result).isNotNull()` as the *only* check)
- Overuse of `any()` matchers hiding what's actually being tested
- Testing getters/setters generated by Lombok/`data class`
- Sleep-based waits (`Thread.sleep`) instead of proper synchronization — this belongs in integration tests only, and even there should be avoided (see `/.claude/skills/backend-integration-testing/SKILL.md`)
