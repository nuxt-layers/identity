# Changelog

All notable changes to `@nuxt-layers/identity`. Historical release records are retained; formal releases are currently suspended under ADR-0008.

## Unreleased

- Target contract, for the User workspace (not implemented): the membership list gains kind, state, standing, effective interval and owner filters with `started` and `reference` sorts; memberships returned by list and get carry `standing`; the invitation issue client method is named `joiningInvite`.
- Publish the target contract for version 2 in `CONTRACT.md`, derived from the approved conceptual design, as the specification the code will be rebuilt from. It is not implemented or released. It breaks version 1, notably by removing the built-in approvals engine and safety periods; the version 1 code is unchanged.
- Declare infrastructure requirements and the development toolchain (`infrastructure-requirements.json`, `toolchain.json`), and adopt the shared repository instructions and configuration.

- Migrate active package and repository references to `nuxt-layers`; follow development dependencies from `master` and align documentation with the current architecture.

- The layer's own tests pass on Windows as well as on Linux and macOS: the paths they compare with import specifiers and routes are written with `/` on every platform (`tests/support/paths.ts`). On Windows the contract, architecture and endpoint tests used to fail, or check nothing.

## 1.0.0 (2026-10-11)

The first stable release: everything in contract version 1 ([docs/contracts.md](docs/contracts.md)).

- Identities with provisioning, pausing, suspension, closure and recovery holds; tenants; groups with a single parent, personal groups, owners, safety periods and approvals; memberships, guests and invitations; service identities.
- PostgreSQL storage with row-level security per tenant, a runtime role that owns nothing, and a transactional outbox.
- End of life: group deletion, tenant closure, legal holds, disposal tracking and retention.
- Break-glass accounts, the conformance suite for directory adapters, the `/api/identity/*` endpoints and the accessible default pages.
