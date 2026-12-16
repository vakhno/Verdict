---
name: git-issue-branch-workflow
description: Create Git branches for issue-based implementation work using the repository's issue number, type, and title convention.
---

# Git branch workflow

Use this workflow when starting implementation for a tracked issue.

## Branch format

Use this format:

`#<issue-number>/<issue-type>-<issue-title>`

## Example

For example, issue number `42`, issue type `bug`, issue title `Fix login redirect` becomes:

`#42/bug-fix_login_redirect`

## Workflow

1. Confirm the issue number, issue type, and issue title from the issue tracker or task context.
2. Switch to the verified integration branch (for example, `development`).
3. Fetch and update that branch from its configured remote.
4. Create and switch to the issue branch using the format above, for example:

   `git switch -c "#42/bug-fix_login_redirect"`

Do not guess the integration branch name; use the repository's established integration branch.
