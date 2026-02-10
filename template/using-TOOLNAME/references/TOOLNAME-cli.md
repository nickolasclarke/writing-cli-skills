# TOOLNAME CLI Reference

## Official Documentation

[Link to official CLI docs]

## Command Syntax

```bash
# [Primary operation — e.g., run a query, create a resource]
TOOLNAME [subcommand] [args] [flags]

# [Secondary operation — e.g., from file, with options]
TOOLNAME [subcommand] [args] [flags]
```

## Common Operations

| Task | Command |
|------|---------|
| [Operation 1] | `TOOLNAME ...` |
| [Operation 2] | `TOOLNAME ...` |
| [Operation 3] | `TOOLNAME ...` |
| [Operation 4] | `TOOLNAME ...` |

## Key Flags

| Flag | Purpose |
|------|---------|
| [flag] | [What it does] |
| [flag] | [What it does] |
| [flag] | [What it does] |

## Output Formats

```bash
# Recommended default — structured, reliable
TOOLNAME [command] --format JSON

# Human-readable — only for narrow results
TOOLNAME [command] --format TABLE

# Export — for large results or downstream processing
TOOLNAME [command] --format CSV > output.csv
```

## Typical Session

```bash
# 1. Check current context
TOOLNAME [status/config command]

# 2. List available resources
TOOLNAME [list command]

# 3. Find specific resource
TOOLNAME [search/filter command]

# 4. Inspect resource details
TOOLNAME [describe/show command]

# 5. Operate
TOOLNAME [action command]
```

## Platform-Specific Notes

[Quirks, gotchas, case sensitivity, identifier rules, etc.]
