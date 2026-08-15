# Compiler Blind Spots — String-Bound and Reflective Dependents

Read this only when §1 triage put a target in a "Yes, semantic search needed" row. **Read only the half that matches the change's stack** — a backend-only change should not pay for the frontend catalog.

These are the dependents that a green build actively hides. The compiler verifies types; none of the bindings below are types. Renaming a field, a bean, or a key produces a clean compile, passing unit tests, and a broken application — which is exactly why this category dominates real-world impact incidents in this stack.

## Backend — Spring Boot / Java / Kotlin

| Binding | What breaks on rename/change | How to find dependents |
|---|---|---|
| **Jackson property names** (`@JsonProperty`, or the implicit field name) | The wire contract. Every API client, every stored JSON column, every fixture. A field rename is an API break even with no code change anywhere. | Search the field name as a bare string across `*.json`, test fixtures, OpenAPI specs, and frontend types |
| **JPA `@Column` / `@Table` / `@JoinColumn` names** | Mapping to already-migrated schema. Renaming the Java field is safe; renaming the column value is a migration (`/.claude/skills/database-migration-standards/SKILL.md` §3) | Search the column string in `src/main/resources/db/migration/**` |
| **Spring Data derived query methods** (`findByCustomerIdAndStatus`) | The method *name* is the query. Renaming a referenced entity property breaks it at context startup, not compile | Search the entity property name across repository interfaces |
| **`@Value("${...}")` / `@ConfigurationProperties` prefixes** | Config key binding. Fails at startup, or silently binds a default | Search the key across `application*.yml`, `application*.properties`, Helm values, CI env, Dockerfiles |
| **Bean names / `@Qualifier` / `@Component("name")`** | Injection resolves to the wrong bean or fails at startup | Search the bean-name string, including in `@Qualifier` and XML if any survives |
| **SpEL in `@PreAuthorize` / `@Cacheable` key / `@Query`** | Expressions reference property and parameter names as strings — a rename silently changes the security or cache semantics | Search the property name inside annotation string literals |
| **`@Cacheable`/`@CacheEvict` key expressions and cache names** | A key-shape change serves stale, wrong-shaped entries to every reader (`/.claude/skills/resilience-standards/SKILL.md` §5) | Search the cache name string |
| **MapStruct / mapper source-target property matching** | Implicit name-based mapping silently drops a field when one side is renamed | Check the generated mapper, or the `@Mapping` annotations naming the property |
| **`@Scheduled(cron = "${...}")`, `@ConditionalOnProperty`** | Job stops scheduling, or a bean silently stops registering | Search the property key |
| **Kafka/Rabbit topic, queue, exchange, and header names** | Producers and consumers bind by string, often across repos (`/.claude/skills/messaging-standards/SKILL.md` §7) | Search the topic/queue string; note consumers may be outside this repo |
| **Actuator/metric/span/log-field names** | Dashboards and alerts key on these; renaming blinds an alert with no error anywhere (`/.claude/skills/observability-standards/SKILL.md`) | Search the metric/field name string |
| **Reflection, `Class.forName`, service loaders, `@SpringBootTest` component scan paths** | Package/class moves break at runtime only | Search the fully-qualified name as a string |

## Frontend — React / TypeScript

| Binding | What breaks on rename/change | How to find dependents |
|---|---|---|
| **Route path strings** (`<Route path="/orders/:id">`, links, redirects) | Navigation, deep links, bookmarks, e2e specs | Search the path literal across components, tests, and any server-side redirect config |
| **`data-testid` attributes** | Every Playwright/Cypress/RTL query keyed on it. Tests fail *after* merge, in CI, not in the editor | Search the testid string across `*.spec.*`, `*.test.*`, `e2e/**` |
| **Barrel re-exports (`index.ts`)** | Renaming an export breaks importers that never referenced the file directly | Search both the symbol name and the barrel's import path |
| **API response field names consumed in components** | A backend rename lands here silently if the type is `any`, or if the type was hand-written rather than generated | Search the field name as a string and as a property access |
| **MSW handler URLs / mock fixtures** | Mocks stop matching; tests either fail confusingly or silently exercise a fallback | Search the URL pattern in `mocks/**`, `handlers.*` |
| **i18n message keys** | Missing-key fallback renders the raw key to users, no error | Search the key across locale JSON files |
| **CSS module class names / styled-component prop names** | Styling silently drops | Search the class name string |
| **`localStorage`/`sessionStorage` keys, cookie names** | Already-stored client state stops being read after deploy — the client-side equivalent of a persisted-data break | Search the key string |
| **Env vars (`VITE_*`, `NEXT_PUBLIC_*`)** | Build-time substitution silently yields `undefined` | Search across `.env*`, CI config, deployment manifests |

## The Rule Underneath All of These

**If the binding is a string, the compiler is not your oracle — search is.** When a target's identity crosses any of the boundaries above, treat "the build is green" as evidence of nothing, and report the dependents you found by search under `Silent breakage` in the §6 report, not under compiler-caught.
