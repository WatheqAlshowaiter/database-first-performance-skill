# PostgreSQL mechanics

Illustrative facts to apply against the actual engine version in use. Verify against current PostgreSQL documentation before relying on a specific version boundary in production.

## MVCC, HOT updates, and bloat

- Every `UPDATE` writes a new tuple version and marks the old one dead; by default it also writes a new entry into *every* index on the table, not only indexes on the changed columns. This is the concrete mechanism behind "a stored generated column or an extra index raises write cost" — it is not merely a storage trade-off.
- A Heap-Only Tuple (HOT) update is the exception: if no indexed column's value changes and the new version fits on the same heap page, Postgres skips index maintenance entirely. Measure HOT effectiveness with `n_tup_hot_upd / n_tup_upd` from `pg_stat_user_tables`; aim for well above 90% on frequently updated tables. Levers: lower `fillfactor` (e.g. 70–80, default 100) on write-heavy tables to leave room for same-page updates, and avoid indexing columns that change on nearly every write (`status`, `updated_at`) unless a query genuinely depends on filtering by them.
- A stored generated column that is frequently updated is recomputed and rewritten on every row version; if it is also indexed, it disqualifies HOT updates on that table. Prefer a virtual/computed expression or a plain query-time expression unless the storage/index benefit clearly outweighs the write cost.
- Dead tuples are not free to skip: sequential scans still read past them, and index scans still perform a heap lookup to discover a row is dead. A bloated table gets slower to scan even when the query plan looks correct.
- A single long-running or `idle in transaction` connection blocks `VACUUM` from reclaiming dead tuples across the *entire database*, not just the tables it touched — causing bloat, cache pollution and slower scans everywhere. This is the direct risk of holding a Laravel `DB::transaction()` open around a slow HTTP call or a large PHP loop. Set `idle_in_transaction_session_timeout` (e.g. 30s–5min) and never disable autovacuum.
- Transaction ID (XID) wraparound: XIDs are 32-bit and compared modulo 2^32, so unfrozen rows beyond roughly 2 billion transactions old become invisible to every query — indistinguishable from data loss — and Postgres forces an emergency shutdown before reaching that point. Recovery requires single-user-mode `VACUUM` and can take hours on a large database. Alert well before the limit: watch `age(datfrozenxid)` and treat 40–50% of the wraparound threshold as urgent.
- `VACUUM` reclaims dead heap tuples but does not compact already-bloated index pages; only `REINDEX` or `pg_repack` do. Use `REINDEX CONCURRENTLY` (PostgreSQL 12+) for index-only bloat, or `pg_repack` for table-plus-index bloat (it needs a primary key and roughly 2x free disk space). `VACUUM FULL` takes an exclusive table lock and is a last resort; plain `VACUUM` only takes `ShareUpdateExclusive`. Check `pgstatindex('idx').avg_leaf_density` via the `pgstattuple` extension — below roughly 70% indicates significant index bloat.

## Partitioning

- A partitioned table's partition key columns must be part of the primary key and every unique constraint; a global unique constraint on a non-partition-key column is not supported. This is the most common reason a proposed partitioning plan turns out to be impossible (e.g. a `users.email` unique constraint on a table partitioned by signup date).
- Partitioning mainly pays off for maintenance (vacuum, index rebuilds) and retention, not raw query speed; pruning only helps when the query actually filters on the partition key.
- `ALTER TABLE ... DETACH PARTITION ... CONCURRENTLY` (PostgreSQL 14+) avoids the `ACCESS EXCLUSIVE` lock on the parent that a plain `DETACH` takes. Dropping an old partition for retention avoids the bloat and vacuum overhead a bulk `DELETE` would create — create future partitions ahead of time, since inserts with no matching partition fail.

## Indexing

- Postgres, unlike MySQL/InnoDB, does not automatically create an index on a foreign key column — add one explicitly when the relationship is queried or deleted from in that direction.
- Index type selection: GIN for arrays, JSONB containment, and full-text search; GiST for geometric types, range types, and nearest-neighbor queries; BRIN only for large append-only data where physical row order correlates with the indexed column (time-series, event logs) — BRIN is actively harmful when that correlation doesn't hold.
- Composite index column order: equality-filtered columns first, then range/sort columns. An index on `(a, b)` serves lookups on `a` alone and on `a AND b` together, but cannot serve a lookup on `b` alone.
- A partial index trades applicability for size — it only serves queries whose predicate is implied by the index's own `WHERE` clause. Use it when the full index would be large and most rows are irrelevant to the queries that matter, not reflexively on every optional column.
- Treat `pg_stat_user_indexes.idx_scan = 0` as "unused" only after checking the stats collection window (`pg_stat_reset` time or server uptime via `pg_postmaster_start_time`) — a recently restarted server makes every index look unused. Exclude unique-constraint-backing indexes from the check regardless of scan count, since they enforce correctness, not just performance.
- A `CREATE INDEX CONCURRENTLY` that fails partway leaves an `INVALID` index behind: still maintained on every write, never used for reads. `CREATE INDEX CONCURRENTLY IF NOT EXISTS` will silently succeed against this invalid index without fixing it. Check `pg_index.indisvalid` and drop the invalid index before retrying.
- Two indexes that look like duplicates may differ in operator class, collation, partial predicate, or column order and serve different queries — confirm before dropping either.
- As a rough heuristic, fewer than 5 indexes on a table is unremarkable, 5–10 warrants a check for unused or overlapping ones, and more than 10 warrants an explicit audit of write-path cost versus the queries each index actually serves.

## Planner, statistics, and memory

- When the planner's row estimate and the actual row count diverge sharply (visible by comparing `EXPLAIN ANALYZE`'s `rows=N` estimate to its `actual rows=`), and the columns involved are correlated, fix it with `CREATE STATISTICS ... (dependencies, ndistinct, mcv) ON (col_a, col_b) FROM table` followed by `ANALYZE`. For a single skewed column, raise its histogram target: `ALTER TABLE t ALTER COLUMN c SET STATISTICS 500` (default 100, max 10000).
- Default planner cost settings assume spinning disk: `random_page_cost = 4.0`. On SSD-backed storage this makes the planner undervalue index scans; `random_page_cost = 1.1` is a common corrected value. `effective_cache_size` (roughly 50–75% of available RAM) is a planner hint about expected OS cache size, not a memory allocation — it costs nothing to set generously.
- `work_mem` applies per sort/hash *operation*, not per query or per connection — a plan with two sorts and a hash join, run with parallel workers, can multiply far past the configured value and exhaust memory. Hash operations get `hash_mem_multiplier * work_mem` (default multiplier 2.0). Confirm a query actually spills to disk before raising the setting: look for `temp_blks_written > 0` in `pg_stat_statements`, or enable `log_temp_files = 0` to log every spill. Prefer a per-session `SET LOCAL work_mem = ...` over a global increase.
- `maintenance_work_mem` governs `CREATE INDEX`, `VACUUM`, and `ALTER TABLE ... ADD FOREIGN KEY` — raising it (commonly 1–2 GB for a one-off index build) speeds these up with few processes affected. Set `autovacuum_work_mem` separately to avoid `autovacuum_max_workers * maintenance_work_mem` spiking memory use.

## TOAST

- A row exceeding roughly 2 KB triggers TOAST: oversized column values are compressed and/or moved out-of-line into a side `pg_toast.pg_toast_<oid>` table. `SELECT *` forces every large TOASTed column to be fetched and decompressed even when unused by the caller — the concrete cost behind "select only needed columns." TOAST tables bloat and need vacuuming like any other table. For large, rarely-read columns, consider moving them to a dedicated side table instead of relying on TOAST implicitly.

## Measurement

- `pg_stat_statements` (`shared_preload_libraries = 'pg_stat_statements'`, then `CREATE EXTENSION pg_stat_statements`) is the primary tool for the "representative baseline measurements" the workflow calls for: `calls`, `mean_exec_time`, and a per-query cache-hit ratio via `shared_blks_hit / (shared_blks_hit + shared_blks_read)`. Reasonable `log_min_duration_statement` starting points: 1–3s for OLTP, 30–60s for analytics, 100–500ms in development.
- Per-table health check: compare `seq_scan` to `idx_scan` in `pg_stat_user_tables` to see whether an expected index is actually being used, and check `n_dead_tup` alongside `last_autovacuum` (null means autovacuum has never run on that table) to catch bloat before it shows up as a slow query.

## Constraints and concurrency primitives

- `EXCLUDE USING GIST (room_id WITH =, booked_during WITH &&)` declaratively prevents overlapping ranges (e.g. double-booking) at the database level, with no application-level check-then-insert race and no equivalent construct in MySQL.
- UUIDv4 primary keys insert at random positions in the index, causing fragmentation, and are twice the size of a `BIGINT` (16 bytes vs 8), which also slows joins. Prefer `BIGINT GENERATED ALWAYS AS IDENTITY` when a UUID isn't required for external-facing or cross-system identity reasons; when a UUID genuinely is required, a time-ordered variant (UUIDv7) avoids the random-insertion cost that UUIDv4 has.
