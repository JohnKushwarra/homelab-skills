# Homelab Skills

Eight skills I use to build software with coding agents. I keep the same instructions across my laptop and home server so a new agent knows how I want it to work, even when it starts with an empty chat.

**[Read the team workflow](skills/t3-team/SKILL.md)** · **[Try one skill](#try-one-skill)** · **[See the review checklist](skills/dev-review/SKILL.md)**

## How a change gets built

For a small fix, one agent writes the change and a fresh agent checks it. On larger jobs I ask one agent in T3 Code to coordinate the others. It agrees on the interfaces, gives each author a part to own and brings the work back together. Reviewers get the request and the diff without the author's explanation.

| Skill | What it changes |
| --- | --- |
| [`dev-align`](skills/dev-align/SKILL.md) | The agent looks up the facts first. I decide the tradeoffs that affect what gets built. |
| [`t3-team`](skills/t3-team/SKILL.md) | A coordinator assigns work, integrates the commits and checks the final result with independent agents. |
| [`dev-build`](skills/dev-build/SKILL.md) | An author starts with a failing check, builds in small steps and runs the result the way a user would. |
| [`dev-debug`](skills/dev-debug/SKILL.md) | The first deliverable is a command that reproduces the bug. The fix gets a regression test. |
| [`dev-review`](skills/dev-review/SKILL.md) | A fresh reviewer tries to break the change and reports findings with evidence. |

## Keeping projects consistent

| Skill | What it covers |
| --- | --- |
| [`new-project`](skills/new-project/SKILL.md) | Project setup, the [agent guide template](skills/new-project/templates/AGENTS.md) and a reproducible first run. |
| [`git-workflow`](skills/git-workflow/SKILL.md) | Author identity, staged changes, branch rules and moving work between machines. |
| [`secrets`](skills/secrets/SKILL.md) | How agents use credentials through a secret manager and keep values out of chat and Git. |

## Try one skill

Start with [dev-debug](skills/dev-debug/SKILL.md). Read it, then copy the entire `skills/dev-debug` directory into your agent's skills directory. For a repository that uses `.agents/skills`, the result is `.agents/skills/dev-debug/SKILL.md`. Check for an existing skill of the same name before copying. You can also give the file directly to an agent as instructions.

> Use dev-debug. An import loses a column whenever a quoted field contains a comma. Reproduce it with the smallest CSV you can, then fix it and keep the failing case as a test.

For a team run, keep the development skills together and invoke `t3-team` explicitly in T3 Code. It needs delegation tools and uses multiple agent sessions. The [routing notes](skills/t3-team/routing.md) explain how I choose who builds and who checks the result.

## About this edition

These are my own skills from my homelab. The four `dev-*` files are the instructions I use directly. I've adapted the other four for use outside my setup, leaving out machine configuration, personal account rules, private helper programs and run logs. There is no installer or background sync.

I change a rule when a real run shows me where the instructions fell short. When a test can catch the mistake, I prefer to add the test to the project.

The development workflow draws on ideas from [pstack](https://github.com/cursor/plugins/tree/dc596cc/pstack), [Addy Osmani's agent skills](https://github.com/addyosmani/agent-skills/tree/57d90c8) and [Matt Pocock's skills](https://github.com/mattpocock/skills/tree/b2fb441).
