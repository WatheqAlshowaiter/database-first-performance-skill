# MySQL and PostgreSQL patterns

Check target versions and official documentation before relying on version-specific DDL, optimizer behavior, or features. Examples use illustrative tables and must be adapted to the existing schema.

| Capability | PostgreSQL | MySQL (modern InnoDB) |
|---|---|---|
| Stored generated columns | GENERATED ALWAYS AS (...) STORED | GENERATED ALWAYS AS (...) STORED |
| Virtual generated columns | Version dependent (PostgreSQL 18+) | VIRTUAL |
| Identifier generation | Identity / sequences | AUTO_INCREMENT |
| Upsert | INSERT ... ON CONFLICT | INSERT ... ON DUPLICATE KEY UPDATE |
| Conditional unique index | Partial unique index | Generated nullable key + unique index where equivalent |
| Expression index | Index on expression | Functional key parts or indexed generated columns |
| Covering index | INCLUDE where appropriate | Composite index containing required columns |
| Materialized view | Native, explicit refresh | No native materialized view; summary table with explicit refresh/maintenance |
| Full-text search | tsvector/tsquery, usually GIN index | FULLTEXT and MATCH ... AGAINST |
| Fuzzy string search | pg_trgm extension | Collation/search design or external search where necessary |
| JSON | JSONB operators, GIN/expression indexes | JSON functions, generated/functional indexes; version-dependent multi-valued indexes |
| Row-level security | Native RLS policies | No equivalent native general-purpose RLS; enforce application access and carefully designed privileges/views |
| Latest row per group | DISTINCT ON or ROW_NUMBER | ROW_NUMBER in supported versions |
| Advisory locks | pg_advisory_xact_lock or session locks | GET_LOCK (connection-scoped; release explicitly) |
| Date bucketing | date_trunc | DATE_FORMAT or suitable date expression |
| Execution plan | EXPLAIN (ANALYZE, BUFFERS) | EXPLAIN, EXPLAIN ANALYZE on supported statements/versions |

## Generated columns

Both engines support this illustrative stored column:

```sql
ALTER TABLE order_items
ADD COLUMN total_price DECIMAL(14,2)
GENERATED ALWAYS AS (price * quantity) STORED;
```

Choose precision and rounding deliberately. Add an index only if actual filters/order benefit. PostgreSQL requires immutable generation expressions; MySQL also restricts functions and expressions. Cross-row totals, lookups, current timestamps, and external state generally need a different design.

## Expression and partial indexes

PostgreSQL:
```sql
CREATE INDEX documents_ref_norm_idx
ON documents (upper(trim(reference_code)));
CREATE UNIQUE INDEX users_active_email_unique
ON users (lower(email)) WHERE deleted_at IS NULL;
```

MySQL alternative (verify collation, email length, and existing duplicates):
```sql
ALTER TABLE users
ADD COLUMN active_email VARCHAR(255)
GENERATED ALWAYS AS (
  CASE WHEN deleted_at IS NULL THEN LOWER(email) ELSE NULL END
) STORED,
ADD UNIQUE INDEX users_active_email_unique (active_email);
```

MySQL unique indexes permit multiple NULL values. Match normalization, collation and null semantics to the application contract. For case-insensitive uniqueness, an appropriate collation may eliminate the need for normalization entirely.

## Atomic writes and aggregations

Use atomic conditional updates rather than read-modify-write:
```sql
UPDATE inventory SET quantity = quantity - 1
WHERE id = ? AND quantity > 0;
```
Check affected rows and enforce nonnegative quantity with an enforced CHECK constraint. MySQL CHECK enforcement requires a suitable version (8.0.16+). Parameter marker syntax varies by driver.

Use an actual unique key for upserts. PostgreSQL can specify the conflict target; MySQL responds to conflicts on applicable unique keys, so inspect all unique constraints and avoid ambiguous conflict behavior. Laravel's MySQL upsert uses the table's primary/unique indexes to identify conflicts.

Use a deterministic tie-breaker for rankings:
```sql
SELECT *, ROW_NUMBER() OVER (
  PARTITION BY account_id ORDER BY recorded_at DESC, id DESC
) AS rn
FROM readings;
```

## Precomputed analytics

For PostgreSQL, create a materialized view from the aggregation and index its lookup keys. Schedule REFRESH MATERIALIZED VIEW based on freshness needs. Concurrent refresh has prerequisites, including a qualifying unique index. For MySQL, maintain a summary table by an explicit job, transactional maintenance, or staging-table swap only if safe for dependencies and locking. Ensure retries are idempotent and readers never see an unintended empty or partial dataset.

## Measurement and rollout

Inspect plans, index usage, cardinality estimates, actual rows, sorts, temporary work, and execution time. PostgreSQL EXPLAIN ANALYZE executes the statement; MySQL EXPLAIN ANALYZE likewise executes supported statements. Use plain EXPLAIN or a safe test environment first. Account for database cache and concurrent load; compare like-for-like. Check DDL lock and rewrite behavior per engine/version; PostgreSQL concurrent index creation has transaction restrictions, and MySQL online DDL capabilities depend on the operation and version. Do not assume adding a stored column is a cheap migration.
