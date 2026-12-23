# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

### Purpose and boundaries

`@nuxt-layers/identity` is the Foundation IAM capability that answers which principal this is, what it belongs to and in which state. It is a Nuxt 4 capability layer: headless core, optional presentation. British spelling everywhere, including code and the manifest.

- **Owns:** principals and standing, personal groups, tenants and their tree, groups and their hierarchy, memberships, digital owner assignments, admission and invitations, lifecycle and governance requests, restricted recovery, account associations and its events.
- **Never owns or stores:** credentials or sessions (Authentication); permissions, roles or decisions (Authorisation); names of people, addresses, phone numbers, free text about a person or a hash of any of them (Profile); policy definitions or procedures (Policy, Workflow).
- **Canonical records:** the approved conceptual design (entry *Identity design* in `RESOURCES.md`) and `CONTRACT.md`. The code is rebuilt from them. The existing code implements contract version 1: it is not a specification, and no behaviour is kept merely because it exists or is tested. Where code, tests or `docs/` disagree with the two records, the records win; where the records disagree with each other, raise it.
- **Contract first:** `CONTRACT.md` is the authoritative public contract, a target for version 2. A change to public behaviour, or to what is implemented, updates `CONTRACT.md` in the same pull request.
- **Compatibility:** version 2 is a new major contract version. The breaks are exactly those under *Changes from contract version 1*; do not add others without recording them there.
- **Test specification first:** before implementing version 2 behaviour, maintain the test specification the engineering standard requires under `docs/`, derived from the design and `CONTRACT.md`, and write contract and acceptance tests first wherever practicable.

### Architecture rules

- **No personal data.** Identity holds opaque identifiers, states, dates, codes, digests and group, tenant and service-identity names only. Every record, event and port answer is a strict object.
- **Contract code** (`contracts/`, `shared/`, `conformance/`) imports only `zod`.
- **Public surface** is exactly what `CONTRACT.md` lists. `server/internal` and `server/database` are private.
- **No capability imports and no callbacks into them.** Authority, rule disposition and completion evidence arrive through the composition's `authority` port; source reads never call it.
- **No procedure engine:** no approval stages, votes, waiting periods or policy definitions.
- **Group model:** personal group atomic with the person, single parent, no cycles, no implicit inheritance, membership-derived revocation.
- **Self-sovereignty:** nobody else acts in a personal group; no "act as"; no self-grant outside one's own personal group.
- **Errors stay coarse:** `forbidden` never reveals whether something exists. Ports fail closed; no in-memory, file, system-clock or permissive fallback.
- **Database security** (ADR-0006): the migration role owns everything; the runtime role owns nothing and never has `BYPASSRLS`; tenant isolation is enforced by row-level security as well as in code.
- **Writes and events:** one transaction holds state, receipt, evidence intent and outbox.
- **Events and logs** carry opaque identifiers, codes and correlation identifiers only. Defaults are secure; loosening needs a documented risk treatment.

### Presentation rules

- `presentation/` and `modules/presentation.ts` import only the contract and reach the server only through `useIdentity()`; never `$fetch` or `/api/`. They decide nothing.
- Text comes from `presentation/messages.ts` through `useIdentityText()`. Style only through the `SemanticPresentationTheme` vocabulary (`identityClasses`): no raw colours or Tailwind default sizes; Fill, Pen and Edge of one surface share role and state; any other pairing goes in `DELIBERATE_PAIRINGS` (`presentation/pairings.ts`, never auto-imported) and `docs/contracts.md`.
- Never weaken an axe or contrast assertion. Never show a person's name: that is the host's `IdentityPersonName`.

### Development conventions

- **Toolchain:** `toolchain.json` records the Development Tools catalogue (ADR-0013); update it only with its sync command. `engines.node` states what hosts need.
- **Installs:** never add a `prepare`, `postinstall` or other install script. Commit `pnpm-lock.yaml`.
- **Migrations:** never edit a released migration in `server/database/migrations.ts`; add a new one.
- **Theme Manager** follows its latest `master` as a devDependency (ADR-0008); CI uses HTTPS.
- **Platform-agnostic:** code and tests run alike on Windows, macOS and Linux; tests comparing paths with specifiers or routes use `toPosix` (`tests/support/paths.ts`).
- Keep `docs/contracts.md`, `docs/threat-model.md`, `docs/roadmap.md`, `PLAN.md` and `STORAGE-REGISTER.md` in step with code. External links appear only in `RESOURCES.md`.

### Verification

Prepare, but do not run without authorisation, the checks CI and the owner execute:

| Check | Command |
|---|---|
| Types and unit tests | `pnpm dev:prepare`, then `pnpm check` |
| Single test file | `pnpm vitest run tests/<name>.test.ts` |
| Database suites | set `IDENTITY_TEST_DATABASE_URL` to the admin URL of a disposable local PostgreSQL; they skip locally without it and fail in CI |
| Composition | `pnpm build:playground`, `python3 scripts/check_minimal_host.py` |
| End-to-end and accessibility | `pnpm test:e2e` (set `PLAYWRIGHT_CHROMIUM_EXECUTABLE` if Playwright's browser is not installed) |
| Documentation | `python3 scripts/check_markdown.py` |

Pull requests use [.github/pull_request_template.md](.github/pull_request_template.md) and the required `quality` check.
