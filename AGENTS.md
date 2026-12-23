# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

### Purpose and boundaries

`@nuxt-layers/identity` is the Foundation IAM capability that answers which principal this is, what it belongs to and in which state. It is a Nuxt 4 capability layer: headless core, optional presentation. British spelling everywhere, including code and the manifest.

- **Owns:** principals and standing, personal groups, tenants and their tree, groups and their hierarchy, memberships, digital owner assignments, admission and invitations, lifecycle and governance requests, restricted recovery, account associations and its events.
- **Never owns or stores:** credentials or sessions (Authentication); permissions, roles or decisions (Authorisation); names of people, addresses, phone numbers, free text about a person or a hash of any of them (Profile); policy definitions or procedures (Policy, Workflow).
- **Contract first:** `CONTRACT.md` is the authoritative public contract. It is a target contract for version 2; its opening status table and **[v2]** markers state what is not implemented. A change to public behaviour, or to what is implemented, updates `CONTRACT.md` in the same pull request.
- **Compatibility:** version 2 only adds. Never rename, remove or narrow a version 1 export, function, route, permission, error code, event type or schema, and never add a field to an existing strict record.
- **Test specification first:** before implementing version 2 behaviour, maintain the test specification the engineering standard requires under `docs/`, derived from the design and `CONTRACT.md`, and write contract and acceptance tests first wherever practicable.

### Architecture rules

- **No personal data.** Identity holds opaque identifiers, states, dates, codes, digests and group, tenant and service-identity names only. Every record, event and port answer is a strict object. Keep `tests/personal-data.test.ts` green.
- **Contract code** (`contracts/`, `shared/`, `conformance/`) imports only `zod` (`tests/contracts.test.ts`).
- **Public surface** is exactly what `CONTRACT.md` lists. `server/internal` and `server/database` are private.
- **No cross-capability imports.** Other members reach Identity through ports the host supplies; Identity calls no capability back from a source read.
- **Group model:** personal group atomic with the person, single parent, no cycles, no implicit inheritance, membership-derived revocation.
- **Self-sovereignty:** nobody else acts in a personal group; no "act as"; no self-grant outside one's own personal group.
- **Endpoints** (`server/api/identity/`) take the subject only from `requireSubject`, parse bodies with strict schemas through `readJson`, call server functions, never SQL, and are wrapped in `identityHandler`. `tests/database/http.test.ts` mounts every file. No endpoint receives an address, a host-only attestation or another capability's data.
- **Errors stay coarse:** `forbidden` never reveals whether something exists. Required ports fail closed; no in-memory, file or permissive fallback. Everything SQL returns to a port is parsed with the contract's schema.
- **Database security** (ADR-0006): the migration role owns everything; the runtime role owns nothing and never has `BYPASSRLS`. Tenant-isolated tables use row-level security on the transaction-local `identity.tenant_ids`, set only through `Database.transaction`. Tables that span tenants or hold end-of-life records are never granted to the runtime role, which reaches them only through `SECURITY DEFINER` functions with a fixed `search_path`. Keep `tests/database/foundation.test.ts` proving it.
- **Writes and events:** every write runs through `Database.transaction` with an actor and correlation identifier; events come only from `SECURITY DEFINER` triggers or functions. Runtime `UPDATE` grants are per column and guard triggers refuse root groups and self-made owners.
- **Pending changes** are read-only to the runtime role; every rule is checked again on applying (`tests/database/approvals.test.ts`). Tenants and first root groups are created only with the migration role.
- **Safety periods** change only through an approved `critical` change (`tests/database/safety-periods.test.ts`). **End of life**: deletion, shutdown and legal holds apply only as approved `critical` changes; a deleted group confers nothing at once (`tests/database/end-of-life.test.ts`).
- **Invitations:** store only the token's digest, return the token once, answer acceptance alike whatever happened (`tests/database/joining.test.ts`).
- **Service identities:** one owning group, admitted only by an approved `service-identity.join`, never owners or guests, home tenant only (`tests/database/service-identities.test.ts`).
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
