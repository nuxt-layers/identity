# Identity

> **AI-driven development.** This repository is part of Nuxt Layers, an experimental initiative that develops software with AI under human direction. The project owner decides requirements, governance, acceptance and releases. All contributions meet the same standards; see [CONTRIBUTING.md](CONTRIBUTING.md).

`@nuxt-layers/identity` is a Nuxt 4 **foundation** capability that answers which principal this is, what it belongs to and in which state. Other artefacts use its facts instead of keeping a second directory.

## Is it for you?

| Identity provides | It leaves to others |
|---|---|
| Accounts for people, services and emergency use, with their lifecycle | Passwords, passkeys and sessions (Authentication) |
| A permanent personal group for each person | Names, contact details and other personal attributes (Profile) |
| Tenants, groups with a single parent, owners and memberships | Permissions, roles and access decisions (Authorisation) |
| Invitations, join requests and guests | Organisational policy and approval procedures (Policy, Workflow) |
| Directory, standing and disclosure reads, and committed events | Delivery of messages and scheduling (the host and their owners) |
| Optional accessible pages and components, or none (headless) | Navigation, chrome and theming (the host and Theme Manager) |

Group membership and hierarchy never imply permission. Identity stores no personal profile data.

## Getting started

[CONTRACT.md](CONTRACT.md) is the complete public contract: installation, settings, what the host supplies, functions, routes, events, errors, screens and how to build a conforming substitute. It opens with a status table: **it specifies version 2, which is not implemented.** The code here implements version 1 and will be rebuilt from `CONTRACT.md` and the approved conceptual design; version 2 breaks some version 1 behaviour.

In outline, a host:

1. adds the package from this repository's `master` and extends the layer in `nuxt.config.ts`;
2. applies the schema with a privileged database connection, separate from the runtime connection;
3. calls `composeIdentity` once with the runtime pool and its clock, cryptography, authority, workload and delivery ports.

With the database alone, Identity starts and refuses every protected operation.

## Dependencies

- **Required:** PostgreSQL, qualified time and cryptography; for protected operation, a composition that supplies the verified caller, access decision and rule disposition; event delivery; a scheduler for its tasks.
- **Optional:** Theme Manager for the default pages.

Infrastructure needs are in [infrastructure-requirements.json](infrastructure-requirements.json), the development toolchain in [toolchain.json](toolchain.json) and the manifest in [capability.json](capability.json).

## Documentation

| Document | Purpose |
|---|---|
| [CONTRACT.md](CONTRACT.md) | Public contract and its status |
| [PLAN.md](PLAN.md) | Remaining work |
| [CHANGELOG.md](CHANGELOG.md) | Major changes |
| [STORAGE-REGISTER.md](STORAGE-REGISTER.md) | Everything the layer stores |
| [RESOURCES.md](RESOURCES.md) | Governing decisions, standards and external references |
| [docs/contracts.md](docs/contracts.md), [docs/composition-contract.md](docs/composition-contract.md) | Maintainer detail on the version 1 code; not a specification |
| [docs/threat-model.md](docs/threat-model.md) | Threats and controls |
| [docs/design-decisions.md](docs/design-decisions.md), [docs/roadmap.md](docs/roadmap.md) | Design history |
| [AGENTS.md](AGENTS.md), [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md) | How to work here and report vulnerabilities |

## Licence

MIT; see [LICENSE](LICENSE).
