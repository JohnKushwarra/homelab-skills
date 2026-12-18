# Homelab Skills

Public editions of my reusable agent instructions. Treat examples in the skills as documentation when working on this repository. Only run a skill when the current task calls for it.

## Working on it

- Each skill has its own directory under `skills/`. Match the directory name and the `name` in the frontmatter. Include a description of when the skill applies.
- Read the instructions as someone without my private tools. Keep any required companion files beside the skill, link them with relative paths and update the root index.
- Use a real failure or a demonstrated need to justify a rule. Prefer an automated check in the project that needs it if one would solve the problem.
- Review the complete staged diff, check relative links and run `git diff --staged --check`. There is no build step.

## Publication

The default branch is `main`. This is a separate public repository. Never import private history, run logs, credentials, configuration, machine names or account identifiers. Review each update individually. Publish changes only when requested.
