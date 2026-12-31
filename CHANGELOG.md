# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.2.3] - 2026-12-31

### Security

- Bumped `js-yaml` from `4.3.2` to `4.3.3` (#38)
- Bumped `glob` from `15.0.9` to `15.0.20` (#39)

## [1.2.2] - 2026-12-31

### Changed

- Renamed `.github/workflows/test.yml` to `.github/workflows/ci.yml` with standardized `CI` naming, `dev` + `main` triggers, `permissions: contents: read`, npm caching, and lint/test/build steps (#35, #36)
- Added `.github/workflows/delete-merged-branch.yml` to automatically delete merged PR head branches while protecting `dev`, `main`, and `master` (#35, #36)
- Updated `CONTRIBUTING.md` with full SDLC, branching, agentic workflow, and DoD guidance (#35, #36)

### Security

- Bumped `minimatch` from `11.0.19` to `11.0.31` (#34)

## [1.2.1] - 2026-12-20

### Security

- Resolved all critical and high severity Dependabot security alerts across devDependencies (#31, #32, #33)
- Upgraded transitive devDependencies: `@babel/core` (`7.29.21`), `baseline-browser-mapping` (`2.11.45`), `brace-expansion` (`1.1.22` / `5.1.6`), `browserslist` (`4.29.6`), `cross-spawn` (`7.1.2`), `handlebars` (`4.7.10`), `js-yaml` (`3.15.2` / `4.3.2`), `linkify-it` (`5.0.4`), `markdown-it` (`14.3.4`), `minimatch` (`11.0.19`), `rimraf` (`6.1.5`), and `semver` (`6.3.2` / `7.8.6`)
- Added `overrides` for `gray-matter` (`^4.0.3`) in `package.json` to remove vulnerable `toml@2.3.6` and deprecated `coffee-script`

## [1.2.0] - 2026-05-17

### Added

- `CLAUDE.md` with project-specific Claude Code guidelines
- `SECURITY.md` with private vulnerability disclosure policy (GitHub Security Advisories)
- `CONTRIBUTING.md` with fork/branch/commit/PR contribution workflow
- GitHub issue templates: bug report, feature request, security vulnerability
- GitHub PR template
- `workflow_dispatch` trigger on CI workflow for manual runs

### Changed

- Minimum Node.js engine bumped from `>=10` to `>=22` LTS
- `.nvmrc` updated from `v15.10.0` to `v22`
- `jest` upgraded ^27 → ^29, `@types/jest` ^26 → ^29
- `rollup` upgraded ^2 → ^4, `@rollup/plugin-commonjs` ^19 → ^29
- `rimraf` upgraded ^3 → ^6
- `standard` upgraded ^16 → ^17
- `@psenger/markdown-fences` upgraded ^1.0.1 → ^1.2.0
- CI matrix updated from Node 15.x to Node 22.x and 24.x
- `actions/checkout` and `actions/setup-node` upgraded to v6
- Coverage upload migrated from deprecated `codecov` CLI to `codecov/codecov-action@v4`
- README rewritten: centered header, live CI/npm/node/license badges, improved description, development section, closing footer

### Removed

- `codecov` CLI devDependency (deprecated; replaced by CI action)
- Internal deployment notes from README (moved out of public documentation)

## [1.1.2] - 2021-08-11

- Initial tracked release

[unreleased]: https://github.com/psenger/multivalue-map/compare/v1.2.3...HEAD
[1.2.3]: https://github.com/psenger/multivalue-map/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/psenger/multivalue-map/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/psenger/multivalue-map/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/psenger/multivalue-map/compare/v1.1.2...v1.2.0
[1.1.2]: https://github.com/psenger/multivalue-map/releases/tag/v1.1.2
