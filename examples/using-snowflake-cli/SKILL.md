---
name: using-snowflake-cli
description: Use when exploring Snowflake schemas, running queries, or answering data questions via the snow CLI — covers workflow patterns, output handling, and avoiding context overflow from large results
---

# Using Snowflake CLI

## Overview

Execute SQL queries and explore schemas using Snowflake's `snow` CLI. Assumes CLI is pre-configured (auth handled). Focus on efficient exploration and safe result handling.

**Core principle:** Always limit results to avoid context overflow. Explore schema before writing complex queries.

## When to Use

- Investigating data structure for dbt development
- Answering questions about data
- Validating query logic or model output
- Exploring unfamiliar schemas

## Workflow

### 1. Context Check

Verify your current database, schema, and warehouse before running anything:

```bash
snow sql -q "SELECT CURRENT_DATABASE(), CURRENT_SCHEMA(), CURRENT_WAREHOUSE()" --format JSON
```

### 2. Schema Discovery

Start broad, narrow down:
1. List databases/schemas available
2. Find relevant tables (search by name pattern)
3. Inspect table structure (columns, types)
4. Sample data to understand content

### 3. Query Execution

**Defaults for exploration:**
- Always use `LIMIT 100` unless you need more
- Use `--format JSON` for reliable output (TABLE format mangles wide columns)
- Use `--format TABLE` only for narrow result sets (few columns, short values)
- Count rows first if result size is uncertain

**For large results:**
- Export to file with `--format CSV`
- Or aggregate/summarize instead of dumping raw data

### 4. Execution Modes

| Mode | Command | Use For |
|------|---------|---------|
| Single query | `snow sql -q "SELECT..."` | Agent workflows, one-off queries |
| SQL file | `snow sql -f file.sql` | Multi-statement scripts |
| REPL | `snow sql` (no args) | Human interactive sessions (not for agents) |

## CLI Reference

| Database | CLI | Reference |
|----------|-----|-----------|
| Snowflake | `snow` | See [references/snowflake-cli.md](references/snowflake-cli.md) |

## Common Mistakes

**Forgetting LIMIT:** Query returns 100k rows, floods context
**Fix:** Default to `LIMIT 100`, increase only if needed

**Wrong output format:** TABLE mangles wide data, JSON too verbose for simple queries
**Fix:** Use `--format JSON` by default; TABLE only for narrow results (3-4 short columns)

**Querying before exploring:** Write complex query on wrong table
**Fix:** DESCRIBE table and sample data first
