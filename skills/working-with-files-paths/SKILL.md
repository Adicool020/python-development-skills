---
name: working-with-files-paths
description: "Handle paths and encodings without platform surprises."
---

# Working with Files and Paths

Handle paths and encodings without platform surprises.

## Workflow

1. Use pathlib instead of string concatenation for paths.
2. Always open text files with an explicit encoding, usually utf-8.
3. Write to a temporary file then rename for atomic updates that never leave half files.
4. Resolve user supplied paths and check they stay inside the intended directory.
5. Stream large files line by line instead of reading everything into memory.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never hardcode secrets, tokens, or passwords in Python code or commit them to a repository; read them from the environment or a secret manager.
- Document what was actually done, with dates and versions, so results stay reproducible.
