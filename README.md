# b2c-cli-stack

An omp and Claude Code plugin that gives the agent the Salesforce B2C Commerce CLI skills without loading them into the session context.

## How it works

- Every skill sets `disable-model-invocation: true`. omp lists no skill description in the system prompt. Their descriptions would otherwise cost context in every session.
- The extension in `omp/index.mjs` adds one short instruction (`omp/routing.md`, 856 characters) to the main agent. It says: for `b2c` CLI work, read `skill://b2c-cli-mode`.
- `skills/b2c-cli-mode` is the router. It holds the rules and a table of 4 playbooks in `playbooks/`: `setup-and-config`, `deploy-and-instances`, `instance-bug`, and `site-data-and-access`. Each playbook is a short list of steps that names the skills to read, in order.
- The agent reads a skill by URL (`skill://<name>`, `skill://<name>/references/<file>.md`) only when a step needs it.
- `skills/b2c-cli-mode/catalog.md` lists every skill with a one-line summary. It is the fallback when no playbook fits.
- In Claude Code, the hook in `hooks/hooks.json` does the same job as the omp extension. At session start it prints the skills directory and `claude/routing.md`. Claude Code has no `skill://` URLs, so the routing text maps `skill://<name>` to `<skills dir>/<name>/SKILL.md` for the Read tool.

## Contents

- 16 of the 28 skills from the `b2c-cli` collection of [SalesforceCommerceCloud/b2c-developer-tooling](https://github.com/SalesforceCommerceCloud/b2c-developer-tooling), pinned in `.upstream-sha`.
- Left out of `b2c-cli`: `am`, `bm-users-roles`, `cap`, `cip`, `ecdn`, `import-set-migrations`, `metrics`, `mrt`, `project`, `replication`, `setup`, `storefronts`. The list is `EXCLUDED` in `scripts/sync-upstream.mjs`.
- Not included: the other upstream collections (`b2c`, `b2c-ops`, `b2c-agentic`, `storefront-next`, the MCP skills, `cap-dev`).
- Some vendored skills link to left-out skills or to skills from those collections. The sync script removes those mentions (the list is in `scripts/references.mjs`), so every `skill://` URL here resolves. If upstream adds a new one, `check.mjs` fails until you add it to the list.
- The skills are flat: `skill://b2c-code`, not `skill://b2c-cli/b2c-code`.
- The skill names do not collide with b2c-stack, so you can install both.

## Install in omp

```
omp plugin marketplace add dlutsyk/b2c-cli-stack
omp plugin install b2c-cli-stack@b2c-cli-stack
```

Start a new session. To run a local clone instead, use `omp plugin link /path/to/b2c-cli-stack`. Remove one of the two before you add the other, because both have the package name `b2c-cli-stack`.

Do not install the upstream `b2c-cli` plugin next to this one. It loads every description into the context, and the skill names collide.

## Install in Claude Code

```
/plugin marketplace add dlutsyk/b2c-cli-stack
/plugin install b2c-cli-stack@b2c-cli-stack
```

Or from the shell:

```
claude plugin marketplace add dlutsyk/b2c-cli-stack
claude plugin install b2c-cli-stack@b2c-cli-stack
```

Start a new session. You can start the router with `/b2c-cli-stack:b2c-cli-mode`.

## Update from upstream

```
git clone --depth 1 https://github.com/SalesforceCommerceCloud/b2c-developer-tooling /tmp/b2c-up
node scripts/sync-upstream.mjs /tmp/b2c-up
node scripts/check.mjs
```

The sync script replaces every vendored skill, so do not edit them by hand. Put your own guidance in `skills/b2c-cli-mode`. A new skill in the upstream `b2c-cli` collection appears in `catalog.md` at once. Add it to a playbook if a step needs it.

## Check

```
node scripts/check.mjs
```

It checks the frontmatter of every skill, that every `skill://` reference in the skills and the routing files resolves, that the playbook table matches the files, and that the catalog lists every skill.

## License

Apache-2.0. See `LICENSE` and `NOTICE.md`.
