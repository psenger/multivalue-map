# Contributing to `@psenger/multivalue-map`

Thank you for contributing. This guide is the operational contract for both
**human contributors** and **AI coding agents** working in this repository.

## Before you start

Read the repository entry points before making changes:

- [README.md](./README.md) — API usage and package overview (generated from
  [.README.md](./.README.md))
- [SECURITY.md](./SECURITY.md) — private vulnerability reporting policy
- [CLAUDE.md](./CLAUDE.md) — agent conventions and quick command reference
- [CHANGELOG.md](./CHANGELOG.md) — release history

No standalone `CODE_OF_CONDUCT.md` exists in this repository yet. Be
respectful, constructive, and direct in issues and pull requests.

## Raising issues and logging bugs

Use the GitHub issue templates in `.github/ISSUE_TEMPLATE/`:

- **Bugs:** [bug_report.yml](./.github/ISSUE_TEMPLATE/bug_report.yml) — include
  reproduction steps, expected vs actual behavior, Node.js/package version, and
  relevant logs or stack traces.
- **Features:** [feature_request.yml](./.github/ISSUE_TEMPLATE/feature_request.yml)
  — include the problem statement, proposed behavior, and acceptance criteria.
- **Security vulnerabilities:** **Do not open a public issue.** Follow
  [SECURITY.md](./SECURITY.md) and submit a private advisory (see also
  [security_vulnerability.yml](./.github/ISSUE_TEMPLATE/security_vulnerability.yml)).

## Feature and bug workflow

This repository has no `.github/CODEOWNERS` file yet; repository maintainers
review and approve pull requests.

- **New feature:** Raise a feature issue → align on scope with a maintainer →
  cut a branch from `dev` → implement with Jest tests (100% coverage) → open a
  PR targeting `dev` → pass CI and review → merge.
- **Bug fix:** Log a bug issue → reproduce with a failing test in
  `src/com/cngr/multivaluemap/index.spec.js` → cut a branch from `dev` → fix →
  verify lint, tests, and build → open a PR targeting `dev` → merge.
- **Release promotion:** Promote `dev` to `main` via pull request once changes
  are ready to release.

```mermaid
flowchart LR
  Issue["Issue raised"] --> Branch["Cut branch from dev"]
  Branch --> Impl["Implement + tests (100% coverage)"]
  Impl --> PR["Open PR to dev"]
  PR --> CI["CI: lint, test, build (Node 22 & 24)"]
  CI --> Review["Maintainer review & merge"]
  Review --> Cleanup["Auto-delete head branch"]
  Review --> Promote["Promote dev → main PR"]
  Promote --> Release["Version tag & npm package"]
```

## Branching strategy, cutting branches, and commits

**Branching model:** Release-branch / two-tier **GitFlow-lite** with two
long-lived branches:

- `dev` — active integration branch for feature, fix, and chore PRs.
- `main` — default branch and release branch (protected by an active GitHub
  ruleset).

### Cutting a branch

Always cut working branches from an up-to-date `dev`:

```bash
git checkout dev
git pull origin dev
git checkout -b feature/<issue-number>-brief-description
```

Use `fix/<issue-number>-brief-description` for bug fixes (matching
[CLAUDE.md](./CLAUDE.md)).

### Commit messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```text
feat(scope): short description

Longer explanation of what and why (not how).

Closes #N
```

Common types: `feat`, `fix`, `chore`, `docs`, `test`, `refactor`.

### GitHub merge and branch protection settings

Observed live repository settings:

- **Default branch:** `main`.
- **Allowed merge methods:** `merge`, `squash`, and `rebase` are all enabled on
  the repository and in the `main` ruleset.
- **`main` ruleset (active):** blocks branch deletion and force pushes,
  requires a pull request with **1 approving review**, dismisses stale reviews
  on push, and requires extra approval for unattributed changes. Repository
  admins have bypass permission.
- **Required status checks:** none are currently configured in the `main`
  ruleset, and `dev` currently has no branch protection or ruleset.
- **Branch cleanup on merge:** GitHub's native `delete_branch_on_merge` is
  `false`. Instead,
  [.github/workflows/delete-merged-branch.yml](./.github/workflows/delete-merged-branch.yml)
  automatically deletes merged PR head branches from this repository while
  explicitly skipping `dev`, `main`, and `master`.

## Getting started with development

### Prerequisites

- Node.js `>= 22` (see [.nvmrc](./.nvmrc) and `engines` in
  [package.json](./package.json))
- npm `>= 10`

### Local setup

```bash
git clone https://github.com/psenger/multivalue-map.git
cd multivalue-map
nvm use
npm ci
```

### Verify locally

```bash
npm run test:lint
npm test -- --ci
npm run build
```

When opening a pull request, fill out
[.github/PULL_REQUEST_TEMPLATE.md](./.github/PULL_REQUEST_TEMPLATE.md) and link
the issue (for example, `Closes #35`). Target `dev` for normal changes and
`main` only when promoting a release from `dev`.

## Agentic SDLC

This repository supports AI coding agents alongside human contributors:

- **Authoritative agent rules:** [CLAUDE.md](./CLAUDE.md) defines project
  conventions, commands, and constraints. Do not duplicate its contents here.
- **Local tool config:** `.claude/` holds local Claude settings.
- **Workflow phases:** **Plan** (read issue + existing code) → **Implement**
  (surgical edits on a branch cut from `dev`) → **Verify** (`npm run test:lint`,
  `npm test -- --ci`, `npm run build`) → **Review** (open PR for maintainer
  review).
- **Autonomous actions:** reading the repo, running local lint/test/build
  commands, editing scoped files on a feature/fix branch, and preparing PRs.
- **Human-gated actions:** approving and merging PRs to `main` (per the active
  ruleset), changing repository settings/rulesets, cutting releases (`npm
  version`), and publishing to npm.

## Specs and artifacts

- **PRDs and specs:** stored under `docs/` using `YYYY-MM-DD-<TYPE>-<slug>.md`
  (for example,
  [2026-05-16-PRD-dep-security-repo-maintenance.md](./docs/2026-05-16-PRD-dep-security-repo-maintenance.md)).
- **Lifecycle:** `draft → approved → implemented → archived`. Track active work
  via GitHub issues and link specs in PRs.
- **Committed vs gitignored:** source (`src/`), built bundle (`dist/`),
  generated `README.md`, and `docs/` are committed. `coverage/`,
  `node_modules/`, `.idea/`, logs, and `.env` files are gitignored (see
  [.gitignore](./.gitignore)).

## Documentation layout

- [.README.md](./.README.md) — **source template** for `README.md`. Edit this
  file and run `npm run docs` (via [build-readme.js](./build-readme.js)); never
  edit `README.md` directly.
- [README.md](./README.md) — generated landing page.
- [CHANGELOG.md](./CHANGELOG.md) — release notes (Conventional Commits style).
- [SECURITY.md](./SECURITY.md) — vulnerability disclosure policy.
- [CLAUDE.md](./CLAUDE.md) — AI agent instructions.
- `docs/` — PRDs (`YYYY-MM-DD-PRD-<slug>.md`) and generated API documentation
  assets (`docs/index.html`, `docs/assets/`).

## Testing, quality gates, and Definition of Done

### Testing approach and commands

This project uses **unit tests with Jest** (`jest.config.js`, `v8` coverage
provider) and **StandardJS** for linting (no semicolons, 2-space indent).

| Check | Command | Notes |
|---|---|---|
| Lint | `npm run test:lint` | Runs `standard --env jest "src/com/cngr/multivaluemap/*.js"` |
| Unit tests | `npm test -- --ci` | Runs Jest with verbose output and coverage on `src` |
| Coverage only | `npm run test:cover` | Runs `jest src --coverage` |
| Build & docs | `npm run build` | Cleans `coverage`/`dist`, runs [rollup.config.js](./rollup.config.js), then `npm run docs` |
| Audit | `npm audit` | Manual check for dependency vulnerabilities |

### CI gates

[.github/workflows/ci.yml](./.github/workflows/ci.yml) runs on `push` and
`pull_request` to `dev` and `main` (and `workflow_dispatch`) across Node.js
`22.x` and `24.x`:

1. `npm ci`
2. `npm run test:lint`
3. `npm test -- --ci`
4. `npm run build`

Note: `coverageThreshold` is currently commented out in
[jest.config.js](./jest.config.js), so 100% coverage is a policy requirement
verified in review rather than enforced by Jest exit code.

### Definition of Done (DoD)

- [ ] All changes are surgical and strictly scoped to the linked issue.
- [ ] `npm run test:lint` passes with no errors.
- [ ] All unit tests pass (`npm test -- --ci`) with 100% statement, branch,
  function, and line coverage.
- [ ] `npm run build` succeeds (bundle built via Rollup and `README.md`
  regenerated from `.README.md` if templates or JSDoc changed).
- [ ] Relevant documentation (`CHANGELOG.md`, `docs/`, or `.README.md`) is
  updated and maintained.
- [ ] CI passes on both Node.js `22.x` and `24.x`.
- [ ] PR uses [.github/PULL_REQUEST_TEMPLATE.md](./.github/PULL_REQUEST_TEMPLATE.md)
  and references the issue.

## Deployment, artifact storage, and distribution

- **Build artifact:** Rollup bundles `src/com/cngr/multivaluemap/index.js`
  into `dist/index.js` (CommonJS with sourcemap). Only `dist` is listed in
  `package.json` `"files"` for publishing.
- **Versioning:** Maintainers run `npm version <patch|minor|major>` on `main`:
  - `preversion` runs `npm test`.
  - `version` runs `npm run build && git add -A dist`.
  - `postversion` runs `git push && git push --tags && rm -rf build/temp`.
- **Distribution:** No automated publish/CD workflow exists in
  `.github/workflows/`. Releases are published manually as
  `@psenger/multivalue-map` to the npm registry and tagged in Git (for example,
  `v1.2.1`). Update [CHANGELOG.md](./CHANGELOG.md) before cutting a release.
