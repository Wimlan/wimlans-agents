---
name: user-usage-docs
description: Write and update end-user documentation in docs/usage covering installation, configuration, common tasks, command or API reference, and troubleshooting. Use when user-facing behavior changes or when asked to document how to use the project.
---

# User Usage Documentation

## When to use

- Asked to document how someone uses the project.
- A change alters installation steps, configuration keys, commands, options, outputs, or error messages.
- Support questions repeat and the answer is not written down.

## Target structure

Keep user-facing documentation in the repository, versioned with the behavior it
describes. Follow the existing layout; for new usage documentation, use:

```
docs/usage/
  README.md            # who this is for, and a quick start
  getting-started.md   # prerequisites, install, first successful run
  configuration.md     # every setting: name, type, default, effect
  tasks/               # one file per common task, written as step-by-step guides
  reference.md         # commands, flags, endpoints, or public API
  troubleshooting.md   # symptom -> cause -> fix
```

Create only the files the project needs.

## Workflow

1. **Discover the user surface.** Read the README, CLI help output, public API or route
   definitions, config schema, and example files. Read internal implementations only
   when needed to verify user-visible behavior.
2. **Verify by running.** Run install steps and examples where the environment allows.
   Use an isolated test environment for installation or state-changing examples.
   Do not change a shared machine or external service without explicit approval.
   Record the exact command and output you observed. If you cannot run something, mark it
   `TODO(verify)`.
3. **Write for the task.** Organize around what the user wants to do, not around the code layout.
4. **Cross-check.** Confirm every flag, key, default, and endpoint against the code or schema.
5. **Update the index.** Keep the usage index (by default `docs/usage/README.md`)
   linking to every page and update the repository README link when needed.
6. **Report.** List changed files, unverified steps, and any behavior that seems unintended.

## Writing rules

- Use second person and imperative steps ("Run ...", "Open ...").
- State prerequisites at the top of each task.
- Show a complete, copy-pasteable example, then explain the important parts.
- Give the expected result after each step so readers know they are on track.
- Document defaults and units explicitly.
- Keep internal design out of usage docs. Link to `docs/architecture` only when needed.

## Configuration entry format

```markdown
### `log_level`

- Type: string (`debug` | `info` | `warn` | `error`)
- Default: `info`
- Environment variable: `APP_LOG_LEVEL`

Controls the minimum severity written to the log. Set `debug` to see request tracing.
```

## Troubleshooting entry format

```markdown
### Error: `ECONNREFUSED 127.0.0.1:5432`

**Cause:** The database is not running or the port in `configuration.md` is wrong.

**Fix:**
1. Start the database service.
2. Confirm `DB_PORT` matches the running instance.
```

## Quality checklist

- Every command and config key exists in the code.
- Every example was run, or is marked `TODO(verify)`.
- Defaults match the code.
- No internal-only steps, secrets, or personal paths.
- All internal links resolve.
