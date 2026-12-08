---
name: database-first-performance
description: Optimize backend applications by leveraging MySQL and PostgreSQL rather than unnecessary application-layer processing. Use when designing or reviewing database-backed features, refactoring Laravel/Eloquent or other ORMs, improving SQL performance, reducing memory and query counts, or deciding between generated columns, accessors, constraints, indexes, views, triggers, and application logic.
user-invocable: true
---

# Database-first performance

Prefer set-based database operations and declarative data integrity over repetitive application code. Optimize end-to-end latency, throughput, memory, and correctness, not merely PHP line count. Keep business workflows, external side effects, authorization, and presentation in the application.

## Workflow

1. Inspect the actual database engine, version, schema, indexes, migrations, ORM configuration, queries, data volume, and read/write pattern. Do not assume MySQL and PostgreSQL have identical capabilities; do not treat MariaDB as MySQL.
2. Identify unnecessary row transfer, model hydration, N+1 queries, repeated calculations, per-row writes, application-side filtering/aggregation, and concurrency races. Preserve existing semantics, including nulls, collation, precision, time zones, tenant isolation, soft deletes, and model events.
3. Prefer the simplest correct database-native solution. Use the ORM's query builder where expressive; use parameterized SQL and explicit migrations for engine-specific features. Consult [engine-specific patterns](references/engines.md) when choosing features or writing migrations, and [MySQL mechanics](references/mysql.md) or [PostgreSQL mechanics](references/postgres.md) for locking, indexing, vacuum/bloat, and planner behavior that changes whether a change actually helps.
4. Use representative baseline measurements if available: query count, execution plans, response time, rows returned, application memory, write overhead, and database load. Do not invent benchmark results or promise speedups. Avoid running expensive queries or write-executing plans on production without authorization.
5. Implement scoped changes, migrations and rollback strategy when code changes are requested. Check existing data before adding constraints, estimate locks/table rewrites and index-build cost, and use safe deployment techniques appropriate to the engine/version. Never silently discard invalid records. Adding NOT NULL or UNIQUE to a populated table is rarely safe in one step: add nullable, deploy code tolerant of both states, backfill in a bounded/restartable job outside the migration, then add the constraint once backfilled.
6. Test result equivalence and edge cases on the actual target engine, including concurrency where relevant. Keep tests small and focused on application behavior and data contracts, not framework internals or arbitrary load sizes. Use isolated test databases for parallel tests.
7. Report what moved to the database, why, expected trade-offs, evidence of improvement, and any unverified assumptions. If implementation is not authorized, provide the proposed changes instead.

## Responsibilities

Treat the database as a data processing engine, not storage. Keep the application as the orchestration layer.

| Database | Application |
|---|---|
| Integrity, constraints, transactional consistency | Business workflows and domain decisions |
| Computed columns and data transformation | Authentication and authorization |
| Filtering, sorting, aggregation, ranking | API endpoints and presentation |
| Set-based and bulk operations | External integrations and notifications |
| Precomputed analytical reads | Jobs, queues, and scheduling |
| Concurrency primitives (locks, isolation) | Request validation and user-facing errors |

## Impact order

Moving logic to the database helps when it eliminates work, not when it merely relocates it. When effort is limited, address in roughly this order:

1. Missing or unsuitable indexes, and N+1 query elimination.
2. Set-based writes and SQL aggregation replacing per-row loops and collection processing.
3. Precomputed analytics (materialized view or maintained summary table) for repeated expensive reads.
4. Window functions, native search, and upserts replacing hand-rolled PHP equivalents.
5. Generated columns and expression/partial indexes for repeated same-row calculations.
6. Constraints and cascades — primarily correctness, with modest performance benefit.
7. Views and database functions — reuse and encapsulation, not automatic speed.

## Preferred replacements

| Application pattern | Database-first alternative |
|---|---|
| Calculated accessor over stable same-row fields | Generated stored column if frequently read/filter/sort; virtual generated column or SQL expression when better |
| Normalization mutator | Generated normalized key, expression index, constraint, or narrowly scoped trigger |
| Model defaults and identifier generation | DEFAULT, identity/auto-increment, sequences where supported |
| Integrity validation alone | NOT NULL, CHECK, UNIQUE, foreign key, appropriate native types |
| Deletion loops | Foreign key cascade when relationship semantics permit |
| Per-row save/update/delete | Set-based UPDATE/DELETE, bulk INSERT, atomic upsert |
| Fetch then check/write | Atomic conditional write, unique constraint and upsert, transactions |
| Collection filter/sort/deduplicate | WHERE, ORDER BY, DISTINCT |
| Collection count/sum/group | COUNT, SUM, GROUP BY, HAVING, conditional aggregates |
| Repeated correlated queries or N+1 | JOIN, EXISTS, eager loading, aggregate subqueries |
| PHP ranking, latest-per-group, running totals | Window functions, appropriate deterministic ordering |
| Repeated complicated read queries | Views for reuse; not automatic performance improvement |
| Expensive repeated dashboard calculations | Materialized view (PostgreSQL) or maintained summary table (both engines) |
| Offset pagination at high offsets | Keyset/cursor pagination with stable unique ordering |
| String search loops | Engine-native full-text or suitable indexed search |
| JSON extraction and filtering | Native JSON functions/operators and suitable indexes |
| Manual date arithmetic or bucketing | SQL date functions with explicit timezone semantics |
| Application-side lock/check | Atomic SQL, row locks, isolation, advisory locks when justified |
| Large table scans | Suitable composite/covering/partial/expression indexes where supported; partition only when pruning or maintenance benefits |
| Reusable calculation logic duplicated across callers | Database function when every writer/reader needs it; keep it deterministic and side-effect free |
| Audit or change tracking via ORM only | Transactional audit/outbox table or narrowly scoped trigger when all writers require coverage |

## Decision rules

- Prioritize eliminating N+1 queries, transferring fewer rows/columns, set-based operations, effective indexes, and avoiding repeated expensive calculations.
- Use stored generated columns only for deterministic same-row expressions supported by the target engine. Consider virtual columns, expression indexes, or ordinary query expressions when storage or write overhead outweighs benefits. Do not store time-dependent values such as current age or active subscription status as generated columns.
- Use constraints as the final source of integrity; retain request validation for helpful errors. Use unique constraints for race-safe uniqueness.
- Avoid `NOT IN (subquery)` when the subquery can produce a NULL: it silently returns zero rows on both engines. Use `NOT EXISTS` or an anti-join instead.
- A row lock (`lockForUpdate`/`SELECT ... FOR UPDATE`) only holds while a transaction is open around it; outside a transaction it releases immediately and protects nothing.
- Avoid loading whole tables with ORM collections. Select only needed columns and stream/chunk large result sets when data must be processed by application code.
- Prefer native SQL and declarative constraints to triggers/procedures. Introduce triggers or stored routines only for clear cross-writer integrity or atomic data work. Document hidden side effects and transaction behavior. Never send emails, call external APIs, or orchestrate external workflows from a trigger.
- Treat views as reusable query definitions; materialization trades freshness, storage, and refresh work for read speed. Make freshness requirements explicit.
- Evaluate index selectivity, query predicates/order, data distribution, and write amplification; do not indiscriminately add indexes or partition every large table.
- Keep tenant/user authorization and business decisions explicit; database isolation may provide defense in depth but does not automatically replace application authorization.
- Do not make wholesale architecture changes solely to reduce PHP code. Database CPU and locks are shared resources; measure total cost.

## Laravel-specific guidance

See [Laravel before/after examples](references/laravel.md) for the concrete replacements.

- Prefer query builder/SQL operations before introducing custom PHP loops; consider withCount/withSum, exists, select, joins, eager loading, upsert, cursorPaginate, lazyById, and chunkById as appropriate.
- Use migrations for database-level definitions, including generated columns (storedAs/virtualAs when supported), constraints and indexes; use explicit engine-specific SQL where the schema builder is insufficient.
- Treat generated attributes as read-only in application writes; re-fetch when database-generated values are needed after save.
- Preserve behavior when replacing per-model writes: bulk updates/deletes/upserts and database cascades do not dispatch individual Eloquent model events. Explicitly account for observers, casts, timestamps, soft deletes, audit trails, and domain events.
- Use parameter binding for values and allowlists for dynamic identifiers/sort directions. Avoid interpolating user input into SQL.
- Keep migrations and tests compatible with the actual supported engine(s), not SQLite approximations of engine-specific behavior.
- Enable `Model::preventLazyLoading()` outside production so N+1 access surfaces as an exception during development instead of as a production incident.
