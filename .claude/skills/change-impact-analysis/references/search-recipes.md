# Search Recipes

Read this only once you've reached §3 and are actually searching — `SAFE-IN-PLACE` cases never get here.

Every recipe follows the same shape: **count first, then read context, never read whole files.**

## Step 1 — Always Count First

```bash
rg -c "calculateTotal" --glob '!**/node_modules/**' --glob '!**/build/**' --glob '!**/dist/**'
```

One line per matching file. This single call decides your entire strategy via §3's fan-out table, and costs almost nothing. Never skip it in favour of jumping straight to a context-bearing search.

## Step 2 — Read Context, Not Files

```bash
rg -n -C 3 "calculateTotal" --glob '!**/node_modules/**' --glob '!**/build/**'
```

Three lines either side is enough to classify almost any call site. Widen to a targeted ~30-line read only when you genuinely cannot tell what a hit does.

## Standard Exclusions

Always exclude: `node_modules`, `build`, `dist`, `target`, `.git`, `out`, `coverage`, `*.min.js`, lockfiles.
Never exclude: test sources, resources, migrations, `*.yml`/`*.yaml`, `*.json` fixtures, `*.proto`, `*.graphql`, `*.wsdl`. Those hold real dependents.

## Per Symbol Kind

| Target | Search |
|---|---|
| **Method / function** | `rg -c '\.methodName\('` — the leading `.` and trailing `(` cut most false positives from same-named symbols |
| **Interface / abstract method** | Search the method name **and** the interface name, to catch implementations and overrides that the call-site search misses |
| **Class / type** | `rg -c '\bTypeName\b'`, plus `import.*TypeName` to separate real importers from incidental mentions |
| **Exported TS symbol** | Search the symbol name **and** the barrel path (`from '.*components'`) — importers may go through `index.ts` |
| **React component** | `rg -c '<ComponentName'` for usage, plus `import.*ComponentName` |
| **React hook** | `rg -c 'useThing\('` |
| **DTO / entity field** | Search the field name as a property access **and** as a bare string (`'fieldName'`, `"fieldName"`) — Jackson, JPA, fixtures, and frontend consumers bind by string |
| **DB column** | Search the column name across `db/migration/**`, entity `@Column` annotations, and any native/JPQL query strings |
| **Config key** | Search across `application*.yml`, `application*.properties`, `.env*`, Helm values, CI configs, Dockerfiles |
| **Endpoint path** | Search the literal path across controllers, frontend API modules, OpenAPI specs, and e2e specs |
| **Enum constant** | Search the constant name, plus its string form — enums frequently round-trip through JSON/DB as strings |
| **Event / message type** | Search the type name **and** the topic/queue string; note that consumers may live outside this repo (§4) |

## Disambiguating a Generic Name

If a target is named `execute`, `handle`, `get`, `process`, `Item`, `Data`, `Service` and the count exceeds ~100, **do not read the hits.** Re-scope instead, in this order:

1. Qualify by call shape: `\.execute\(` rather than `execute`
2. Qualify by declaring type: `OrderProcessor` first, then `execute` within only those files
3. Qualify by import path: find importers of the module, then search within that file set
4. Restrict by directory when the symbol is clearly module-local

If it is still ambiguous after all four, that ambiguity is itself reportable: a symbol whose dependents cannot be identified by search is a symbol that should not be edited in place (`DO-NOT-EDIT-IN-PLACE`).

## Non-Code Consumers — Always Check These

A dependent living in YAML breaks exactly as hard as one living in Java, and there's no compiler for either of these:

```bash
rg -c "orderTotal" --glob '*.yml' --glob '*.yaml' --glob '*.json' \
                   --glob '*.proto' --glob '*.graphql' --glob '*.sql' --glob '*.wsdl'
```

## When Git History Is Cheaper Than Search

For "was this always like this / who introduced this coupling," `git log -S'symbolName' --oneline -- <path>` answers in a few lines what reading files would cost hundreds. Use it sparingly and only when the *history* is the question — it is not a substitute for the dependent search.
