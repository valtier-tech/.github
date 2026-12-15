# Contributing to Valtier Technologies projects

We run on GitHub Free, so protection comes from **access levels and a fork-and-pull-request workflow**, not paid branch rules.

## Who can do what
| Team | Access | What they do |
| --- | --- | --- |
| `core` | Admin | Review and merge pull requests, releases, secrets, deployments |
| `developers` | Triage (read) | Fork the repo, work in their fork, open pull requests, manage issues |
| Client-specific freelancers | Added to one repo only | Same as developers, for that client's repo only |

Developers **cannot push** to `main` or `develop` in Valtier repos. Only `core` merges.

## Branches (in the Valtier repo)
| Branch | Purpose | Deploys to |
| --- | --- | --- |
| `main` | Production | Production |
| `develop` | Integration and staging | Staging |

## Developer workflow (fork and pull request)
1. Pick or open an issue. Every change has an issue.
2. **Fork** the repo (your fork stays private and is removed automatically if your access ends).
3. In your fork, branch from `develop`: `feature/<issue>-<short-name>` or `fix/<issue>-<short-name>`.
4. Commit using [Conventional Commits](https://www.conventionalcommits.org): `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`, `perf:`, `ci:`.
5. Keep your fork in sync (`Sync fork` button, or `git fetch upstream && git rebase upstream/develop`).
6. Open a pull request **into `develop`** of the Valtier repo using the template. CI runs after a `core` member approves the workflow run.
7. A `core` member reviews, then **squash and merges**.

## Core workflow
- Review every pull request; check CI, the checklist and that no secrets are committed.
- Never commit straight to `main`. Release by opening a PR from `develop` to `main`, then tag `vX.Y.Z` and update `CHANGELOG.md`.
- Hotfix: branch `hotfix/<name>` from `main`, PR into `main`, then merge `main` back into `develop`.

## Code standards
- TypeScript strict, ESLint and Prettier clean, no `any` without a comment.
- No secrets, keys or client data in code, issues or PRs. Use `.env` locally and GitHub repository secrets for CI.
- Add or update tests for behaviour changes.
- Update docs and `.env.example` when configuration changes.

## Access hygiene
- Freelancers get access to the specific client repo only, never the whole organisation.
- Remove access the day a project ends.
- Two-factor authentication is required for all members.
