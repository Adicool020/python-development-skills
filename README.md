# python-development-skills

Practical Python development skills: virtual environments, type hints, error handling, packaging, and scripts that survive being run twice. Written from hands-on practice; honest scope, no inflated claims.

## Skills

| Skill | What it covers |
|---|---|
| [virtualenv-and-dependencies](skills/virtualenv-and-dependencies/SKILL.md) | Keep each project's dependencies isolated and reproducible. |
| [type-hints-that-help](skills/type-hints-that-help/SKILL.md) | Use type hints where they catch real mistakes, not everywhere for show. |
| [python-error-handling](skills/python-error-handling/SKILL.md) | Handle errors so failures are visible and recoverable. |
| [dataclasses-and-models](skills/dataclasses-and-models/SKILL.md) | Model records explicitly instead of passing loose dicts around. |
| [python-cli-scripts](skills/python-cli-scripts/SKILL.md) | Write command line scripts other people can run safely. |
| [working-with-files-paths](skills/working-with-files-paths/SKILL.md) | Handle paths and encodings without platform surprises. |
| [python-testing-pytest](skills/python-testing-pytest/SKILL.md) | Write tests that fail for the right reason. |
| [packaging-python-projects](skills/packaging-python-projects/SKILL.md) | Package a project so others can install it cleanly. |
| [python-performance-profiling](skills/python-performance-profiling/SKILL.md) | Find the slow part with evidence before optimizing. |

## Use

Each skill is a self-contained `SKILL.md` playbook. Load the one matching your task, follow its workflow, and apply its falsifiers before claiming a result.

## Safety

Never hardcode secrets, tokens, or passwords in Python code or commit them to a repository; read them from the environment or a secret manager.

## License

MIT. See [LICENSE](LICENSE).
