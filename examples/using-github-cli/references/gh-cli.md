# GitHub CLI (gh) Reference

## Official Documentation

- Full command reference: https://cli.github.com/manual/
- GitHub search syntax: https://docs.github.com/en/search-github/searching-on-github

## Pull Requests

```bash
# List open PRs with key fields
gh pr list --state open --json number,title,author,headRefName --limit 20

# List PRs with formatted output
gh pr list --state open --json number,title,headRefName --jq '.[] | "\(.number): \(.title) (\(.headRefName))"'

# Check if current branch has an existing PR
gh pr list --head $(git branch --show-current) --json number,title,state,url

# View PR details (specific fields)
gh pr view 123 --json title,body,state,reviews,mergeable,statusCheckRollup

# View PR diff
gh pr diff 123

# Create PR with structured body
gh pr create --title "Add user auth" --body "$(cat <<'EOF'
## Summary
- Adds JWT-based authentication

## Test Plan
- Unit tests added for token generation and validation
EOF
)"

# Create draft PR
gh pr create --title "WIP: new feature" --body "Work in progress" --draft

# Review PR
gh pr review 123 --approve
gh pr review 123 --request-changes --body "Need to handle the edge case in auth.ts"
gh pr review 123 --comment --body "Looks good overall, minor nit on line 42"

# Merge PR (common strategies)
gh pr merge 123 --squash --delete-branch
gh pr merge 123 --merge
gh pr merge 123 --rebase --delete-branch

# View PR comments (via API — no direct subcommand)
gh api repos/OWNER/REPO/pulls/123/comments --jq '.[] | "\(.user.login): \(.body)"'

# View review comments
gh api repos/OWNER/REPO/pulls/123/reviews --jq '.[] | "\(.user.login) (\(.state)): \(.body)"'
```

## Issues

```bash
# List open issues with labels
gh issue list --state open --json number,title,labels,assignees --limit 20

# List issues filtered by label
gh issue list --label bug --state open --json number,title --jq '.[] | "\(.number): \(.title)"'

# Search issues with GitHub search syntax
gh issue list --search "auth error in:title,body" --json number,title,state --limit 10

# Search across states
gh issue list --search "timeout" --state all --json number,title,state --limit 10

# View issue details
gh issue view 456 --json title,body,comments,labels,assignees

# Create issue with labels and assignee
gh issue create --title "Fix auth timeout" --body "Users report session expiry after 5 min" --label bug --assignee @me

# Close issue with reason and comment
gh issue close 456 --reason completed --comment "Fixed in #123"

# Reopen issue
gh issue reopen 456

# Add comment to issue
gh issue comment 456 --body "Reproduced on latest build. Investigating."

# Transfer issue to another repo
gh issue transfer 456 OWNER/OTHER-REPO
```

## Project Boards

```bash
# List projects for an org
gh project list --owner ORG --format json

# List projects for current user
gh project list --format json

# View items in a project
gh project item-list PROJECT_NUMBER --owner ORG --format json --limit 50

# Add an issue to a project (requires the issue URL)
gh project item-add PROJECT_NUMBER --owner ORG --url https://github.com/OWNER/REPO/issues/456

# Add a PR to a project
gh project item-add PROJECT_NUMBER --owner ORG --url https://github.com/OWNER/REPO/pull/123

# View project fields (for setting custom field values)
gh project field-list PROJECT_NUMBER --owner ORG --format json
```

## Repos and Releases

```bash
# View repo metadata
gh repo view --json nameWithOwner,description,defaultBranchRef,isPrivate

# View repo with specific fields
gh repo view --json nameWithOwner --jq .nameWithOwner

# List recent releases
gh release list --json tagName,name,publishedAt,isPrerelease --limit 10

# View specific release
gh release view v1.0.0 --json tagName,body,assets

# Create release from a tag
gh release create v1.0.0 --title "v1.0.0" --notes "Release notes here" --target main

# Create release with auto-generated notes
gh release create v1.0.0 --generate-notes --target main

# Upload assets to a release
gh release upload v1.0.0 ./dist/artifact.tar.gz
```

## GitHub Actions

```bash
# List recent workflow runs
gh run list --json databaseId,displayTitle,status,conclusion,headBranch --limit 10

# List runs for a specific workflow
gh run list --workflow build.yml --json databaseId,status,conclusion --limit 10

# List runs for current branch
gh run list --branch $(git branch --show-current) --json databaseId,status,conclusion --limit 5

# View run details (including job breakdown)
gh run view RUN_ID --json jobs

# View run logs
gh run view RUN_ID --log

# Re-run only failed jobs
gh run rerun RUN_ID --failed

# Re-run entire workflow
gh run rerun RUN_ID

# Watch a run in progress
gh run watch RUN_ID
```

## The `gh api` Escape Hatch

For any GitHub API endpoint not covered by `gh` subcommands. Handles authentication and base URL automatically.

```bash
# GET request (default)
gh api repos/OWNER/REPO/contributors --jq '.[].login'

# POST request with fields
gh api repos/OWNER/REPO/issues/123/comments -f body="Automated comment from agent"

# PATCH request (update)
gh api repos/OWNER/REPO/issues/123 -X PATCH -f state=closed

# DELETE request
gh api repos/OWNER/REPO/issues/comments/COMMENT_ID -X DELETE

# With pagination (follows Link headers automatically)
gh api repos/OWNER/REPO/issues --paginate --jq '.[].title'

# GraphQL query
gh api graphql -f query='{ viewer { login } }'

# GraphQL with variables
gh api graphql -f query='
  query($owner: String!, $repo: String!) {
    repository(owner: $owner, name: $repo) {
      issues(first: 5, states: OPEN) {
        nodes { number title }
      }
    }
  }
' -f owner=OWNER -f repo=REPO
```

## Key Flags

| Flag | Scope | Purpose |
|------|-------|---------|
| `--json fields` | Most commands | Output specific fields as JSON |
| `--jq 'expr'` | With `--json` | Filter JSON output using jq syntax |
| `--web` | Most commands | Open in browser instead of CLI output |
| `--limit N` | List commands | Limit number of results returned |
| `--state open\|closed\|all` | List commands | Filter by state |
| `--search "query"` | List commands | GitHub search syntax filter |
| `--assignee @me` | Create/list | Filter by or assign to yourself |
| `--label name` | Issues/PRs | Filter by or add label |
| `--repo OWNER/REPO` | All commands | Target a specific repo (overrides git context) |
| `--draft` | PR create | Create as draft PR |
| `--head BRANCH` | PR list | Filter PRs by head branch |
| `--base BRANCH` | PR list/create | Filter or target base branch |

## Output Patterns

### Structured JSON (default for agents)

```bash
gh pr list --json number,title,state
```

Returns an array of objects with exactly the requested fields.

### Filtered with jq

```bash
# Extract single field from list
gh pr list --json title --jq '.[].title'

# Format as custom strings
gh pr list --json number,title --jq '.[] | "#\(.number): \(.title)"'

# Filter within results
gh pr list --json number,title,labels --jq '[.[] | select(.labels | length > 0)]'
```

### Counting results

```bash
# Count open issues
gh issue list --state open --json number --jq 'length'

# Count PRs awaiting review
gh pr list --search "review:required" --json number --jq 'length'
```

### Existence checks

```bash
# Check if a PR exists for a branch (returns "0" if none)
gh pr list --head my-branch --json number --jq 'length'

# Conditional: only create if no PR exists
COUNT=$(gh pr list --head $(git branch --show-current) --json number --jq 'length')
if [ "$COUNT" = "0" ]; then
  gh pr create --title "My PR" --body "Description"
fi
```

## Typical Session

```bash
# 1. Confirm repo context
gh repo view --json nameWithOwner --jq .nameWithOwner

# 2. Check auth status
gh auth status

# 3. See open PRs (limited, structured)
gh pr list --state open --json number,title,headRefName --limit 10

# 4. Check if current branch already has a PR
gh pr list --head $(git branch --show-current) --json number,url

# 5. Create PR if none exists
gh pr create --title "Feature: user auth" --body "Adds JWT-based authentication"

# 6. Verify the PR was created
gh pr view --json number,title,state,url
```

## Available --json Fields

Different commands expose different fields. Use `gh <command> --help` to see available fields. Common ones:

**PR fields:** `number`, `title`, `body`, `state`, `author`, `headRefName`, `baseRefName`, `url`, `mergeable`, `reviews`, `statusCheckRollup`, `labels`, `assignees`, `createdAt`, `updatedAt`, `isDraft`

**Issue fields:** `number`, `title`, `body`, `state`, `author`, `url`, `labels`, `assignees`, `comments`, `createdAt`, `updatedAt`, `closedAt`

**Run fields:** `databaseId`, `displayTitle`, `status`, `conclusion`, `headBranch`, `url`, `createdAt`, `jobs`
