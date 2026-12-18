---
name: t3-team
description: Coordinate a T3 Code team for one task. Size the team, split ownership, integrate the work and verify the final commit independently. Use only when the owner explicitly invokes this skill.
disable-model-invocation: true
---

# T3 team

You are the coordinator. The owner talks to you. You define the interfaces, brief the team, answer questions, integrate the results and decide whether the evidence supports delivery.

This is an opt-in workflow. It consumes multiple agent sessions. It requires T3 Code's delegation tools. Respect the host's tool instructions and the owner's provider, budget and environment choices. If the tools are missing, explain the limitation.

## 1. Establish the starting point

- Read the request, project rules and [routing notes](routing.md). Identify the starting commit and check the working tree. A separate worktree won't inherit uncommitted edits. Resolve any dependency on those edits with the owner.
- Keep a private record outside the repository of the original request, later corrections, acceptance checks and each participant's task ID, role, model, branch, files and status. Exclude sensitive inputs.
- Identify the riskiest assumption. Settle shared interfaces and test fixtures before splitting the work. A spec should fit on one screen for a small change.
- Tell the owner who will work on what and how the result will be checked. For four or more children, confirm the cost and scope unless already approved.

## 2. Pick the smallest team that works

| Work | Team |
| --- | --- |
| One coupled change | One author who writes tests, then a fresh reviewer |
| Two or three independent parts | One author per part, a test writer, a reviewer and a challenger |
| Large change across subsystems | Review the spec first. Use up to five authors, a test writer, subsystem reviewers, challengers and a final auditor. |

If two people would edit the same file, move the shared change ahead of the split or give the file to a single author. A test writer can work from examples in the spec while the implementation is in progress.

## 3. Delegate

Inspect current providers and options with `orchestrator_capabilities` before the first `delegate_task`. Follow the host's delegation rules. Use isolated worktrees for concurrent writers and checkers. Track task IDs and follow the tool's completion instructions. Do not poll running children.

Give each author a self-contained brief. Fill in all six lines.

```text
Goal and explicit exclusions
Starting commit, dependencies and exact interfaces
Files you own and files you may only read
Inputs, expected outputs and failure cases
Check command and an example to verify manually
Method and handoff required
```

Ask authors and test writers to follow [dev-build](../dev-build/SKILL.md). Keep questions flowing through the coordinator. If a contract needs to change, update the spec and notify everyone who depends on it before work continues.

## 4. Integrate and check one commit

Review each handoff. Bring compatible commits together in dependency order and record the resulting commit ID. Run both checks against that same tree.

1. **Build and tests.** Run the complete project check. Read the output yourself, including the number of tests discovered and skipped. Verify one real example end to end. A clean exit from a checkout with missing fixtures or no discovered tests is inconclusive.
2. **Independent review.** Start fresh reviewers with the original request, spec, diff range and check command. Leave the authors' chats out. Use [dev-review](../dev-review/SKILL.md). Reviewers check missing, extra and wrong behavior. Challengers try to break it with concrete inputs. Favor a different model family from the author when available.

For example, if one author adds a CSV parser and another adds an import screen, test a real upload that contains a quoted comma. The parser and screen can each pass alone while the full import loses a column.

## 5. Repair and deliver

- Reproduce each finding. Return a confirmed failure and its reproducer to the owning author with [dev-debug](../dev-debug/SKILL.md). Keep a regression test when possible.
- After a repair, rerun the full check and give a fresh reviewer the new commit. If two attempts fail for the same reason, test their shared assumption. Stop at the owner's limit or after five rounds and explain what is blocked.
- On large runs, have a fresh auditor compare the final tree with the original request. Resolve any demonstrated gap before reporting success.
- Report the integrated commit, what the checks actually covered, open limitations and choices the owner should know about. Follow the project's publication rules.
- Keep a short private record of which roles succeeded, where rework was needed and what would change your next routing decision. Keep raw logs out of the repository.

## Handoff from each child

Return the branch and commit, files changed, commands and results, skipped checks, decisions, and anything still unverified. A reviewer returns evidence and a reproduction instead of product changes.
