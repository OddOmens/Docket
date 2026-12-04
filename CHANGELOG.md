# Changelog

All notable changes to Docket. Versions follow [semantic versioning](https://semver.org); each release's section here becomes its GitHub release notes.

## [Unreleased]

## [0.1.1] - 2026-12-04

### Security

- Built with Go 1.27.4, which fixes a vulnerability in Go's `net/http` (GO-2026-6859).
- Updated dependencies: React Router 8.5.3, DOMPurify 3.5.0, marked 18.3.0, TanStack Query, Lucide icons, Vite 8.4, golang.org/x/crypto 0.59.0 and modernc.org/sqlite 1.63.0. `npm audit` and `govulncheck` report nothing.

### Changed

- CI and release workflows use actions/setup-go 7.1.0 and docker/login-action 4.8.0.

### Docs

- A new README with screenshots, the MCP tools and API endpoints in fold-out lists, and a security table that says plainly what is and isn't encrypted.

## [0.1.0] - 2026-11-25

First public release.

### Added

- **Products** with a short key, status, sidebar sections, icon, colour, version and links.
- **Items**: features, bugs, tasks, improvements, chores and ideas, numbered per product, with status, severity, labels, dates, milestones, a Markdown body, comments and a full change history.
- **Inbox** for items that don't have a product yet.
- **Views**: a home overview, boards, a filterable list, a calendar and milestones with progress.
- **REST API and MCP** at `/mcp`, so Claude or any MCP client can read and update the tracker with a read-only or read-write token you can revoke.
- **Sign-in** with Argon2id passwords, optional two-factor codes, a one-time setup code and sign-in limits; a trash for deleted items and a daily database snapshot.
- Images for x86-64 and ARM64 on GitHub Container Registry: `ghcr.io/oddomens/docket`.

[Unreleased]: https://github.com/OddOmens/Docket/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/OddOmens/Docket/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/OddOmens/Docket/releases/tag/v0.1.0
