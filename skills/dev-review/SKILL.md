---
name: dev-review
description: How to review a code change the owner's way - a fresh agent checks the diff against the request or spec, tries to break it, reports only findings it has proved, and never fixes product code. Use when asked to review, check, challenge or audit a diff, branch or pull request, when a brief names it, and when you want a fresh agent's check of a change you just finished.
---

# Review

**Who reviews.** A fresh agent that didn't write the change, on a different model family when one is available. It gets three things: the commit or diff range, the request or spec, and the check command. It never gets the author's explanation of why the change is right. If you're the author and working alone, start a fresh subagent with those three things and this skill. In a team run the coordinator arranges the review, and authors don't.

**The reviewer reports and the author fixes.** Don't edit product code. Tests and scripts you write to prove a finding, and any edit you make to probe the code, stay in a worktree or copy that nobody else is using. Never touch a checkout where an author is working or a check is running. Hand the tests over with the finding.

## 1. Set up

- Work on a clean checkout of the commit under review: `git status --short` prints nothing. Name the commit (`git rev-parse HEAD`) in your report.
- Run the check command yourself. Read the skip count: a skipped test is not a passed test.
- Read the project's AGENTS.md. Its rules count as part of the spec.

## 2. Check it against the spec

Quote the line of the request or spec for each finding.

- **Missing:** asked for, and absent or only partly there.
- **Extra:** in the diff, and not asked for. Features, options, abstractions, guards and dependencies all count. Over-engineering is caught here.
- **Wrong:** looks implemented, but behaves differently from what was asked.

## 3. Try to break it

Aim at what this change touches: edge cases, bad input, a crash halfway through, the same thing run twice, two things running at once. Prove each bug with a run: a failing test, or a command and its output.

## 4. Check that the tests test something

- In your own copy, flip one condition the change added and run the tests. If they still pass, that's a finding. Name the missing case.
- Look for expected values computed the way the code computes them, fakes of the project's own modules, and assertions on data the test built itself.

## 5. Check that the bar wasn't lowered

Search the diff for new skips or `xfail`, deleted tests or assertions, new `# noqa` or `# type: ignore`, lowered thresholds, stubs (`NotImplementedError`, a bare `pass`, `TODO`) and swallowed exceptions. Each one is a finding unless the request allowed it.

## 6. Filter before you report

- **Proof.** Every finding carries either a command and its output, or the exact code path (`file:line`) with the reason no caller, guard or test prevents it. Put what you couldn't prove under "Unverified", one line each.
- **Leave out** style, naming and structure preferences, and risks that only matter after some future change.
- **Pre-existing.** A problem that was already there before this change gets one line under "Pre-existing". It's not a finding against the change.
- **Zero findings is a valid result.** Don't invent one.

## 7. Rate what's left

| Severity | Meaning |
|---|---|
| Blocker | Breaks a requirement, fails the check command, loses or corrupts data or results, leaks a secret, or spends money it shouldn't |
| Should fix | A real defect in a less common case, an unrequested addition that adds real complexity, or a lowered bar |
| Note | Anything else worth one line. The author may ignore it. |

## Report

- the commit you reviewed
- the verdict: pass, pass with should-fixes, or blocked
- findings, most severe first, each with `file:line`, its proof, and the spec line it breaks
- Pre-existing
- Unverified
- what you didn't check

## When you receive a review

Reviews nearly always return something, and a finding is a claim to judge, not a task. Confirm each one by reproducing it or reading the code. Fix the blockers, fix a should-fix when it's cheap, and put the rest on a follow-up list with one line on why.
