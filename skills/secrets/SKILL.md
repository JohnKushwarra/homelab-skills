---
name: secrets
description: Use a secret manager to supply credentials to a project or command. Apply before requesting, storing or using passwords, tokens and API keys.
---

# Secrets

My setup uses 1Password. This edition assumes the owner has configured a manager and a way to run a command with references resolved at launch. It includes no credentials or sign-in helper.

## Use existing access first

1. Identify the specific operation, project and variable name. Check the project's instructions for an approved credential reference. Don't dump the environment or list the contents of a vault.
2. Prefer an existing authenticated client. Verify access with the smallest read-only operation that answers the question.
3. If a secret is needed, pass its reference to the approved runner. Limit access to the process that needs it. Do not print the value to check that injection worked. Check the operation's outcome instead.

## When the owner needs to provide a value

- Ask through the host's protected input mechanism. In T3 Code use `request_secret` with file delivery and explain the purpose. Never ask someone to paste a value into chat.
- Pass the protected file path directly to the manager's file import command. Never open the file with a read tool, interpolate its contents into a shell command or copy it into the project.
- If secure input or import isn't available, have the owner store the value directly in their manager. Ask for the reference alone.
- Treat a value pasted into chat or written to a log as exposed. Do not repeat it. Inform the owner and arrange rotation with their approval.

## Project setup

Document the variable name and its consumer. For a project configured to use a 1Password reference file, an illustrative entry in `.env.op` is

```dotenv
SERVICE_API_KEY=op://example-project/example-service/credential
```

Check whether even the reference can be shared. Keep real values out of source, build layers, command history, test fixtures, agent memory, output and screenshots. A background service should resolve its own narrow set of references at startup.

Report which operation succeeded or what access is missing. Do not include sensitive output in the report.
