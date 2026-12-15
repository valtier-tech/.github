# Contributing to Valtier Technologies projects

## Branches
| Branch | Purpose | Deploys to |
| --- | --- | --- |
| `main` | Production. Protected. | Production |
| `develop` | Integration and staging. Protected. | Staging |
| `feature/<ticket>-<short-name>` | New work, from `develop` | - |
| `fix/<ticket>-<short-name>` | Bug fixes, from `develop` | - |
| `hotfix/<short-name>` | Urgent production fix, from `main`, merged back to both | - |

## Workflow
1. Open or pick an issue. Every change has an issue.
2. Branch from `develop`.
3. Commit using [Conventional Commits](https://www.conventionalcommits.org): `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`, `perf:`, `ci:`.
4. Open a pull request into `develop` using the template. CI must pass and one review is required.
5. Squash and merge. Delete the branch.
6. Releases: open a PR from `develop` to `main`, tag `vX.Y.Z`, update `CHANGELOG.md`.

## Code standards
- TypeScript strict, ESLint and Prettier clean, no `any` without a comment.
- No secrets, keys or client data in code, issues or PRs.
- Add or update tests for behaviour changes.
- Update docs and `.env.example` when configuration changes.
