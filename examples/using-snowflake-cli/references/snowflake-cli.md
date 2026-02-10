# Snowflake CLI (snow) Reference

## Official Documentation

- CLI overview: https://docs.snowflake.com/en/developer-guide/snowflake-cli/index
- SQL command reference: https://docs.snowflake.com/en/sql-reference/sql-all
- `snow sql` command: https://docs.snowflake.com/en/developer-guide/snowflake-cli/command-reference/sql/snow-sql

## Command Syntax

```bash
# Run a single query
snow sql -q "SELECT * FROM table LIMIT 10" --format JSON

# Run SQL from a file
snow sql -f query.sql --format JSON

# Read from stdin
cat query.sql | snow sql -i

# With variable substitution
snow sql -q "SELECT * FROM &{schema}.&{table} LIMIT &{n}" -D schema=PUBLIC -D table=CUSTOMERS -D n=10

# Override connection defaults
snow sql -q "SHOW TABLES" --database ANALYTICS --schema PUBLIC -c my_connection
```

## Key Flags

| Flag | Scope | Purpose |
|------|-------|---------|
| `-q "query"` | `snow sql` | Execute a single SQL query |
| `-f file.sql` | `snow sql` | Execute SQL from a file |
| `-i` | `snow sql` | Read SQL from stdin |
| `-D key=value` | `snow sql` | Variable substitution (use `&{key}` in SQL) |
| `--format TABLE\|JSON\|CSV` | Global | Output format (default: TABLE) |
| `--silent` | Global | Suppress progress/status messages |
| `-c name` | Global | Use a named connection from config |
| `--database X` | Connection | Override default database |
| `--schema X` | Connection | Override default schema |

## Schema Exploration Commands

Use `snow sql` with SHOW/DESCRIBE SQL. The `snow object` commands exist but their TABLE output is often unreadable for wide columns. SQL queries with `--format JSON` are more reliable and flexible.

| Task | Command |
|------|---------|
| Check context | `snow sql -q "SELECT CURRENT_DATABASE(), CURRENT_SCHEMA(), CURRENT_WAREHOUSE()" --format JSON` |
| List databases | `snow sql -q "SHOW DATABASES" --format JSON` |
| List schemas | `snow sql -q "SHOW SCHEMAS IN DATABASE db_name" --format JSON` |
| List tables | `snow sql -q "SHOW TABLES IN SCHEMA db.schema" --format JSON` |
| Find tables by name | `snow sql -q "SHOW TABLES LIKE '%PATTERN%' IN SCHEMA db.schema" --format JSON` |
| Describe table | `snow sql -q "DESCRIBE TABLE db.schema.table" --format JSON` |
| Count rows | `snow sql -q "SELECT COUNT(*) FROM db.schema.table" --format JSON` |
| Sample data | `snow sql -q "SELECT * FROM db.schema.table LIMIT 10" --format JSON` |

### snow object commands (alternative)

These exist but are less reliable for agent use:

```bash
snow object list database
snow object list schema --in database MY_DB
snow object list table --in schema MY_DB.MY_SCHEMA
snow object list table -l '%CUSTOMER%'     # LIKE filter
snow object describe table MY_DB.MY_SCHEMA.MY_TABLE
```

The TABLE output from `snow object` wraps badly on wide results. Prefer `snow sql` with `--format JSON`.

## Output Format Examples

### JSON (recommended default)

```bash
snow sql -q "SELECT name, email FROM users LIMIT 3" --format JSON
```

```json
[
  {"NAME": "Alice", "EMAIL": "alice@example.com"},
  {"NAME": "Bob", "EMAIL": "bob@example.com"},
  {"NAME": "Carol", "EMAIL": "carol@example.com"}
]
```

### TABLE (narrow results only)

```bash
snow sql -q "SELECT name, email FROM users LIMIT 3" --format TABLE
```

```
+-------+-------------------+
| NAME  | EMAIL             |
+-------+-------------------+
| Alice | alice@example.com |
| Bob   | bob@example.com   |
| Carol | carol@example.com |
+-------+-------------------+
```

TABLE breaks down when columns are wide or numerous. Wrapped lines produce garbled output.

### CSV (export to file)

```bash
snow sql -q "SELECT * FROM users" --format CSV > users.csv
```

Use CSV when exporting large result sets to file rather than displaying in context.

## Typical Exploration Session

```bash
# 1. Check current context
snow sql -q "SELECT CURRENT_DATABASE(), CURRENT_SCHEMA(), CURRENT_WAREHOUSE()" --format JSON

# 2. List available schemas
snow sql -q "SHOW SCHEMAS IN DATABASE ANALYTICS" --format JSON

# 3. Find tables related to customers
snow sql -q "SHOW TABLES LIKE '%CUSTOMER%' IN SCHEMA ANALYTICS.PUBLIC" --format JSON

# 4. Inspect the table structure
snow sql -q "DESCRIBE TABLE ANALYTICS.PUBLIC.CUSTOMERS" --format JSON

# 5. Check how much data exists
snow sql -q "SELECT COUNT(*) FROM ANALYTICS.PUBLIC.CUSTOMERS" --format JSON

# 6. Sample actual data
snow sql -q "SELECT * FROM ANALYTICS.PUBLIC.CUSTOMERS LIMIT 10" --format JSON
```

## Snowflake Identifier Rules

- Identifiers are **case-insensitive** and **stored uppercase** unless double-quoted
- `customers`, `CUSTOMERS`, and `Customers` all refer to the same object
- LIKE patterns are also case-insensitive: `'%customer%'` matches `CUSTOMERS`
- Double-quoted identifiers preserve case: `"myTable"` is different from `MYTABLE`
- If a table was created with double-quoted mixed-case name, you must use the exact case with double quotes to reference it
- Fully-qualified references: `DATABASE.SCHEMA.TABLE` (e.g., `ANALYTICS.PUBLIC.CUSTOMERS`)
