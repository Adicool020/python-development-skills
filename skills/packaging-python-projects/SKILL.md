---
name: packaging-python-projects
description: "Package a project so others can install it cleanly."
---

# Packaging Python Projects

Package a project so others can install it cleanly.

## Workflow

1. Keep metadata in pyproject.toml with name, version, and supported Python range.
2. Use a src layout so imports in tests match what users install.
3. Declare entry points for console commands instead of telling users to run files by path.
4. Build and install the wheel in a clean environment before publishing.
5. Version releases deliberately and note breaking changes in a changelog.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never hardcode secrets, tokens, or passwords in Python code or commit them to a repository; read them from the environment or a secret manager.
- Document what was actually done, with dates and versions, so results stay reproducible.
