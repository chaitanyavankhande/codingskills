---
name: test-boilerplate-snippets
description: Ready-to-paste starter test skeletons per stack — JUnit 5 + Mockito, Kotlin + MockK, Spring Boot + Testcontainers, @WebMvcTest, React Testing Library, Playwright. Use when scaffolding a new test file and you want the correct starting shape for this codebase.
---

# Test Boilerplate Snippets

Ready-to-paste starter templates. Copy, rename, fill in — follow the full rules in the linked skill file, this is a starting skeleton, not a substitute for reading it.

## Backend Unit Test — Java (JUnit5 + Mockito)

See `/.claude/skills/backend-unit-testing/SKILL.md`.

```java
@ExtendWith(MockitoExtension.class)
class {ClassUnderTest}Test {

    @Mock
    private {Dependency} {dependency};

    @InjectMocks
    private {ClassUnderTest} {classUnderTest};

    @Test
    void {methodName}_when{Condition}_{expectedResult}() {
        // Given
        when({dependency}.{method}(any())).thenReturn({value});

        // When
        var result = {classUnderTest}.{methodName}({args});

        // Then
        assertThat(result).isEqualTo({expected});
    }
}
```

## Backend Unit Test — Kotlin (MockK)

```kotlin
class {ClassUnderTest}Test {

    private val {dependency}: {Dependency} = mockk()
    private val {classUnderTest} = {ClassUnderTest}({dependency})

    @Test
    fun `{methodName} when {condition} {expectedResult}`() {
        // Given
        every { {dependency}.{method}(any()) } returns {value}

        // When
        val result = {classUnderTest}.{methodName}({args})

        // Then
        assertThat(result).isEqualTo({expected})
    }
}
```

## Backend Integration Test — Spring Boot + Testcontainers

See `/.claude/skills/backend-integration-testing/SKILL.md`.

```java
@SpringBootTest
@Testcontainers
class {ClassUnderTest}IT {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16");

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }

    @Autowired
    private {ClassUnderTest} {classUnderTest};

    @Test
    void {methodName}_{scenario}() {
        // Given / When / Then
    }
}
```

## Backend Controller Test — `@WebMvcTest`

```java
@WebMvcTest({Controller}.class)
class {Controller}IT {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private {Service} {service};

    @Test
    void {endpoint}_{scenario}_returns{status}() throws Exception {
        when({service}.{method}(any())).thenReturn({value});

        mockMvc.perform(get("/api/v1/{resource}"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("${field}").value({expected}));
    }
}
```

## Frontend Component Unit Test — RTL + Vitest/Jest

See `/.claude/skills/frontend-unit-testing/SKILL.md`.

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { {Component} } from './{Component}';

describe('{Component}', () => {
  it('should {expected behavior} when {condition}', async () => {
    const user = userEvent.setup();
    render(<{Component} {...defaultProps} />);

    await user.click(screen.getByRole('button', { name: /{label}/i }));

    expect(await screen.findByText(/{expected text}/i)).toBeInTheDocument();
  });
});
```

## Frontend Custom Hook Test

```tsx
import { renderHook, act } from '@testing-library/react';
import { use{Hook} } from './use{Hook}';

describe('use{Hook}', () => {
  it('should {expected behavior}', () => {
    const { result } = renderHook(() => use{Hook}());

    act(() => result.current.{action}());

    expect(result.current.{state}).toBe({expected});
  });
});
```

## Frontend E2E Test — Playwright

See `/.claude/skills/frontend-integration-testing/SKILL.md`.

```ts
import { test, expect } from '@playwright/test';

test.describe('{Flow name}', () => {
  test('{scenario}', async ({ page }) => {
    await page.goto('/{path}');
    await page.getByRole('button', { name: '{label}' }).click();

    await expect(page.getByText('{expected text}')).toBeVisible();
  });
});
```

## Parameterized Test — Java

```java
@ParameterizedTest
@CsvSource({
    "{input1}, {expected1}",
    "{input2}, {expected2}",
})
void {methodName}_{scenario}(String input, String expected) {
    assertThat({classUnderTest}.{methodName}(input)).isEqualTo(expected);
}
```
