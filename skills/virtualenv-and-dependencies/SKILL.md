---
name: virtualenv-and-dependencies
description: "Keep each project's dependencies isolated and reproducible."
---

# Virtual Environments and Dependencies

Keep each project's dependencies isolated and reproducible.

## Workflow

1. Create one virtual environment per project and activate it before installing anything.
2. Pin direct dependencies with versions you tested, and keep a lock or freeze file for full reproducibility.
3. Separate runtime dependencies from development tools so production installs stay small.
4. Recreate the environment from scratch on a clean machine or CI to prove the list is complete.
5. Upgrade one package at a time and run tests between upgrades, not all at once.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never hardcode secrets, tokens, or passwords in Python code or commit them to a repository; read them from the environment or a secret manager.
- Document what was actually done, with dates and versions, so results stay reproducible.
