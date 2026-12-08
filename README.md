# database-first-performance

A skill for [Claude Code](https://claude.com/claude-code) and [Codex](https://openai.com/codex) that reviews and optimizes backend code by pushing work into MySQL and PostgreSQL instead of the application layer.

It targets N+1 queries, full-table hydration, per-row writes, application-side filtering and aggregation, and read-modify-write races — and prefers generated columns, constraints, indexes, set-based writes and window functions where they are genuinely the simpler correct answer. Business workflows, external side effects, authorization and presentation stay in the application.

## Install

Symlink the repo into whichever tool you use, so edits stay live in both:

```bash
git clone <this-repo> ~/path/to/database-first-performance
ln -sfn ~/path/to/database-first-performance ~/.claude/skills/database-first-performance
ln -sfn ~/path/to/database-first-performance ~/.codex/skills/database-first-performance
```

Codex may need a session restart to pick up a newly added skill.

## Use

Claude Code picks it up automatically when you discuss schema, queries or ORM performance, or invoke it with `/database-first-performance`. In Codex, reference it with `$database-first-performance`.

```
Review this repository's hot queries and tell me what belongs in the database.
Refactor this Eloquent accessor into a generated column.
Why is this endpoint slow at page 2000?
```

## Layout

| File | Purpose |
|---|---|
| `SKILL.md` | Workflow, replacement table, decision rules, Laravel guidance |
| `references/engines.md` | MySQL vs PostgreSQL capability matrix, CTEs, LATERAL, window-function pitfalls |
| `references/mysql.md` | InnoDB indexing, locking/gap-lock gotchas, online DDL, JSON pitfalls |
| `references/postgres.md` | MVCC/HOT/vacuum/bloat, index health, planner tuning, TOAST |
| `references/laravel.md` | Before/after Eloquent examples and their semantic traps |
| `agents/openai.yaml` | Codex/ChatGPT manifest |
| `assets/icon.svg` | Skill icon |

The reference files load only when needed, keeping the base skill small.

## Notes

The skill is deliberately conservative: it asks for real measurements rather than inventing speedups, checks existing data before proposing constraints, and flags that bulk writes and database cascades skip Eloquent model events, observers and timestamps. Examples are illustrative and must be adapted to the actual schema, engine and version.
