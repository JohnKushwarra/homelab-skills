---
name: dev-build
description: How to build a code change the owner's way - a feature, one slice of a team task, a refactor or a bug fix. The smallest change that meets the goal, interfaces before code, test-first in small steps that each end green, and proof that it works before calling it done. Use before writing or changing code for anything beyond a trivial edit, and whenever a brief names it.
---

# Build

For any code change beyond a trivial edit. In a team run, your brief gives the goal, the files you own and the done bar, and this skill is how you get there. The project's AGENTS.md and your brief win where they differ from this.

## 1. Know the target

- **Goal.** Before touching code, write the goal and the smallest change that meets it, in two or three lines.
- **Done bar.** The bar in the brief or request is the whole bar. With none given, the bar is: the project's check command passes, the change has its own tests, and nothing is worse than before. Add no extra gates, options or polish above the bar.
- **Baseline.** Find the check command (your brief, AGENTS.md, the justfile). If it exists yet, run it before changing anything, and if it already fails, say so before you start.
- **Open choices.** Decide anything you can undo, and list what you chose in your report. Ask only when a choice is hard to undo and isn't yours: deleting data, spending money, changing something outside the task, or changing an interface other work depends on.

## 2. Shape before code

Do this when the change adds or changes something other code calls or reads: a function signature, a table, a file format, a CLI command. Skip it for a change inside one module.

- Write the interface first: the signatures, the data shapes, and which piece of code owns each piece of state.
- If two shapes look plausible, sketch both and pick the one whose callers need to know least.
- In a team run the spec's interfaces are fixed. If one is wrong, tell the coordinator. Don't work around it.

## 3. Small steps that end green

- One unit at a time: a failing test, the least code that passes it, the tests run, a commit. Every commit leaves your check passing: the one your brief names for your slice, or else the project's check command. Tests written ahead of code that another author hasn't landed yet are the one exception, and your report lists them.
- Start with the part most likely to sink the approach.
- If you've written about 100 lines without running anything, stop and run it.
- When something fails and the reason isn't obvious, switch to `dev-debug`.

## 4. Tests worth keeping

- Test behavior through the interface callers use, not private functions or internal calls.
- Expected values come from an independent source: a literal, a worked example, the spec. Never compute them the way the code does.
- Fake only the edges of the system: network APIs, the clock, randomness, subprocesses and containers. Use a real temporary file or database for the project's own storage, and never fake the project's own modules.
- See every test fail once for the right reason. A test that has only ever passed has proved nothing, so break the behavior and watch it fail.
- If no cheap, honest test exists, write none and say so in your report. That beats a test that can't fail.
- A skipped test is not a passed test. Read the skip count, and find out why anything skipped.

## 5. Keep it small

- Build what the request or spec asks for. Leave out options, config knobs, validators, retries, fallbacks and abstractions that nothing needs yet.
- One implementation doesn't need an interface in front of it. Write the concrete thing, and let a second real case earn the abstraction.
- Reuse or delete before you add. A helper that only passes a call along gets inlined.
- Handle errors where real failures happen: files, the network, subprocesses, user input. A check for a state that should never exist hides the bug that created it.
- Stay inside the task. When you see something else worth fixing, list it under "Noticed, not touched" and leave it.

## 6. Never lower the bar to get to green

When a check fails, fix the code. Each of these needs an OK from the owner or the coordinator, and a line in your report:

- skipping, deleting or weakening a test or an assertion
- silencing a checker (`# noqa`, `# type: ignore`, an ignore list)
- lowering a threshold or a limit
- leaving a stub, a `TODO` or a swallowed exception where working code should be

## 7. Prove it

- Run the full check command and read its output.
- Then run the real thing once, the way a user would: the command, the script, the request. Look at the actual result. "It compiles", "the tests pass" and "it should work" aren't proof.
- If you couldn't verify something, write "not verified" and why. Inconclusive is not a pass.

## 8. Report

In a team run, use the handoff report your brief asks for. Otherwise end with:

- what changed
- the proof: the commands you ran and what they printed
- choices you made
- what's not verified
- noticed, not touched
