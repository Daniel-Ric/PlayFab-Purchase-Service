# Changelog

## 2.3.5 (2026-12-28)

### Dependencies

| Package | Previous | Updated |
| --- | --- | --- |
| `axios` | `1.22.0` | `1.23.0` |
| `lru-cache` | `11.6.0` | `11.6.6` |

[Full changelog](https://github.com/Daniel-Ric/PlayFab-Purchase-Service/compare/v2.3.4...v2.3.5) · [API documentation](https://github.com/Daniel-Ric/PlayFab-Purchase-Service/blob/v2.3.5/README.md)

## 2.3.4 (2026-12-15)

### Dependencies

| Package | Previous | Updated |
| --- | --- | --- |
| `express-rate-limit` | `8.7.5` | `8.7.6` |
| `helmet` | `8.3.0` | `9.0.0` |
| `lru-cache` | `11.5.4` | `11.6.0` |

[Full changelog](https://github.com/Daniel-Ric/PlayFab-Purchase-Service/compare/v2.3.3...v2.3.4) · [API documentation](https://github.com/Daniel-Ric/PlayFab-Purchase-Service/blob/v2.3.4/README.md)

## 2.3.3 (2026-12-12)

### Dependencies

| Package | Previous | Updated |
| --- | --- | --- |
| `axios` | `1.21.0` | `1.22.0` |
| `dotenv` | `18.0.9` | `18.0.10` |
| `express-rate-limit` | `8.7.2` | `8.7.5` |
| `joi` | `18.3.1` | `18.3.2` |
| `lru-cache` | `11.5.3` | `11.5.4` |

[Full changelog](https://github.com/Daniel-Ric/PlayFab-Purchase-Service/compare/v2.3.2...v2.3.3) · [API documentation](https://github.com/Daniel-Ric/PlayFab-Purchase-Service/blob/v2.3.3/README.md)

## 2.3.2 (2026-12-12)

### Security

- Update transitive dependencies to resolve audit findings

### Documentation

- Explain preview testing and stable promotion

### Build and maintenance

- Publish grouped release notes for preview and stable channels

### Dependencies

| Package | Previous | Updated |
| --- | --- | --- |
| `axios` | `1.18.1` | `1.21.0` |
| `chalk` | `5.6.2` | `6.0.1` |
| `compression` | `1.8.1` | `1.8.2` |
| `dotenv` | `17.4.2` | `18.0.9` |
| `express` | `5.2.1` | `5.3.0` |
| `express-rate-limit` | `8.6.0` | `8.7.2` |
| `joi` | `18.2.3` | `18.3.1` |
| `lru-cache` | `11.5.2` | `11.5.3` |

[Full changelog](https://github.com/Daniel-Ric/PlayFab-Purchase-Service/compare/v2.3.1...v2.3.2) · [API documentation](https://github.com/Daniel-Ric/PlayFab-Purchase-Service/blob/v2.3.2/README.md)

## 2.3.1 (2026-07-30)

### Summary

- Change type: Repository update
- Main change: PlayPurchase - Add repository community files (a0e262e)
- Impact: Repository update with a small change footprint across repository files.
- Bump reason: patch-level repository update

### Changed Areas

- Repository files: 2 files: CODE_OF_CONDUCT.md, CONTRIBUTING.md
- Security documentation: 1 file: SECURITY.md

### Release Metrics

- Version bump: patch
- Files changed: 3
- Line changes: +174 / -1
## 2.3.0 (2026-07-30)

### Summary

- Change type: CI and automation
- Main change: PlayPurchase - Standardize GitHub workflows (190dc1c)
- Impact: CI and automation with a medium change footprint across CI and release automation.
- Bump reason: medium change footprint (4 files, 199 total line changes)

### Changed Areas

- GitHub configuration: 1 file: .github/dependabot.yml
- GitHub workflows: 3 files: .github/workflows/automated-version-tags.yml, .github/workflows/ci.yml, plus 1 more

### Release Metrics

- Version bump: minor
- Files changed: 4
- Line changes: +83 / -116
## 2.2.7 (2026-07-20)

### Summary

- Change type: Maintenance
- Main change: bump helmet from 8.2.0 to 8.3.0 (73b0d4c)
- Impact: Maintenance with a small change footprint across project dependencies.
- Bump reason: patch-level repository update

### Changed Areas

- Dependencies: 2 files: package-lock.json, package.json

### Notable Changes

- Bumps [helmet](https://github.com/helmetjs/helmet) from 8.2.0 to 8.3.0.
- [Changelog](https://github.com/helmetjs/helmet/blob/main/CHANGELOG.md)
- [Commits](https://github.com/helmetjs/helmet/compare/v8.2.0...v8.3.0)
- --

### Release Metrics

- Version bump: patch
- Files changed: 2
- Line changes: +5 / -5

## 2.2.8 (2026-07-20)

### Summary

- Change type: Maintenance
- Main change: Merge (4ceea02)
- Impact: Maintenance with a small change footprint across project dependencies.
- Bump reason: patch-level repository update

### Changed Areas

- Dependencies: 2 files: package-lock.json, package.json

### Notable Changes

- chore(deps): bump helmet from 8.2.0 to 8.3.0

### Release Metrics

- Version bump: patch
- Files changed: 2
- Line changes: +5 / -5
## 2.2.3 (2026-07-20)

### Summary

- Change type: Maintenance
- Main change: bump joi from 17.13.3 to 18.2.3 (2709f90)
- Impact: Maintenance with a small change footprint across project dependencies.
- Bump reason: patch-level repository update

### Changed Areas

- Dependencies: 2 files: package-lock.json, package.json

### Notable Changes

- Bumps [joi](https://github.com/hapijs/joi) from 17.13.3 to 18.2.3.
- [Commits](https://github.com/hapijs/joi/compare/v17.13.3...v18.2.3)
- --
- updated-dependencies:

### Release Metrics

- Version bump: patch
- Files changed: 2
- Line changes: +60 / -37

## 2.2.4 (2026-07-20)

### Summary

- Change type: Maintenance
- Main change: Merge (48311ee)
- Impact: Maintenance with a small change footprint across project dependencies.
- Bump reason: patch-level repository update

### Changed Areas

- Dependencies: 2 files: package-lock.json, package.json

### Notable Changes

- chore(deps): bump joi from 17.13.3 to 18.2.3

### Release Metrics

- Version bump: patch
- Files changed: 2
- Line changes: +60 / -37
## 2.2.1 (2026-07-20)

### Summary

- Change type: CI and automation
- Main change: bump actions/checkout from 6 to 7 (b8b3339)
- Impact: CI and automation with a small change footprint across CI and release automation.
- Bump reason: patch-level repository update

### Changed Areas

- GitHub workflows: 1 file: .github/workflows/automated-version-tags.yml

### Notable Changes

- Bumps [actions/checkout](https://github.com/actions/checkout) from 6 to 7.
- [Release notes](https://github.com/actions/checkout/releases)
- [Changelog](https://github.com/actions/checkout/blob/main/CHANGELOG.md)
- [Commits](https://github.com/actions/checkout/compare/v6...v7)

### Release Metrics

- Version bump: patch
- Files changed: 1
- Line changes: +2 / -2

## 2.2.2 (2026-07-20)

### Summary

- Change type: CI and automation
- Main change: Merge (b53f4b8)
- Impact: CI and automation with a small change footprint across CI and release automation.
- Bump reason: patch-level repository update

### Changed Areas

- GitHub workflows: 1 file: .github/workflows/automated-version-tags.yml

### Notable Changes

- ci(deps): bump actions/checkout from 6 to 7

### Release Metrics

- Version bump: patch
- Files changed: 1
- Line changes: +2 / -2
## 2.1.0 (2026-07-20)

### Summary

- Change type: Maintenance
- Main change: bump express from 4.22.2 to 5.2.1 (e671b99)
- Impact: Maintenance with a medium change footprint across project dependencies.
- Bump reason: medium change footprint (2 files, 591 total line changes)

### Changed Areas

- Dependencies: 2 files: package-lock.json, package.json

### Notable Changes

- Bumps [express](https://github.com/expressjs/express) from 4.22.2 to 5.2.1.
- [Release notes](https://github.com/expressjs/express/releases)
- [Changelog](https://github.com/expressjs/express/blob/master/History.md)
- [Commits](https://github.com/expressjs/express/compare/v4.22.2...v5.2.1)

### Release Metrics

- Version bump: minor
- Files changed: 2
- Line changes: +397 / -194

## 2.2.0 (2026-07-20)

### Summary

- Change type: Maintenance
- Main change: Merge (ec9673d)
- Impact: Maintenance with a medium change footprint across project dependencies.
- Bump reason: medium change footprint (2 files, 591 total line changes)

### Changed Areas

- Dependencies: 2 files: package-lock.json, package.json

### Notable Changes

- chore(deps): bump express from 4.22.2 to 5.2.1

### Release Metrics

- Version bump: minor
- Files changed: 2
- Line changes: +397 / -194
## 2.0.2 (2026-07-05)

### Summary

- Change type: Test coverage
- Main change: PlayPurchase - Add store ID support for purchases from different stores (e.g. sales) (6c6575b)
- Impact: Test coverage with a small change footprint across HTTP API routes, PlayFab and Minecraft service integrations, repository files.
- Bump reason: patch-level repository update

### Changed Areas

- API routes: 1 file: src/routes/purchase.routes.js
- Service integrations: 1 file: src/services/purchase.service.js
- Shared utilities: 1 file: src/utils/swagger.js
- Tests: 1 file: test/purchaseService.test.js

### Release Metrics

- Version bump: patch
- Files changed: 4
- Line changes: +154 / -12

## 2.0.3 (2026-07-05)

### Summary

- Change type: Repository update
- Main change: Merge remote-tracking branch 'origin/master' (1efa087)
- Impact: Repository update with a small change footprint across repository files.
- Bump reason: patch-level repository update

### Changed Areas

- Changelog: 1 file: CHANGELOG.md

### Release Metrics

- Version bump: patch
- Files changed: 1
- Line changes: +39 / -0
## 2.0.0 (2026-07-05)

### Summary

- Change type: Repository update
- Main change: PlayPurchase - Extend error handling for ownership and stackable items (f6d0dca)
- Impact: Repository update with a large change footprint across repository files, PlayFab and Minecraft service integrations.
- Bump reason: large change footprint (2 files, 2895 total line changes)

### Changed Areas

- Repository files: 1 file: .gitignore
- Service integrations: 1 file: src/services/purchase.service.js

### Release Metrics

- Version bump: major
- Files changed: 2
- Line changes: +2894 / -1

## 2.0.1 (2026-07-05)

### Summary

- Change type: Repository update
- Main change: Merge remote-tracking branch 'origin/master' (e283358)
- Impact: Repository update with a small change footprint across repository files.
- Bump reason: patch-level repository update

### Changed Areas

- Changelog: 1 file: CHANGELOG.md

### Release Metrics

- Version bump: patch
- Files changed: 1
- Line changes: +40 / -0
## 1.4.1 (2026-07-05)

### Summary

- Change type: Repository update
- Main change: PlayPurchase - Expand error code handling and add price mismatch check (7442e81)
- Impact: Repository update with a small change footprint across PlayFab and Minecraft service integrations.
- Bump reason: patch-level repository update

### Changed Areas

- Service integrations: 1 file: src/services/purchase.service.js

### Release Metrics

- Version bump: patch
- Files changed: 1
- Line changes: +17 / -1

## 1.5.0 (2026-07-05)

### Summary

- Change type: CI and automation
- Main change: Merge remote-tracking branch 'origin/master' (def3a8d)
- Impact: CI and automation with a medium change footprint across CI and release automation, repository files, project dependencies.
- Bump reason: medium change footprint (4 files, 581 total line changes)

### Changed Areas

- Changelog: 1 file: CHANGELOG.md
- Dependencies: 2 files: package-lock.json, package.json
- GitHub workflows: 1 file: .github/workflows/automated-version-tags.yml

### Release Metrics

- Version bump: minor
- Files changed: 4
- Line changes: +357 / -224
## 1.3.0 (2026-06-08)

### Summary

- Change type: Maintenance
- Main change: bump axios from 1.16.1 to 1.17.0 (5db0a9a)
- Impact: Maintenance with a medium change footprint across project dependencies.
- Bump reason: medium change footprint (2 files, 500 total line changes)

### Changed Areas

- Dependencies: 2 files: package-lock.json, package.json

### Notable Changes

- Bumps [axios](https://github.com/axios/axios) from 1.16.1 to 1.17.0.
- [Release notes](https://github.com/axios/axios/releases)
- [Changelog](https://github.com/axios/axios/blob/v1.x/CHANGELOG.md)
- [Commits](https://github.com/axios/axios/compare/v1.16.1...v1.17.0)

### Release Metrics

- Version bump: minor
- Files changed: 2
- Line changes: +198 / -302

## 1.4.0 (2026-06-08)

### Summary

- Change type: Maintenance
- Main change: Merge (407d869)
- Impact: Maintenance with a medium change footprint across project dependencies.
- Bump reason: medium change footprint (2 files, 500 total line changes)

### Changed Areas

- Dependencies: 2 files: package-lock.json, package.json

### Notable Changes

- chore(deps): bump axios from 1.16.1 to 1.17.0

### Release Metrics

- Version bump: minor
- Files changed: 2
- Line changes: +198 / -302
## 1.0.2 (2026-05-26)

### Summary

- Change type: Maintenance
- Main change: bump lru-cache from 10.4.3 to 11.5.0 (481f03c)
- Impact: Maintenance with a small change footprint across project dependencies.
- Bump reason: patch-level repository update

### Changed Areas

- Dependencies: 2 files: package-lock.json, package.json

### Notable Changes

- Bumps [lru-cache](https://github.com/isaacs/node-lru-cache) from 10.4.3 to 11.5.0.
- [Changelog](https://github.com/isaacs/node-lru-cache/blob/main/CHANGELOG.md)
- [Commits](https://github.com/isaacs/node-lru-cache/compare/v10.4.3...v11.5.0)
- --

### Release Metrics

- Version bump: patch
- Files changed: 2
- Line changes: +44 / -64

## 1.0.3 (2026-05-26)

### Summary

- Change type: Maintenance
- Main change: Merge (dfd55da)
- Impact: Maintenance with a small change footprint across project dependencies.
- Bump reason: patch-level repository update

### Changed Areas

- Dependencies: 2 files: package-lock.json, package.json

### Notable Changes

- chore(deps): bump lru-cache from 10.4.3 to 11.5.0

### Release Metrics

- Version bump: patch
- Files changed: 2
- Line changes: +9 / -6
## 1.0.1 (2026-05-25)

### Summary

- Change type: CI and automation
- Main change: PlayPurchase - Update dependencies, workflows, and improve Discord notification handling (6724361)
- Impact: CI and automation with a small change footprint across CI and release automation, project dependencies.
- Bump reason: patch-level repository update

### Changed Areas

- Dependencies: 1 file: package-lock.json
- GitHub workflows: 2 files: .github/workflows/automated-version-tags.yml, .github/workflows/discord-notifications.yml

### Release Metrics

- Version bump: patch
- Files changed: 3
- Line changes: +46 / -61











