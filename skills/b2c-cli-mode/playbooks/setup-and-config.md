### Setup and config

**Fix the target first. A wrong target makes every later result wrong.**

A first setup, credentials, wrong target, or missing access for the `b2c` CLI or a sandbox.

1. Credentials, instances, and defaults: read `skill://b2c-config`. Inspect the configuration with masked output. Never print a secret.
2. A full sandbox or realm setup: read `skill://b2c-setup`.
3. Confirm with `b2c setup inspect` that the resolved target is the one the user means.

**Reply:** the resolved target, what you configured, and the access that is still missing.
