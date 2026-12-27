---
name: b2c-cli-mode
description: Router for work with the Salesforce B2C Commerce CLI (`b2c`). Matches a task to one playbook and names the few skills to read. Use for /b2c-cli-mode or when the session routing says so.
disable-model-invocation: true
---

# B2C CLI mode

Every skill of this plugin sets `disable-model-invocation: true`, so no skill description is in the session context. To use a skill, read `skill://<name>`. Read a file inside it at `skill://<name>/<path>`.

## Rules

- Project instructions win. `AGENTS.md`, `CLAUDE.md`, and the project's docs and rules override any skill. A skill that suggests a command the project forbids loses.
- Load in layers. Read the playbook first. Then read only the skills the current step needs. Open a skill's `references/` file only for the part you use. Never read a whole collection.
- Copy the playbook steps into the todo list. A step you skip stays in the list with a one-line `skip: <reason>`.
- Check access before the first call. The tool is the `b2c` CLI (`npx @salesforce/b2c-cli`). Without it, name the missing access and stop that line of work.
- Name the target before a write: instance, site, and whether it is a sandbox, staging, or production. Reads and sandbox work proceed. Ask before a write on staging or production: code activation, a job run, a data import, a deletion, or a change to a SLAS client. Investigation does not authorize a fix.
- Verify on the real artifact: the CLI output, the deployed endpoint, or the log after the run. Say what you did not verify.

## Playbooks

Match the task to one playbook and read `playbooks/<name>.md`.

| Task | Playbook |
| --- | --- |
| New setup, credentials, wrong target, or missing access | `setup-and-config` |
| Deploy code, run jobs, manage sandboxes, sites, or files | `deploy-and-instances` |
| A runtime error or wrong behavior on an instance, cause unknown | `instance-bug` |
| Site archives, object types, Page Designer content, SLAS clients | `site-data-and-access` |

No playbook fits: read `catalog.md` in this folder, pick the one closest skill, and read it.
