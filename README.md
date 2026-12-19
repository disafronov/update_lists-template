# update_lists-template

Automated repository list updater for GitHub repositories.

## Overview

This tool automatically updates `repos.list` files in target repositories based on pattern matching against your GitHub repositories. It runs as a GitHub Action on a schedule and creates pull requests with updated repository lists.

## How it works

1. Reads patterns from `patterns.list` file
2. Fetches all your non-fork, non-archived repositories from GitHub
3. Filters repositories using regex patterns
4. Updates `repos.list` in target repositories via pull requests

## Configuration

### patterns.list

Each line defines a target repository and pattern in format:
```
target-repo:regex-pattern[:exclude-pattern]
```

The optional third field excludes matching repositories after inclusion. Both patterns use POSIX extended regular expressions (`grep -E`). Omitting the third field or leaving it empty preserves existing behavior. A colon separates fields; literal colons in inclusion patterns are not supported by the extended format. Invalid patterns or an empty final list fail the refresh.

Example:
```
disafronov/template_sync-ansible_project:^disafronov/ansible_project-:^disafronov/ansible_project-template$
disafronov/template_sync-ansible_role:^disafronov/ansible_role-:^disafronov/ansible_role-template$
```

### Required secrets

- `REPO_UPDATE_TOKEN`: GitHub token with repository access permissions

## Usage

The workflow runs automatically:
- **Schedule**: Daily at 14:00 UTC
- **Manual**: Via `workflow_dispatch` trigger

## Files

- `patterns.list` - Configuration file with repository patterns
- `.github/workflows/refresh-repos-list.yml` - GitHub Action workflow
