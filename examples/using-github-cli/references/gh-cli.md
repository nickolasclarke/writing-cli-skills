# GitHub CLI (gh) Reference

## Official Documentation

Full command reference: https://cli.github.com/manual/

## Pull Requests

```bash
# List PRs (filtered)
gh pr list --state open --json number,title,author,headRefName --jq '.[] | "\(.number): \(.title) (\(.headRefName))"'

# Check for existing PR from current branch
gh pr list --head $(git branch --show-current) --json number,title,state,url

# View PR details
gh pr view 123 --json title,body,state,reviews,mergeable

# Create PR
gh pr create --title "Add user auth" --body "## Summary\n- Adds JWT auth\n\n## Test Plan\n- Unit tests added"

# Review PR
gh pr review 123 --approve
gh pr review 123 --request-changes --body "Need to handle the edge case in auth.ts"

# Merge PR
gh pr merge 123 --squash --delete-branch

# View PR comments
gh api repos/OWNER/REPO/pulls/123/comments --jq '.[] | "\(.user.login): \(.body)"'
```

## Issues

```bash
# List issues (filtered)
gh issue list --label bug --state open --json number,title,assignees --jq '.[] | "\(.number): \(.title)"'

# Search issues
gh issue list --search "auth error" --json number,title,state

# View issue details
gh issue view 456 --json title,body,comments,labels

# Create issue
gh issue create --title "Fix auth timeout" --body "Users report session expiry after 5 min" --label bug

# Close issue
gh issue close 456 --reason completed --comment "Fixed in #123"
```

## Project Boards

```bash
# List projects
gh project list --owner ORG --format json

# View project items
gh project item-list PROJECT_NUMBER --owner ORG --format json --limit 50

# Add issue to project
gh project item-add PROJECT_NUMBER --owner ORG --url ISSUE_URL
```

## Repos and Releases

```bash
# View repo info
gh repo view --json nameWithOwner,description,defaultBranchRef

# List releases
gh release list --json tagName,name,publishedAt --limit 10

# Create release
gh release create v1.0.0 --title "v1.0.0" --notes "Release notes here" --target main
```

## GitHub Actions

```bash
# List workflow runs
gh run list --workflow build.yml --json databaseId,status,conclusion --limit 10

# View run details
gh run view RUN_ID --json jobs

# Re-run failed jobs
gh run rerun RUN_ID --failed
```

## The `gh api` Escape Hatch

For operations not covered by subcommands, use `gh api` directly:

```bash
# GET request
gh api repos/OWNER/REPO/contributors --jq '.[].login'

# POST request
gh api repos/OWNER/REPO/issues/123/comments -f body="Automated comment"

# With pagination
gh api repos/OWNER/REPO/issues --paginate --jq '.[].title'

# GraphQL
gh api graphql -f query='{ viewer { login } }'
```

## Key Flags

| Flag | Scope | Purpose |
|------|-------|---------|
| `--json fields` | Most commands | Output specific fields as JSON |
| `--jq 'expr'` | With `--json` | Filter JSON output (jq syntax) |
| `--web` | Most commands | Open in browser instead |
| `--limit N` | List commands | Limit number of results |
| `--state open\|closed\|all` | List commands | Filter by state |
| `--search "query"` | List commands | GitHub search syntax |
| `--assignee @me` | Create/list | Filter by or assign to self |
| `--label name` | Issues/PRs | Filter by or add label |
| `--repo OWNER/REPO` | All commands | Override current repo |

## Output Patterns

```bash
# Structured JSON — default for agents
gh pr list --json number,title,state

# Filtered with jq — when you need specific values
gh pr list --json number,title --jq '.[].title'

# Count results
gh issue list --state open --json number --jq 'length'

# Check if something exists (exit code)
gh pr list --head my-branch --json number --jq 'length' | grep -q '^0$' && echo "No PR" || echo "PR exists"
```

## Typical Session

```bash
# 1. Confirm repo context
gh repo view --json nameWithOwner --jq .nameWithOwner

# 2. Check auth
gh auth status

# 3. See open PRs
gh pr list --state open --json number,title,headRefName --limit 10

# 4. Check if current branch has a PR
gh pr list --head $(git branch --show-current) --json number,url

# 5. Create PR (if none exists)
gh pr create --title "Feature: user auth" --body "Adds JWT-based authentication"

# 6. Verify
gh pr view --json number,title,state,url
```
