# Writing Agent Skills

A concise guide to writing agent skills, using the example of teaching AI agents to use command-line tools — like Snowflake's `snow`, GitHub's `gh`, or any CLI — instead of MCP servers or raw REST APIs.

## What Are Agent Skills?

[Agent Skills](https://agentskills.io) is an open standard for giving AI agents specialized capabilities. A skill is a directory containing a `SKILL.md` file with instructions agents load on demand. Skills are supported by Cursor, Claude Code, OpenAI Codex, and [many other tools](https://agentskills.io).

For the full specification — frontmatter fields, naming rules, directory conventions — see the [Agent Skills Specification](https://agentskills.io/specification). Its worth your time looking over this.

## Why Wrap CLIs Instead of MCP Servers or REST APIs?

CLI tools like `snow`, `gh`, `bq`, and `aws` are purpose-built interfaces that handle authentication, pagination, retries, output formatting, and error handling out of the box. Writing a skill that teaches an agent to use `gh pr create` takes an afternoon or less; building and maintaining an MCP server that wraps the GitHub API is a project. CLIs also evolve with the platform — when Snowflake adds a feature to `snow`, your skill benefits immediately without code changes.

MCP servers also carry a hidden cost: context bloat. Each connected server registers its tools into the agent's context at startup — tool names, descriptions, parameter schemas — whether or not they're relevant to the current task. Connect a few MCP servers and you've consumed thousands of tokens on tool definitions the agent will never use in that session, crowding out the context that actually matters. Skills avoid this entirely through progressive disclosure: only the name and description load at startup (~100 tokens per skill), and the full instructions load only when activated.

A CLI skill gives an agent the same capabilities as an MCP server through a tool it already has: a shell. For most teams, CLI skills cover 80% of what an MCP server would provide, with a fraction of the setup and maintenance cost, and none of the context overhead.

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

### Let the Agent Write It

LLMs are excellent at writing their own skills. Rather than hand-authoring everything, give an agent the CLI's documentation (or just its `--help` output), describe the workflow you want, and let it draft the skill. The both examples in this repo were drafted by subagents, then reviewed and refined by a human.

This works even better with a meta-skill — a skill that teaches agents how to write skills. The [writing-skills](https://github.com/obra/superpowers/tree/main/skills/writing-skills) skill from the superpowers toolkit provides the full methodology: SKILL.md structure, description optimization for discoverability, token efficiency, progressive disclosure, and a TDD-based testing approach. Load it into your agent, point it at a CLI, and review what comes back.

The steps below describe the methodology whether you're writing by hand or reviewing what an agent produced.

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

## Testing Your Skill

The best way to validate a CLI skill is to compare agent behavior with and without it. Run two subagents on the same practical task — one naive (no skill), one equipped (skill loaded) — and compare their approaches.

### The Naive-vs-Skilled Comparison

**1. Pick a realistic task** that exercises the skill's workflow:

```
"Explore the Snowflake database and find all tables related to customers.
 Show me the schema of the most relevant table and a sample of the data."
```

**2. Run a naive agent** — a subagent with no access to the skill. Observe:
- Did it check its current database/schema context?
- Did it use LIMIT on queries?
- Did it choose a good output format?
- Did it describe the table before querying?

**3. Run a skilled agent** — a subagent with the skill loaded. Compare:
- Does it follow the skill's workflow? (context check → discovery → inspect → query)
- Does it avoid the pitfalls called out in Common Mistakes?
- Does it use the recommended flags and output formats?

**4. Evaluate the gap.** If the skilled agent doesn't behave meaningfully better than the naive one, the skill isn't teaching enough — revise and re-test. If the naive agent already does everything right, the skill may not be needed.

### What to Look For

| Signal | Naive Agent (typical) | Skilled Agent (expected) |
|--------|----------------------|-------------------------|
| Context check | Skips it | Runs context query first |
| Exploration | Jumps straight to querying | Lists/describes before querying |
| Result limits | Forgets LIMIT, floods context | LIMIT 100 by default |
| Output format | Uses TABLE (garbled on wide data) | Uses JSON by default |
| Error recovery | Confused by "object not found" | Uses fully-qualified names |

### For Discipline-Enforcing Skills

If your skill enforces rules that agents might want to shortcut (not just reference material), the testing needs to be more rigorous — pressure scenarios, rationalization tracking, and iterative loophole-closing. The [testing-skills-with-subagents](https://github.com/obra/superpowers/tree/main/skills/testing-skills-with-subagents) skill from the superpowers toolkit provides a full RED-GREEN-REFACTOR methodology for this, including pressure scenario templates and meta-testing techniques.

## Template and Examples

- **[Template](template/using-TOOLNAME/)** — Clone this to start a new CLI skill
- **[Snowflake CLI Example](examples/using-snowflake-cli/)** — Database exploration and querying via `snow`
- **[GitHub CLI Example](examples/using-github-cli/)** — Repo management, PRs, issues, and project boards via `gh`

## Further Reading

- [Agent Skills Specification](https://agentskills.io/specification) — The full standard
- [Cursor Skills Documentation](https://cursor.com/docs/context/skills) — Cursor-specific features
- [Example skills from Anthropic](https://github.com/anthropics/skills) — Production-quality examples
