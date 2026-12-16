---
name: git-issue-pr-workflow
description: Create GitHub pull requests for issue-based work, following repository conventions and linking the related issue.
---

# GitHub pull request workflow

Use this workflow when asked to create a pull request for a tracked issue.

## Pull request format

- Follow any title, description, and base-branch conventions in the repository.
- If no title convention exists, use `#<issue-number>/<issue-type> - <issue-title>`.
- Make the description only a Markdown link to the issue tracker entry: `[#<issue-number>](<issue-url>)`. Get the URL from the issue tracker; if needed, derive the repository owner and name from `git remote get-url origin`. Do not use the example `OWNER/REPO` literally.

## Example

For issue `#42`, type `bug`, title `Fix login redirect`:

Title: `#42/bug - Fix login redirect`

Description: `[#42](https://github.com/OWNER/REPO/issues/42)`

## Workflow

1. Confirm the issue number, type, and title.
2. Review the current branch, its commits, and the changes being proposed.
3. Determine the target branch from repository conventions or the intended integration branch; do not guess.
4. Ensure the branch is pushed to its remote.
5. Create the pull request with the required title, description, and target branch.
