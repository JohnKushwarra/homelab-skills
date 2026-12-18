---
name: git-workflow
description: Check the repository, author, staged diff and delivery rules before committing, pushing, opening a pull request or moving work between machines.
---

# Git workflow

Read the project's AGENTS.md first. Keep its branch and review conventions.

## Before a commit

1. Run `git status --short --branch` and `git remote -v`. Verify the checkout, branch and intended destination. Keep private remote addresses out of reports.
2. Check `git config user.email` against the identity approved for this project. If it differs, ask before changing it.
3. Read `git log --oneline -15` when history exists. Match the style. In a new repo, use a short subject such as `parser: reject duplicate keys`. Explain the reason in the body when the change alone wouldn't tell it.
4. Stage only the files or hunks for this task. Check existing staged work before adding anything. If another person's changes can't be separated safely, stop and tell them which paths overlap.
5. Read `git diff --staged` and run `git diff --staged --check`. Look for credentials, unrelated work, local settings and generated files. Run the project's checks on what will be committed.

## Landing the change

- Check the repository's contribution rules and branch protections. If the route is unclear, settle it with the owner once and record it in AGENTS.md.
- When a pull request is required, use a branch named for the change. Push only the intended branch when authorized. Describe the behavior, how you checked it and any remaining limitations. Link the PR in the working thread.
- Confirm permission before merging. A request to open a PR doesn't grant permission to merge it.
- When a push is rejected, fetch and inspect the divergence. Rebase a private working branch or integrate the remote according to project policy. Preserve both sides' intent and rerun the checks. Never force-push a shared branch without explicit permission.

## Switching machines

Keep one active author per branch. With permission, checkpoint unfinished work on a private work branch and push it before switching machines. Fetch on the destination and verify the commit ID before continuing. Keep line endings consistent with the project's `.gitattributes`.
