# Contributing to LLMOps Compliance Engine

Thank you for your interest in contributing! Here's how to get started.

## Development Setup

```bash
git clone git@github.com:Harshal875/llmops-compliance-engine.git
cd llmops-compliance-engine
uv sync
```

## Branching Strategy

- `main` — stable, production-ready code
- `feature/<name>` — new features
- `fix/<name>` — bug fixes
- `docs/<name>` — documentation improvements

## Commit Convention

This project follows [Conventional Commits](https://www.conventionalcommits.org/):

| Prefix | Use case |
|--------|----------|
| `feat:` | New feature |
| `fix:` | Bug fix |
| `docs:` | Documentation only |
| `chore:` | Build/tooling/config changes |
| `refactor:` | Code restructuring, no behavior change |
| `test:` | Adding or updating tests |

## Pull Request Process

1. Fork the repository and create a feature branch.
2. Make your changes with appropriate commits.
3. Ensure all tests pass: `uv run pytest`
4. Open a pull request against `main` with a clear description.

## Code Style

- Follow [PEP 8](https://peps.python.org/pep-0008/) for Python code.
- Type hints are encouraged.
- Keep functions small and focused.
