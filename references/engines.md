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
| Auto-index on foreign key | No (add explicitly) | Yes (InnoDB) |
| Overlap/exclusion constraint | EXCLUDE USING GIST | No equivalent; application check |
| Recursive query | WITH RECURSIVE | WITH RECURSIVE |
| Conditional aggregate syntax | FILTER (WHERE ...) or CASE | CASE/SUM only |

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

Refresh materialized views from a scheduled job, not a trigger — `REFRESH MATERIALIZED VIEW CONCURRENTLY` cannot run inside the transaction that triggered it, and a trigger-driven refresh serializes every write against the view's refresh time.

## Recursive queries and hierarchies

Both engines support `WITH RECURSIVE` for hierarchies and graph traversal (org charts, category trees, bill-of-materials explosion) — this replaces a PHP loop issuing one query per level, which is exactly the N+1 pattern this skill targets elsewhere.

```sql
WITH RECURSIVE category_tree AS (
  SELECT id, parent_id, name, 1 AS depth FROM categories WHERE parent_id IS NULL
  UNION ALL
  SELECT c.id, c.parent_id, c.name, t.depth + 1
  FROM categories c JOIN category_tree t ON c.parent_id = t.id
)
SELECT * FROM category_tree;
```

Cycle protection is mandatory for arbitrary graphs: PostgreSQL can track a visited-path array (`WHERE NOT c.id = ANY(t.path)`); MySQL lacks arrays, so track a delimited path string or cap recursion depth. MySQL additionally bounds recursion via `cte_max_recursion_depth`.

PostgreSQL 12+ no longer always materializes a non-recursive CTE referenced once with no side effects — the planner may inline it like a subquery. Force one behavior or the other with `WITH cte AS MATERIALIZED (...)` or `AS NOT MATERIALIZED (...)` when it matters. Before PostgreSQL 12, every CTE was an optimization fence (always materialized). MySQL has no equivalent materialization hint.

## LATERAL joins for top-N-per-group

`CROSS JOIN LATERAL` (PostgreSQL; supported in modern MySQL 8.0 releases — verify against the target version) lets the inner query reference columns from the outer row, which is cheaper than a window function over the whole table when the outer side is small and an index serves the inner `ORDER BY ... LIMIT n`:

```sql
SELECT c.id, r.order_date, r.total
FROM customers c
CROSS JOIN LATERAL (
  SELECT order_date, total FROM orders o
  WHERE o.customer_id = c.id ORDER BY order_date DESC LIMIT 3
) r;
```

This also generalizes naturally to "top N per group" where `ROW_NUMBER()` would require an extra filtering layer.

## Window function pitfalls

The default frame when `ORDER BY` is present is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` — so `LAST_VALUE(x) OVER (ORDER BY d)` returns the *current* row, not the true last value, and rows with tied ordering values are lumped together. State the frame explicitly: `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` for `LAST_VALUE`, or `ROWS UNBOUNDED PRECEDING` for a running total with a deterministic tie-breaker in `ORDER BY`.

`RANGE BETWEEN INTERVAL '7 days' PRECEDING AND CURRENT ROW` (a time-based frame) is PostgreSQL-only; MySQL 8 supports numeric `RANGE` and row-count `ROWS` frames but not interval-based ranges. A rolling N-day average over sparse dates in MySQL needs a generated date spine rather than a RANGE frame.

`LAG`/`LEAD` (both engines, MySQL 8.0+) replace PHP "compare to the previous row" loops directly: `total - LAG(total) OVER (ORDER BY d)` for day-over-day change, `LAG(value, 12)` for year-over-year, or `LAG(event_at) OVER (PARTITION BY user_id ORDER BY event_at)` compared against a threshold for session/gap detection.

Time-series gap filling needs a generated date spine, not a PHP backfill loop: PostgreSQL has `generate_series('2024-01-01'::date, '2024-12-31'::date, '1 day')` to `LEFT JOIN` against; MySQL has no `generate_series` and needs a recursive CTE or a persisted calendar table instead.

## Conditional aggregates

PostgreSQL supports `COUNT(*) FILTER (WHERE status = 'paid')`. MySQL has no `FILTER` clause — use `COUNT(CASE WHEN status = 'paid' THEN 1 END)` or `SUM(status = 'paid')`. The `CASE`/`SUM` form works on both engines; prefer it when the query must stay portable.

## NULL-sensitive predicates

`NOT IN (subquery)` returns zero rows for every input if the subquery produces even one `NULL`, on both engines — a correctness bug that stays silent until a NULL appears in production data. Use `NOT EXISTS` or an anti-join (`LEFT JOIN ... WHERE b.id IS NULL`) instead.

## Measurement and rollout

Inspect plans, index usage, cardinality estimates, actual rows, sorts, temporary work, and execution time. PostgreSQL EXPLAIN ANALYZE executes the statement; MySQL EXPLAIN ANALYZE likewise executes supported statements. Use plain EXPLAIN or a safe test environment first. Account for database cache and concurrent load; compare like-for-like. Check DDL lock and rewrite behavior per engine/version; PostgreSQL concurrent index creation has transaction restrictions, and MySQL online DDL capabilities depend on the operation and version. Do not assume adding a stored column is a cheap migration.
