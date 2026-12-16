---
name: git-issue-commit-workflow
description: Create commits for issue-based implementation work using the issue number, type, and title.
---

# Git commit workflow

Use this workflow when asked to commit changes for a tracked issue.

## Commit format

`#<issue-number>/<issue-type> - <issue-title>`

## Example

For example, issue number `42`, type `bug`, and title `Fix login redirect` becomes:

`#42/bug - Fix login redirect`

## Workflow

1. Confirm the issue type, number, and issue title from the issue tracker or task context.
2. Review the working tree and identify the intended files or hunks.
3. Stage only those changes, using explicit paths or interactive staging as appropriate.
4. Review the staged diff to confirm it contains only the intended changes.
5. Create the commit with the required format, for example:

   `git commit -m "#42/bug - Fix login redirect"`
