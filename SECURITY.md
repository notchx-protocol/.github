# Security policy

## Reporting a vulnerability

Please do not open a public issue for security problems. Report them privately through GitHub: **Security → Report a vulnerability** on the affected repository. We aim to acknowledge reports within 72 hours and will keep you updated until the issue is resolved.

## Scope

All repositories in the [notchx-protocol](https://github.com/notchx-protocol) organization and the services at notchx.site.

## Handling of secrets

- API keys live only in server environments, never in client bundles, repositories, logs or pull requests.
- Commits are scanned for secrets locally and in CI.
- A leaked key is rotated first, then removed from history.
