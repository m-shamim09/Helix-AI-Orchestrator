# Security Policy

## Supported Versions

| Version | Supported |
|:---|:---|
| `main` (latest) | ✅ Active Support |
| `develop` | ⚠️ Pre-release |
| Older branches | ❌ No Support |

## Reporting a Vulnerability

We take the security of Helix AI Orchestrator seriously. If you discover a security vulnerability, please follow responsible disclosure practices.

### Do NOT

- Open a public GitHub issue for security vulnerabilities.
- Disclose the vulnerability publicly before a fix is available.

### Do

1. **Email**: Send a detailed report to **security@helix.dev**
2. **Include**:
   - A description of the vulnerability and its potential impact.
   - Steps to reproduce the issue.
   - Any proof-of-concept code (if applicable).
   - Your contact information for follow-up.

### Response Timeline

| Stage | SLA |
|:---|:---|
| Acknowledgement | Within **48 hours** |
| Initial Assessment | Within **5 business days** |
| Fix / Mitigation | Within **30 days** (severity-dependent) |
| Public Disclosure | After fix is released and deployed |

### Scope

The following areas are in scope:

- All code in the `src/` directory.
- Configuration files and secrets handling.
- Docker images and build scripts.
- API endpoints and authentication mechanisms.

### Out of Scope

- Third-party dependencies (report upstream to the relevant maintainer).
- Social engineering attacks.
- Denial of service attacks.

## Security Best Practices for Users

- **Never commit API keys** (`OPENAI_API_KEY`, `HUGGINGFACE_ACCESS_TOKEN`) to version control.
- Use environment variables or a `.env` file (included in `.gitignore`) for sensitive credentials.
- Run Docker containers with the **least-privilege principle**.
- Keep dependencies up to date: `pip install --upgrade -r requirements.txt`.

## Acknowledgements

We gratefully acknowledge security researchers who responsibly disclose vulnerabilities. Contributors will be credited in release notes (with their permission).
