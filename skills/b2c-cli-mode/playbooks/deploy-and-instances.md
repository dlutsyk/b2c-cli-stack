### Deploy and instances

**Resolve the target, then act. Ask before a write on staging or production.**

Cartridge deploys, code versions, jobs, sites and cartridge paths, instance files, and sandboxes.

1. Resolve the instance with `b2c setup inspect`. If it is unclear, read `skill://b2c-config`. State the instance and whether it is a sandbox, staging, or production.
2. Read the skill for the job, and only that one: `skill://b2c-code` (upload, versions, activation), `skill://b2c-job` (run and monitor jobs), `skill://b2c-sites` (sites, cartridge path), `skill://b2c-webdav` (files), `skill://b2c-sandbox` (sandbox lifecycle).
3. Sandbox work proceeds. For staging or production, ask before you activate a code version, run a job, or delete a file or sandbox.
4. Verify after the action: list the code versions, the site's cartridge path, the job execution, or the files, and read the log for errors.

**Reply:** the target, the action, and the check that proves it.
