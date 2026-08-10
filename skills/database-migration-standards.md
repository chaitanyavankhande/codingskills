---
name: database-migration-standards
description: Use when writing or reviewing database schema migrations — Flyway/Liquibase migration files, JPA entity/schema alignment, migration naming, rollback safety, zero-downtime patterns. Trigger whenever the user adds/modifies a database table, column, index, or writes a migration script.
---

# Database Migration Standards (Flyway / Liquibase + JPA)

## 1. Tooling

Flyway (plain versioned SQL, simpler mental model) or Liquibase (XML/YAML/SQL changesets, built-in rollback tracking) — pick one per project and stay consistent. Examples below use Flyway's convention; the principles apply equally to Liquibase.

**Never use `hibernate.ddl-auto=update` (or `create`) against any real environment.** It's acceptable only for quick local prototyping — every actual schema change ships as an explicit, reviewed migration file. Auto-DDL and migration tooling fighting over schema ownership is a recurring source of production incidents.

## 2. File Naming & Versioning

```
V1__create_users_table.sql
V2__add_email_index_to_users.sql
V3__create_orders_table.sql
V4__add_status_column_to_orders.sql
```

- Sequential version numbers, descriptive snake_case name after the double underscore.
- **Never edit an already-applied/merged migration.** Once a migration has run anywhere (including another developer's local DB or CI), it's immutable — fix forward with a new migration, don't rewrite history.

## 3. Zero-Downtime Pattern (Expand–Contract)

Renaming or removing a column while the application is deployed across multiple instances (old + new code running simultaneously during rollout) needs multiple migration steps, not one:

```sql
-- ❌ Single-step rename — breaks any instance still running old code
-- expecting the old column name during a rolling deploy
ALTER TABLE users RENAME COLUMN username TO user_name;
```

```sql
-- ✅ Step 1 (this deploy): add the new column, keep the old one
ALTER TABLE users ADD COLUMN user_name VARCHAR(255);

-- Application code (this deploy): write to both columns, read from old one

-- ✅ Step 2 (next deploy): backfill, then switch reads to new column
UPDATE users SET user_name = username WHERE user_name IS NULL;

-- Application code (this deploy): read from new column, stop writing to old one

-- ✅ Step 3 (deploy after that, once old code is fully rolled off): drop the old column
ALTER TABLE users DROP COLUMN username;
```

Same principle applies to dropping a column or table, and to changing a column's type — expand (add new), migrate application code, contract (remove old), each as a separate deploy.

## 4. Nullable-First for New Required Columns

```sql
-- ❌ Fails immediately on any existing row, and locks the table while it does
ALTER TABLE orders ADD COLUMN priority VARCHAR(20) NOT NULL;

-- ✅ Add nullable, backfill, then add the constraint in a later migration
ALTER TABLE orders ADD COLUMN priority VARCHAR(20);
UPDATE orders SET priority = 'NORMAL' WHERE priority IS NULL;
ALTER TABLE orders ALTER COLUMN priority SET NOT NULL;
```

For large tables, the backfill `UPDATE` itself should be batched (e.g. update in chunks of a few thousand rows) rather than one massive statement locking the table for the full duration.

## 5. Indexes

- Every foreign key column gets an index — Postgres/MySQL don't create one automatically for FK columns the way primary keys do.
- On large existing tables, create indexes without locking writes: Postgres `CREATE INDEX CONCURRENTLY`, MySQL `ALGORITHM=INPLACE, LOCK=NONE` where supported.
- Don't over-index — every index has a write-time cost. Add indexes for known query patterns, not speculatively for every column.

For query performance beyond indexing (N+1 queries, unbounded result sets), see `/skills/performance-standards.md` §2.

## 6. Rollback Strategy

Flyway doesn't auto-rollback by default. Plan for **fix-forward**, not automatic reversal:
- Before merging a migration, know what the compensating migration would look like if it needs reverting.
- For genuinely risky migrations (large table rewrite, irreversible data transformation), test against a realistic data volume/copy first — not just an empty local dev DB.
- Destructive operations (`DROP COLUMN`, `DROP TABLE`, `TRUNCATE`) require an explicit grace period after the corresponding application code stops using that column/table — never drop in the same deploy that stops using it.

## 7. Data Migrations vs Schema Migrations

Keep them as separate, clearly-named migration files even when related — a schema change and a large data backfill have different risk profiles and different rollback considerations. Don't bury a multi-minute data backfill inside what looks like a routine `ALTER TABLE` migration.

## 8. JPA Entity ↔ Schema Alignment

- The migration is the source of truth for schema; the JPA entity must match it, not the other way around.
- Review new/changed `@Entity` classes against the migration in the same PR — a mismatched column name/type/nullability between entity and schema fails at runtime, not compile time.
- `@Column(nullable = false)` on the entity should correspond to an actual `NOT NULL` constraint in the migration — don't let the two drift, each enforcing something different.

## 9. Testing Migrations

Migrations should run against a real database engine, not an in-memory substitute — this is exactly what Testcontainers integration tests are for (`/skills/backend-integration-testing.md` §3). A migration that only ever ran against H2 and never against real Postgres is untested for the engine it will actually run on in production.

## 10. Agent Execution Scope

Every rule above (§1–9) is a prose instruction to whichever agent or developer is writing the migration — nothing stops it from being followed inconsistently across a long session. Where the coding tool in use supports it, scope down *who's allowed to write migrations* rather than relying solely on the main session remembering these rules unsupervised:

```markdown
---
name: db-migrator
description: Use when a schema change is needed. Adds a new Flyway/Liquibase file following /skills/database-migration-standards.md, never edits an existing one, runs the migration against a Testcontainers-backed test DB, runs tests.
tools: Read, Grep, Glob, Edit, Write, Bash
model: sonnet
---
You are a careful database migrator. Follow /skills/database-migration-standards.md exactly:
1. Inspect the migration directory to find the latest version number.
2. Create a new, correctly-named migration file — never modify an existing one (§2).
3. Apply zero-downtime patterns for anything not purely additive (§3, §4).
4. Run the migration against a real database engine and run the test suite (§9).
5. Summarize the change with rollback notes (§6) for the human reviewer.
```

(Claude Code's `.claude/agents/db-migrator.md` shown above as a concrete example — the same idea of a narrowly-scoped, restricted-permission execution path applies to any tool that supports it, e.g. a dedicated Cursor rule scoped to `db/migrations/**` or a separate CI job that's the only thing with write access to the migration directory.) This is the same least-privilege principle as `/skills/architecture-security-review.md` §3a applied to *what code changes are allowed to happen*, not just *what data can be read* — a risky class of change gets a narrower, more supervised execution path instead of blanket trust in the main session.
