---
name: python-cli-scripts
description: "Write command line scripts other people can run safely."
---

# Python CLI Scripts

Write command line scripts other people can run safely.

## Workflow

1. Use argparse with help text, sensible defaults, and clear error messages for bad input.
2. Return meaningful exit codes: 0 for success, nonzero for each failure class.
3. Make the script idempotent where possible so rerunning after a failure is safe.
4. Print progress to stderr and results to stdout so output can be piped.
5. Add a --dry-run flag for anything that deletes, sends, or overwrites.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never hardcode secrets, tokens, or passwords in Python code or commit them to a repository; read them from the environment or a secret manager.
- Document what was actually done, with dates and versions, so results stay reproducible.
