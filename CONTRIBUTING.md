# Contributing to Helix AI Orchestrator

Thank you for your interest in contributing! We welcome bug reports, feature requests, documentation improvements, and code contributions.

## Getting Started

1. **Fork** the repository on GitHub.
2. **Clone** your fork locally: `git clone https://github.com/your-username/helix.git`
3. **Create a branch**: `git checkout -b feature/your-feature-name`
4. **Make your changes** and write tests where applicable.
5. **Run the linter**: `black src/ && flake8 src/`
6. **Push** your branch and open a **Pull Request** against `main`.

## Code Style

- Python: [Black](https://github.com/psf/black) (line length 88) + [flake8](https://flake8.pycqa.org/)
- Imports: [isort](https://pycqa.github.io/isort/)
- TypeScript/React (UI): [ESLint](https://eslint.org/) + [Prettier](https://prettier.io/)

## Pull Request Guidelines

- Keep PRs focused on a single concern.
- Reference the relevant issue number in your PR description (e.g., `Closes #42`).
- Ensure all CI checks pass before requesting review.
- Add or update documentation for any user-facing changes.

## Reporting Bugs

Open an issue and include:
- A clear, descriptive title.
- Steps to reproduce the issue.
- Your OS, Python version, and GPU/VRAM info.
- Relevant log output or error tracebacks.

## Security Vulnerabilities

Do **not** open a public issue for security vulnerabilities. See [SECURITY.md](SECURITY.md) for responsible disclosure guidelines.

## Code of Conduct

All contributors are expected to adhere to our [Code of Conduct](CODE_OF_CONDUCT.md).
