---
name: backend-integration-testing
description: Use when writing or reviewing Spring Boot integration tests — @SpringBootTest, Testcontainers, WireMock, test slices like @WebMvcTest/@DataJpaTest. Trigger whenever the user asks to write, fix, or review a test that spans multiple layers, hits a real database, or calls an external service — anything beyond a single class in isolation.
---

# Backend Integration Testing (Spring Boot)

Prerequisite: read `/.claude/skills/testing-overview/SKILL.md` first for naming, coverage, and CI rules shared across all test types. This file covers Spring Boot **integration** tests — real Spring context, real database (via container), real (or stubbed) external HTTP calls.

## 1. Toolchain

| Purpose | Tool |
|---|---|
| Full application context | `@SpringBootTest` |
| Real database | **Testcontainers** (Postgres/MySQL matching prod) — never H2/in-memory as a substitute for the real DB engine |
| External HTTP dependencies | WireMock (stub server) |
| Controller-layer HTTP calls | `MockMvc` (servlet stack) or `WebTestClient` (reactive/WebFlux) |
| Test slices | `@WebMvcTest`, `@DataJpaTest`, `@JsonTest`, `@RestClientTest` |

**Why Testcontainers over H2:** H2 doesn't enforce the same SQL dialect, constraints, or JSON/array column behavior as Postgres/MySQL. Tests passing against H2 but failing against real Postgres in production is a recurring, avoidable failure mode — always test against the same engine you deploy.

## 2. Choosing the Right Scope: Slice vs Full Context

Don't reach for `@SpringBootTest` by default — it's the slowest option. Pick the narrowest slice that still exercises real integration:

| Need to test | Use |
|---|---|
| Controller + request/response mapping, validation, security filters | `@WebMvcTest(UserController.class)` + `MockMvc` |
| Repository + real SQL/JPQL against real DB | `@DataJpaTest` + Testcontainers |
| JSON (de)serialization only | `@JsonTest` |
| Full request → controller → service → repository → DB flow | `@SpringBootTest(webEnvironment = RANDOM_PORT)` |

Use full `@SpringBootTest` for the handful of true end-to-end backend flows that matter (e.g. "place order" happens across 4 layers) — not as the default for every test.

## 3. Testcontainers Setup

```java
@SpringBootTest
@Testcontainers
class OrderRepositoryIT {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16")
            .withDatabaseName("test_db");

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }

    @Autowired
    private OrderRepository orderRepository;

    @Test
    void findByCustomerId_returnsOnlyThatCustomersOrders() {
        // Given
        orderRepository.save(new Order(customerId: 1L, total: new BigDecimal("50.00")));
        orderRepository.save(new Order(customerId: 2L, total: new BigDecimal("30.00")));

        // When
        var results = orderRepository.findByCustomerId(1L);

        // Then
        assertThat(results).hasSize(1).extracting(Order::getCustomerId).containsOnly(1L);
    }
}
```

**Performance tip:** use a shared singleton container across the test suite (static container + reused JVM) rather than spinning up a new container per test class — this is the single biggest lever for keeping integration suite runtime sane.

## 4. Test Isolation

- Each test must be independent — don't rely on data left behind by a previous test.
- Prefer `@Transactional` + automatic rollback for tests that only read/write within the test itself.
- For tests needing committed state (e.g. testing behavior across a real transaction boundary), explicitly clean up in `@AfterEach` rather than relying on rollback.
- Use `@Sql` scripts or builder-based seed helpers for consistent starting state — not hand-written `INSERT` strings scattered per test.

## 5. Testing the Controller Layer

```java
@WebMvcTest(OrderController.class)
class OrderControllerIT {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private OrderService orderService;

    @Test
    void getOrder_whenOrderExists_returns200WithBody() throws Exception {
        when(orderService.findById(1L)).thenReturn(new OrderDto(1L, "PLACED"));

        mockMvc.perform(get("/api/orders/1"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.status").value("PLACED"));
    }

    @Test
    void getOrder_whenOrderNotFound_returns404() throws Exception {
        when(orderService.findById(99L)).thenThrow(new OrderNotFoundException(99L));

        mockMvc.perform(get("/api/orders/99"))
            .andExpect(status().isNotFound());
    }
}
```

`@WebMvcTest` loads only the web layer — service is mocked here deliberately (this is the one place mocking the service is correct: you're testing the HTTP/controller contract, not business logic).

**Security-sensitive endpoints need a test at this boundary specifically.** A service-layer unit test that mocks out the authorization check proves the service behaves correctly *given* an authorization decision — it doesn't prove the endpoint actually enforces one. Regression tests for findings from `/.claude/skills/backend-security-review/SKILL.md`, `/.claude/skills/authentication-session-security-standards/SKILL.md`, or `/.claude/skills/multi-tenancy-security-standards/SKILL.md` (e.g. "unauthorized user cannot access another user's resource") belong here or in a full `@SpringBootTest`, with real security filters in the request path — not in a unit test with the security layer mocked away.

## 6. Stubbing External Services with WireMock

Never call real third-party APIs in tests. Stub them:

```java
@SpringBootTest
class PaymentServiceIT {

    static WireMockServer wireMock = new WireMockServer(0);

    @BeforeAll
    static void startWireMock() {
        wireMock.start();
        configureFor("localhost", wireMock.port());
    }

    @Test
    void chargeCard_whenGatewayApproves_returnsSuccess() {
        stubFor(post(urlEqualTo("/v1/charges"))
            .willReturn(aResponse().withStatus(200).withBody("""{"status":"approved"}""")));

        var result = paymentService.chargeCard(request);

        assertThat(result.isApproved()).isTrue();
    }

    @Test
    void chargeCard_whenGatewayTimesOut_retriesAndFails() {
        stubFor(post(urlEqualTo("/v1/charges")).willReturn(aResponse().withFixedDelay(5000)));

        assertThatThrownBy(() -> paymentService.chargeCard(request))
            .isInstanceOf(PaymentGatewayTimeoutException.class);
    }
}
```

Also test the failure paths (timeout, 4xx, 5xx, malformed response) — not just the happy path. Gateway/network failures are exactly what integration tests exist to catch.

## 7. What NOT to Do

- Don't mock the repository in a test whose whole point is verifying repository/DB behavior — that's testing nothing.
- Don't use `Thread.sleep()` to wait for async behavior — use Awaitility (`await().atMost(...).until(...)`) instead.
- Don't point integration tests at a shared persistent dev/staging database — always an ephemeral container.
- Don't let integration tests silently depend on execution order (`@TestMethodOrder` should be the rare exception, not the norm).

## 8. Naming

Suffix integration test classes with `IT` (or `IntegrationTest`, pick one per repo and stay consistent) so CI can run unit and integration suites as separate stages — unit tests on every commit, integration tests pre-merge (see `/.claude/skills/testing-overview/SKILL.md` §5 for CI gate policy).
