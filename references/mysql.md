# MySQL/InnoDB mechanics

Illustrative facts to apply against the actual engine version in use. Verify against current MySQL documentation before relying on a specific version boundary in production.

## Indexing

- In a composite index `(a, b, c)`, a range predicate on `b` (`>`, `<`, `BETWEEN`, `LIKE 'pre%'`, a large `IN`) stops `c` from being used to filter further rows — though `c` can still serve a covering read or a matching `ORDER BY`. Design composite indexes with equality columns first, range/sort columns last.
- An index on `(status ASC, created_at ASC)` serves ascending order and, via a reverse scan, full descending order — but not mixed `ASC, DESC`. MySQL 8.0+ supports true descending index parts: `INDEX (status ASC, created_at DESC)`.
- Functional/expression indexes (MySQL 8.0.13+) are a direct alternative to a generated column purely for indexing: `CREATE INDEX idx ON users ((UPPER(name)))`. Prefer this over a generated column when the expression is only needed for the index, not for reading the value back.
- Multi-valued JSON indexes (MySQL 8.0.17+): `ALTER TABLE t ADD INDEX idx_tags ((CAST(tags AS CHAR(50) ARRAY)))`, queried with `WHERE 'x' MEMBER OF (tags)`.
- Invisible indexes (8.0+) let you test the read-side impact of removing an index without dropping it: `ALTER TABLE t ALTER INDEX i INVISIBLE`. Writes still maintain it, so this tests read impact only, not write savings.
- `key_len` in `EXPLAIN` shows how much of a composite index a query actually uses — the most direct way to confirm an index is serving the predicates intended. Typical byte costs: TINYINT 1, INT 4, BIGINT 8, DATE 3, DATETIME 5; `VARCHAR(N)` in utf8mb4 is `N*4+1` bytes (`+2` once `N*4 > 255`); add 1 byte per nullable column.
- InnoDB index key length limit depends on row format: DYNAMIC/COMPRESSED allow up to 3072 bytes; REDUNDANT/COMPACT allow only 767 bytes. `VARCHAR(255)` in utf8mb4 can be up to 1020 bytes — indexable on DYNAMIC, but can fail to create on COMPACT/REDUNDANT tables, including ones converted from utf8mb3.
- Identify unused indexes from `performance_schema.table_io_waits_summary_by_index_usage` (`COUNT_READ = 0`) or MySQL's `sys.schema_redundant_indexes` view. Counters reset on restart — require a full business cycle of uptime before trusting "unused" and dropping. An index with writes but no reads may still be enforcing a UNIQUE constraint; check before dropping.
- Partitioned InnoDB tables cannot participate in foreign keys in either direction (neither as parent nor child), and every column in the partitioning expression must appear in every UNIQUE key and the primary key.

## Locking

- A `SELECT ... FOR UPDATE` on a non-existent row (e.g. `WHERE id = 999` with no match) still takes a gap lock under REPEATABLE READ, blocking concurrent inserts into that gap. A unique-index equality lookup on an existing row locks only the record, not the surrounding gap.
- An `UPDATE`/`DELETE` with an unindexed `WHERE` clause locks every row InnoDB examines while scanning — effectively the whole table under REPEATABLE READ. This is not lock escalation (InnoDB never escalates row locks to table locks); it is simply per-row locking applied to every row scanned. A set-based `UPDATE`/`DELETE` without a supporting index can hold far more locks than the row-by-row loop it replaced.
- `INSERT ... ON DUPLICATE KEY UPDATE` takes an exclusive next-key lock on the matched index entry; concurrent upserts on adjacent key values are a common source of gap-lock deadlocks.
- READ COMMITTED does not eliminate all gap locks — gap locks for foreign-key checks and duplicate-key checks remain. Switching isolation level globally to avoid locking can silently break check-then-insert patterns elsewhere; prefer fixing the specific query.

## Online DDL

- Always specify `ALGORITHM=` and `LOCK=` explicitly on an `ALTER TABLE` so an unsupported combination fails immediately instead of silently falling back to `ALGORITHM=COPY`, which rewrites the table and blocks writes for the duration.
- `INSTANT` support (MySQL 8.0+): adding a column at the end of the table — 8.0.12+; adding a column at any position, or dropping a column — 8.0.29+; renaming a column — 8.0.28+. Adding/dropping an index, changing a column type, or extending a `VARCHAR` length are not `INSTANT` and take `INPLACE` or `COPY` depending on the change.
- Even `INPLACE` DDL takes an exclusive metadata lock at the start and at commit, and waits for any transaction already open on the table to finish — one long-running transaction can stall the whole `ALTER` and queue every subsequent query against that table behind it.
- `CHECK` constraints are parsed but silently not enforced before MySQL 8.0.16 — the DDL succeeds on 5.7 without actually validating anything.
- `DROP PARTITION` is a metadata-only DDL operation and is far cheaper than an equivalent `DELETE` for retention; `EXCHANGE PARTITION` requires the source and target to match structurally, including indexes, and the target must be non-partitioned.

## Measurement

- `EXPLAIN ANALYZE` (MySQL 8.0.18+) executes the statement and reports actual timings in `FORMAT=TREE` (available from 8.0.16+); it returns no result rows, so avoid it on statements with side effects without a safety net (transaction + rollback, or a replica).

## Data types and search

- `TIMESTAMP` is 4 bytes, auto-converts to/from the session time zone, and cannot represent dates past 2038; `DATETIME` is 5–8 bytes, has no built-in range limit near-term, and stores the literal value with no time zone conversion. Prefer `DATETIME` when the stored value must not shift with session time zone or must outlive 2038.
- JSON path comparisons are string comparisons unless cast: `data->>'$.price' <= '1200'` compares lexicographically, not numerically. Cast explicitly — `CAST(data->>'$.price' AS UNSIGNED) <= 1200`. Also prefer `->>` (unquoted) over `->`/`JSON_EXTRACT` (quoted JSON value) in `WHERE` clauses to avoid comparing against a quoted string.
- JSON documents beyond roughly 8 KB spill to overflow pages, and `JSON_SET`/`JSON_REPLACE` on a large document can rewrite most of it, generating heavier redo/undo than the apparent change suggests.
- `FULLTEXT` has real constraints: default minimum indexed token length is 3 characters (`innodb_ft_min_token_size`), changing it requires dropping and rebuilding the index; a built-in stopword list excludes common words by default; `MATCH(a, b)` requires a `FULLTEXT` index defined over exactly that column set; and there is no infix/substring matching.

## Batched operations

- A batched `IN (...)` list is bounded by `max_allowed_packet` (often 4 MB) for statement size, and very large lists (beyond roughly 1,000–5,000 values) degrade at parse/plan time regardless. Chunk large ID lists, or load them into a temporary table and join instead.
