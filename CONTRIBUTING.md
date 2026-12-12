# Contributing to NotchX

Thanks for helping. This guide applies to every repository in the NotchX organization unless a repository has its own.

## Workflow

1. **Start from an issue.** Open or pick an issue and label it with one `type:` label and one `area:` label (add a `priority:` label when it matters).
2. **Branch** from `main` using `<type>/<issue-number>-<short-name>`, for example `feat/12-grade-endpoint`.
3. **Commit in small steps** using [Conventional Commits](https://www.conventionalcommits.org/): `feat(api): add grade endpoint`. Hooks check the format locally.
4. **Open a pull request** with the same labels as the issue and `Closes #<issue>` in the description. CI must be green.
5. **Squash merge.** The pull request title becomes the commit on `main`, so write it as a Conventional Commit too.

## Quality bar

- Type-safe code with no `any`, `@ts-ignore` or disabled lint rules without a written reason
- Tests next to the change: unit tests for logic, integration tests for boundaries, a regression test for every bug fix
- No secrets in code, logs, tests or pull requests. Keys live in `.env` locally and in the hosting provider's secret store in production
- Keep pull requests focused: one concern per pull request

## Reporting bugs and security issues

- Bugs: open an issue with steps to reproduce, the expected result and the actual result.
- Security issues: report privately through **Security → Report a vulnerability** on the affected repository. Do not open a public issue.
