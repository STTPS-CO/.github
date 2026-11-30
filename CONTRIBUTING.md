# Contributing

This guide applies to every STTPS-CO repository that does not publish its own `CONTRIBUTING.md`. A repository's own guide always takes precedence.

## Before you start

- You need access granted by an organisation admin; the default permission is none.
- Read the repository's README for setup, environment variables and checks.
- Never commit secrets, credentials, `.env` files or customer data.

## Workflow

1. Branch from `develop` with a type prefix: `feat/`, `fix/`, `docs/`, `chore/`, `perf/`.
2. Commit with [Conventional Commits](https://www.conventionalcommits.org), for example `fix(checkout): round split payments to the cent`.
3. Run the repository's lint, type check, tests and build locally.
4. Open a pull request into `develop`, complete the template and request review from a code owner.
5. Merge once CI is green and the pull request is approved. Authors cannot approve their own pull requests.
6. Releases go from `develop` to `main` through a `release/vX.Y.Z` pull request, merged with a merge commit. Merging to `main` deploys to production.

Versions follow [Semantic Versioning](https://semver.org). Record user-facing changes in `CHANGELOG.md` under `Unreleased`.

## Code of conduct

Everyone taking part follows our [Code of Conduct](CODE_OF_CONDUCT.md).
