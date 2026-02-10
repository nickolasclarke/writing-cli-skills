---
name: using-github-cli
description: Use when managing GitHub repos, pull requests, issues, or project boards via the gh CLI — covers workflow patterns, structured output with --json, and avoiding common pitfalls like creating duplicate PRs
---

# Using GitHub CLI

## Overview

Manage GitHub resources using the `gh` CLI. Assumes CLI is authenticated (`gh auth status`). Focus on checking existing state before creating or modifying resources.

**Core principle:** Always check what exists before creating. Duplicate PRs, redundant issues, and orphaned branches waste everyone's time.

## When to Use

- Creating or reviewing pull requests
- Managing issues and project boards
- Automating repo operations (releases, workflows)
- Querying GitHub data without navigating the web UI

## Workflow

### 1. Context Check

Verify you're in the right repo and authenticated:

```bash
gh repo view --json nameWithOwner,defaultBranchRef --jq '.nameWithOwner + " (default: " + .defaultBranchRef.name + ")"'
gh auth status
```

### 2. Discovery

Before creating anything, check what exists:

```bash
# Check for existing PRs from this branch
gh pr list --head $(git branch --show-current) --json number,title,state

# Check for related issues
gh issue list --search "keyword" --json number,title,state

# Check project boards
gh project list --owner ORG --format json
```

### 3. Execution

**Defaults:**
- Always use `--json` with `--jq` for structured, parseable output
- Use `--web` only when you need to open a browser for the user
- Prefer `gh api` for operations not covered by subcommands

**For creating resources:**
- PRs: Always include `--title` and `--body`
- Issues: Always include `--title` and `--body`
- Use `--assignee @me` to self-assign when appropriate

### 4. Output Handling

| Approach | When to Use |
|----------|-------------|
| `--json fields --jq 'expr'` | Default — structured output, filter to what you need |
| `--json fields` (no jq) | When you need the full JSON for processing |
| Default (no flags) | Human-readable summaries, simple confirmations |
| `--web` | When the user needs to interact in browser |

## CLI Reference

| Platform | CLI | Reference |
|----------|-----|-----------|
| GitHub | `gh` | See [references/gh-cli.md](references/gh-cli.md) |

## Common Mistakes

**Creating duplicate PRs:** Opening a new PR without checking if one exists for the branch
**Fix:** Always `gh pr list --head BRANCH` before `gh pr create`

**Unstructured output:** Using default text output then trying to parse it
**Fix:** Use `--json` with `--jq` for any output you need to process programmatically

**Missing context:** Running gh commands outside a git repo or against the wrong remote
**Fix:** Start with `gh repo view` to confirm you're operating on the right repo

**Verbose list output:** Dumping all PRs/issues without filtering
**Fix:** Use `--limit`, `--state`, `--search`, and `--json` to narrow results
