# Resources

> **Summary:** every external document this repository relies on, one row each, at the revision it was checked. Other documents name a row here instead of linking out (ADR-0010). Software dependencies follow ADR-0008 and are not listed.

*Normative* rows bind this repository; *informative* rows explain or guide. **Verified** means read at the stated revision; **unverified** means relied on but not reviewed at an immutable revision.

## Governing architecture (`nuxt-layers/architecture`)

Verified and normative at `c557688acce978b5c5b74dfb3c8e9817e4cc8a79`, except the Identity design, which is pinned to the revision that introduces this contract.

| Entry | Document | Relied on for |
|---|---|---|
| Architecture instructions | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/AGENTS.md) | Machine-assisted work |
| Development protocol | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/CONTRIBUTING.md) | Development method and acceptance gates |
| Document hierarchy | [README.md](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/README.md) | Which document wins |
| Identity design | [Identity conceptual design](https://github.com/nuxt-layers/architecture/blob/efbbf5c65a220440a8b5b67ef4bbac6b8b155029/docs/capabilities/identity/capability-record.md) | The approved responsibilities behind `CONTRACT.md` |
| Identity descriptor | [artefact.json](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/capabilities/identity/artefact.json) | Interface identifiers and conceptual dependencies |
| IAM Integration design | [Compositions record](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/compositions/iam-integration/compositions-record.md) | Directed authority and reservation order |
| Information | [Information](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/architecture/information.md) | Shared information definitions |
| Declaration schemas | [Schema guidance](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/schemas/README.md) | Declaration applicability and validation |
| ADR-0002 | [Composition-Supplied Persistence and Capability-Owned Schemas](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md) | Accepted decision applied to this artefact |
| ADR-0003 | [Group Model Invariants](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/decisions/ADR-0003-group-model-and-identity-first.md) | Accepted decision applied to this artefact |
| ADR-0005 | [Identity and Access Management Suite](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/decisions/ADR-0005-iam-suite.md) | Accepted decision applied to this artefact |
| ADR-0006 | [Polyglot Persistence and Data-Store Security](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/decisions/ADR-0006-polyglot-persistence-and-data-store-security.md) | Accepted decision applied to this artefact |
| ADR-0007 | [Break-Glass Emergency Access](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/decisions/ADR-0007-break-glass-emergency-access.md) | Accepted decision applied to this artefact |
| ADR-0008 | [Continuous Development and Layer Integration](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/decisions/ADR-0008-independent-layer-delivery.md) | Accepted decision applied to this artefact |
| ADR-0009 | [Headless Capability Layers](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/decisions/ADR-0009-headless-capability-layers.md) | Accepted decision applied to this artefact |
| ADR-0010 | [Documentation Style](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/decisions/ADR-0010-documentation-style.md) | Accepted decision applied to this artefact |
| ADR-0011 | [Content, Rich Text, Help and Internationalisation](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) | Accepted decision applied to this artefact |
| ADR-0012 | [Trivial Composition](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/decisions/ADR-0012-trivial-composition.md) | Accepted decision applied to this artefact |
| ADR-0013 | [Development Toolchain Baseline](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/decisions/ADR-0013-development-toolchain-baseline.md) | Accepted decision applied to this artefact |
| ADR-0016 | [Controlled Layer Specialisation and Composition](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/decisions/ADR-0016-controlled-layer-specialisation-and-composition.md) | Accepted decision applied to this artefact |
| ADR-0017 | [Tenant Hierarchy and Accountable Digital Control](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md) | Accepted decision applied to this artefact |
| ADR-0018 | [Policy Authority, Governance and Commercial Entitlements](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/decisions/ADR-0018-policy-governance-and-commercial-entitlements.md) | Accepted decision applied to this artefact |
| ADR-0019 | [Framework-independent software architecture](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/decisions/ADR-0019-framework-independent-software-architecture.md) | Accepted decision applied to this artefact |
| ADR-0020 | [Cryptographic agility and long-term security](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/decisions/ADR-0020-cryptographic-agility-and-long-term-security.md) | Accepted decision applied to this artefact |
| ADR-0021 | [Outcome-directed machine-assisted development](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/decisions/ADR-0021-outcome-directed-machine-assisted-development.md) | Accepted decision applied to this artefact |
| ADR-0022 | [Cohesive domain architecture and shared information](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) | Accepted decision applied to this artefact |
| Architecture Standard | [Architecture Standard](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/standards/architecture-standard.md) | Applicable requirements |
| Capability Standard | [Capability Standard](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/standards/capability-standard.md) | Applicable requirements |
| Composition Standard | [Composition Standard](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/standards/composition-standard.md) | Applicable requirements |
| Common Engineering Standard | [Common Engineering Standard](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/standards/engineering-standard.md) | Applicable requirements |
| Identity and Access Standard | [Identity and Access Standard](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/standards/identity-and-access-standard.md) | Applicable requirements |
| Nuxt Layer Standard | [Nuxt Layer Standard](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/standards/nuxt-layer-standard.md) | Applicable requirements |
| Presentation, Internationalisation and Accessibility Standard | [Presentation, Internationalisation and Accessibility Standard](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/standards/presentation-standard.md) | Applicable requirements |
| Privacy Standard | [Privacy Standard](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/standards/privacy-standard.md) | Applicable requirements |
| Security Standard | [Security Standard](https://github.com/nuxt-layers/architecture/blob/c557688acce978b5c5b74dfb3c8e9817e4cc8a79/docs/standards/security-standard.md) | Applicable requirements |

## Infrastructure (`nuxt-layers/infrastructure`)

Verified and normative at `b1930758332ebd8cdfda102c0ce9ac4182496ffb`.

| Entry | Document | Relied on for |
|---|---|---|
| Infrastructure contract | [CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/b1930758332ebd8cdfda102c0ce9ac4182496ffb/CONTRACT.md) | Scoped PostgreSQL and UTC assurance resources |
| Infrastructure catalogue | [infrastructure.json](https://github.com/nuxt-layers/infrastructure/blob/b1930758332ebd8cdfda102c0ce9ac4182496ffb/infrastructure.json) | Environment discovery |

## Contracts of interacting artefacts

Verified at the stated revision. The owning repository's contract stays authoritative; these record what was reconciled, not accepted integration.

| Entry | Document | Relied on for |
|---|---|---|
| Authentication contract | [CONTRACT.md](https://github.com/nuxt-layers/authentication/blob/89af881802f06a67ba62cc1a63446ddcad4b1524/CONTRACT.md) | Provisioning, sign-in status, service custody, recovery |
| Authorisation contract | [CONTRACT.md](https://github.com/nuxt-layers/authorisation/blob/188c252eddef4b7499a7019735e4455fe76b39f9/CONTRACT.md) | Directory, governance facts, access decisions |
| Profile contract | [CONTRACT.md](https://github.com/nuxt-layers/profile/blob/dcb758c477f46f16d3934a00f98101aff1e9412d/CONTRACT.md) | Disclosure context |
| IAM Integration contract | [CONTRACT.md](https://github.com/nuxt-layers/iam-integration/blob/705a2fdc4452bf349abee716e502759c6e72a6fa/CONTRACT.md) | Cross-capability bindings |
| Clock contract | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/6c52d96ae960a2c593d60f758b8530ae4d45163b/CONTRACT.md) | Time port |
| UUID Generator contract | [CONTRACT.md](https://github.com/nuxt-layers/uuid-generator/blob/ea5f2d390a553a681f04fdc2988d8a438a3995d7/CONTRACT.md) | Identifier generation |
| Cryptographic contract | [CONTRACT.md](https://github.com/nuxt-layers/cryptographic/blob/68b6064d0dfb6d13c92ea461b09d79d55483a113866b8bbd9d63029a3bed12fb/CONTRACT.md) | Digests and protected values |
| Error Normalisation contract | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/b5ff86f1e97677fc9748bc9699ca76f2aaa19e6b/CONTRACT.md) | Error catalogue and projection |

## Shared repository resources

Verified and normative for tooling at `7c6d160bf069d82a63b19903e1a210ab32dafced49ee3bd29082014108c8cd69` of `nuxt-layers-test/development-tools`.

| Entry | Document | Relied on for |
|---|---|---|
| Shared repository resources | [docs/README.md](https://github.com/nuxt-layers-test/development-tools/blob/7c6d160bf069d82a63b19903e1a210ab32dafced49ee3bd29082014108c8cd69/docs/README.md) | Source of `CONTRIBUTING.md`, `CLAUDE.md`, `.gitignore`, `.node-version`, `.npmrc`, `.editorconfig`, `.gitattributes` and the common part of `AGENTS.md`. One exception: `CLAUDE.md` adds a heading after the import, because this repository's Markdown check requires one |
| Toolchain catalogue | [toolchain-catalogue.json](https://github.com/nuxt-layers-test/development-tools/blob/7c6d160bf069d82a63b19903e1a210ab32dafced49ee3bd29082014108c8cd69/toolchain-catalogue.json) | Source of `toolchain.json` and `.node-version` |

## Theme Manager and standards

| Entry | Document | Status | Relied on for |
|---|---|---|---|
| Semantic Presentation Guide | [Guide](https://github.com/nuxt-layers/theme-manager/blob/master/docs/semantic-presentation-guide.md) | Unverified; normative for default pages | Choosing and pairing colour tokens |
| ASVS | [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) | Normative target (5.0) | Level 2 with applicable higher controls |
| NIST 800-63 | [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html) | Normative for assurance terms | AAL1, AAL2, phishing resistance |
| RFC 8785 | [JSON canonicalisation](https://www.rfc-editor.org/rfc/rfc8785) | Normative | Command digests |
| SCIM schema | [RFC 7643](https://www.rfc-editor.org/rfc/rfc7643) | Normative | Structural users and groups |
| SCIM protocol | [RFC 7644](https://www.rfc-editor.org/rfc/rfc7644) | Informative | A composed SCIM endpoint |
| UTS #39 | [Unicode security mechanisms](https://www.unicode.org/reports/tr39/) | Normative | Safe and confusable names |
| WCAG | [WCAG 2.2](https://www.w3.org/TR/WCAG22/) | Normative | Default pages at AA |
| BCP 47 | [Language tags](https://www.rfc-editor.org/info/bcp47) | Normative | Locales |
