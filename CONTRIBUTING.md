# Contributing to prompt-library

We maintain versioned prompt patterns for production AI workflows.

## Code of conduct

This project follows the Contributor Covenant 2.1. See CODE_OF_CONDUCT.md.

## Local setup

Clone the repo and set up the Python environment:

```bash
git clone https://github.com/ai-native-agency/prompt-library.git
cd prompt-library
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env
```

The Python loader and schema tools are now available.

## Running tests

Run the full suite before opening a PR:

```bash
pytest --cov=prompt_library --cov-fail-under=80
```

Schema validation and golden-set tests must pass. Coverage target is 80%.

## Pull request convention

Use branch names `feat/<slug>`, `fix/<slug>`, or `docs/<slug>`.  
Write commit messages in Conventional Commits style (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`).  
Every PR requires a description, a linked issue when applicable, and a passing CI run. Limit each PR to one logical change.

## Reporting issues

Open an issue on GitHub Issues. Include reproduction steps, the library version, and your environment.

## License

By contributing, you agree your contributions are licensed under Apache 2.0.
