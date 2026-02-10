# Writing CLI-Wrapping Agent Skills

A concise guide to writing agent skills that teach AI agents to use command-line tools — like Snowflake's `snow`, GitHub's `gh`, or any CLI — instead of MCP servers or raw REST APIs.

## What Are Agent Skills?

[Agent Skills](https://agentskills.io) is an open standard for giving AI agents specialized capabilities. A skill is a directory containing a `SKILL.md` file with instructions agents load on demand. Skills are supported by Cursor, Claude Code, OpenAI Codex, and [many other tools](https://agentskills.io).

For the full specification — frontmatter fields, naming rules, directory conventions — see the [Agent Skills Specification](https://agentskills.io/specification).

## Why Wrap CLIs Instead of MCP Servers or REST APIs?

CLI tools like `snow`, `gh`, `bq`, and `aws` are purpose-built interfaces that handle authentication, pagination, retries, output formatting, and error handling out of the box. They're already installed and configured in most engineering environments. Writing a skill that teaches an agent to use `gh pr create` takes an afternoon; building and maintaining an MCP server that wraps the GitHub API is a project. CLIs also evolve with the platform — when Snowflake adds a feature to `snow`, your skill benefits immediately without code changes.

Skills fill a different niche than MCP servers. An MCP server gives an agent structured tool access with typed inputs and outputs. A CLI skill gives an agent the same capabilities through a tool it already has: a shell. For most teams, CLI skills cover 80% of what an MCP server would provide, with a fraction of the setup and maintenance cost.

## Skill Structure (Quick Reference)

```
using-my-tool/
├── SKILL.md              # Required: YAML frontmatter + markdown instructions
└── references/
    └── my-tool-cli.md    # Optional: detailed command reference
```

**SKILL.md** has two parts:

1. **Frontmatter** (YAML) — `name` and `description` fields. The description is what agents read at startup to decide if the skill is relevant. Keep it under 1024 characters, start with "Use when...", and include specific triggering conditions.

2. **Body** (Markdown) — The actual instructions. Loaded only when the skill activates. Keep under 500 lines; move heavy reference material to separate files.

**Where skills live** (auto-discovered):
- `.cursor/skills/` or `~/.cursor/skills/` (Cursor)
- `.claude/skills/` or `~/.claude/skills/` (Claude Code)
- `.codex/skills/` or `~/.codex/skills/` (Codex)

Project-level skills override user-level. Use project-level for team-specific tools, user-level for personal workflows.

## Writing a CLI-Wrapping Skill

### Step 1: Map the CLI's Capabilities

Start with `--help` and the official docs. Identify:

- **Core operations** — What does the CLI do? (query data, manage resources, deploy things)
- **Output formats** — What formats does it support? Which ones are agent-friendly? (JSON is almost always the best default for agents)
- **Context/configuration** — What does the CLI need to know? (project, account, database, auth)
- **Common flags** — What flags will agents use repeatedly?

### Step 2: Identify the Workflow Pattern

Every CLI has a natural workflow agents should follow. Two common patterns:

**Explore → Query → Handle Output** (database CLIs like `snow`, `bq`):
1. Check current context (what database/schema am I connected to?)
2. Discover structure (list databases, schemas, tables)
3. Inspect before querying (describe table, sample data)
4. Execute with limits (always LIMIT results)
5. Handle output format (JSON for wide data, TABLE for narrow)

**Find → Inspect → Operate** (platform CLIs like `gh`, `aws`):
1. Check current context (what repo/account am I in?)
2. List resources (repos, PRs, issues, instances)
3. Inspect specific resources (view details)
4. Operate (create, update, delete)
5. Verify the result

### Step 3: Write the SKILL.md

Focus on three things:

1. **What agents should do first** — Context checking and exploration before action. Agents love to skip straight to execution.
2. **What agents get wrong** — Every CLI has pitfalls. For database CLIs: unbounded queries that flood context. For platform CLIs: not checking existing state before creating resources.
3. **What output format to use and why** — Agents need structured output (JSON) for most operations. TABLE format is only useful for narrow, human-readable results.

Structure your SKILL.md like this:

```markdown
---
name: using-my-tool
description: Use when [specific conditions] — [what it covers]
---

# Using My Tool CLI

## Overview
[1-2 sentences: what this skill covers and core principle]

## When to Use
[Bullet list of specific use cases]

## Workflow
### 1. Context Check
### 2. Discovery/Exploration
### 3. Execution
### 4. Output Handling

## CLI Reference
[Table pointing to reference file(s)]

## Common Mistakes
[What goes wrong + fix, formatted as bold problem + fix]
```

### Step 4: Create Reference Files

Move CLI-specific details (flag tables, command syntax, exploration sessions) into `references/`. This keeps SKILL.md focused on workflow and judgment while making detailed reference available on demand.

A good reference file includes:
- Command syntax with examples
- Flag reference table
- A typical session walkthrough (5-6 commands showing the workflow in action)
- Output format examples
- Platform-specific quirks (e.g., Snowflake's case-insensitive identifiers)

## Best Practices

### Description Optimization

The `description` field determines whether agents activate your skill. Write it for machines, not humans:

```yaml
# Bad: vague, doesn't say when to use it
description: Helps with Snowflake queries

# Good: specific triggers, clear scope
description: Use when exploring Snowflake schemas, running queries, or answering data questions via the snow CLI — covers workflow patterns, output handling, and avoiding context overflow
```

### Token Efficiency

Skills load into context — every word costs tokens. Techniques:

- **Reference `--help`** instead of documenting every flag
- **Link to official docs** for comprehensive syntax reference
- **Use tables** for quick-scan reference (flags, commands)
- **One good example** beats three mediocre ones
- Keep SKILL.md body under 500 lines

### Progressive Disclosure

Structure for efficient context use:

1. **Frontmatter** (~100 tokens) — loaded at startup for all skills
2. **SKILL.md body** (<5000 tokens) — loaded on activation
3. **Reference files** — loaded only when agent needs specific details

If a section is >100 lines of reference material, it belongs in a separate file.

### The #1 Rule for Database CLIs

**Always limit results.** An unbounded `SELECT *` on a production table will dump thousands of rows into the agent's context, consuming the entire window and making the agent useless. Default to `LIMIT 100` and count rows first if the result size is uncertain.

## Template and Examples

- **[Template](template/using-TOOLNAME/)** — Clone this to start a new CLI skill
- **[Snowflake CLI Example](examples/using-snowflake-cli/)** — Database exploration and querying via `snow`
- **[GitHub CLI Example](examples/using-github-cli/)** — Repo management, PRs, issues, and project boards via `gh`

## Further Reading

- [Agent Skills Specification](https://agentskills.io/specification) — The full standard
- [Cursor Skills Documentation](https://cursor.com/docs/context/skills) — Cursor-specific features
- [Example skills from Anthropic](https://github.com/anthropics/skills) — Production-quality examples
