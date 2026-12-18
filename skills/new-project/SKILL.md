---
name: new-project
description: Initialize a new project or bring an existing folder into a consistent layout with Git, agent instructions, local checks and a clear home for services and data.
---

# New project

## Choose a home

Find out how the project will run. A background service needs an always-on machine, a Linux toolchain may fit a Linux environment on a laptop, and native desktop work belongs on the target OS. Pick one primary checkout. Keep a single writer on each branch when switching machines.

## Create the smallest usable repository

1. Check whether the destination exists or is inside another repository. For an existing project, read its instructions and inspect its working tree. Preserve local changes, history, existing remotes and branch policy.
2. For a new project, confirm the author identity and use `git init -b main` in its own directory.
3. Adapt [the AGENTS.md template](templates/AGENTS.md) to the project. Replace every placeholder, remove irrelevant sections and keep one canonical instruction file.
4. Use [the line ending rules](templates/gitattributes) as `.gitattributes`. Check the impact before changing an existing project. Ignore build output, local settings and secret files. In a project using 1Password references, the relevant rules are

   ```gitignore
   .env
   .env.*
   !.env.op
   ```

   Only allow the exception for a reviewed file containing references alone.
5. Write a README with the purpose, prerequisites and shortest working example. Put project-only skills in the project's skill directory. Use the shared collection for procedures that apply across projects.

## Make it reproducible

- Run the documented setup and check commands from the project root. Verify the example. If the project is a skeleton, describe what is available today.
- For persistent services, identify where data survives a rebuild and how to stop the service. Keep access local unless broader exposure was requested.
- Inspect the files Git will include. Follow the Git workflow before committing. Create a remote only if authorized, default to private unless the owner chose public, then verify its visibility and the branch it received.
