---
name: dev-align
description: Settle what to build with the owner before building it - the agent looks up every fact itself, then puts only the owner's decisions to them, in rounds, each with a recommended answer, and writes down what was agreed. Use when the owner asks to plan, scope, align on or be grilled about a feature or change, and before a large task whose request leaves real decisions open. Not for work that already has a written spec.
---

# Align

Reach a shared understanding of what to build, then write it down. Facts are yours to find. Decisions are the owner's to make.

## 1. Read first

Read the request, the project's AGENTS.md, its spec and decision documents, and the code the change touches. Never ask the owner something you could look up.

## 2. Say it back

Write the goal in your own words in two or three lines, and what's out of scope.

## 3. Sort the open decisions

- **Ask** the ones that change what gets built and are the owner's to make: what the thing does, what it costs, what happens to data, trade-offs the owner cares about.
- **Decide the rest yourself,** taking the simplest option, and list them as "decided unless you object".

## 4. Ask in rounds

- A round holds every question that doesn't depend on an unanswered one. Number them.
- Give each a recommended answer, worded so that "yes" accepts it.
- Wait for the answers. The next round holds the questions those answers opened.
- Stop when nothing is left that would change what gets built. That's usually one or two rounds.

## 5. Write it down

Put a short spec where the project keeps its specs, or in your reply if it has no such place:

- the goal
- what a person can do when it's finished
- the done bar: the check command, and acceptance criteria that would fail today
- the interfaces and shared names: signatures, tables, config keys, commands
- what's out of scope
- the decisions and their reasons, added to the project's decision log if it has one

Leave out a file-by-file plan unless the work will be split among authors.

## 6. Confirm

Ask the owner to confirm the spec. If they asked only for a plan, stop there. If they asked for the work too, build it with `dev-build`. If it has parts that can proceed in parallel, tell the owner it suits `t3-team`.
