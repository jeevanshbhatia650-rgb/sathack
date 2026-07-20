# Contributing to OFFDOCK (RAMMesh)

Thank you for contributing to OFFDOCK!

## Development Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
```

## Running Tests

```bash
pytest
```

## Schema Contracts

All agent outputs are validated against JSON schemas in `contracts/`. If you change an agent payload, update the corresponding schema and verify tests pass.

## Pull Request Checklist

- Keep LLM guardrails strict — never bypass schema validation.
- Update relevant markdown guides under `docs/`.
- Use [Conventional Commits](https://www.conventionalcommits.org/).
