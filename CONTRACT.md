# Identity — Consumer Contract

> **In short:** compose Identity as a Nuxt layer, give it a PostgreSQL pool, qualified time, cryptography and a trusted authority provider, and use only the functions, routes, events and components declared here. Identity owns principals, groups, tenants and memberships. It never holds credentials, personal profiles, permission decisions, policies or approval procedures.

| Status | Value |
|---|---|
| Document | **Target contract**, contract version 2 (`2.0.0-target`). The specification Identity is built from |
| Implementation | Not implemented, released or verified. The code in this repository implements contract version 1, which this document replaces |
| Compatibility with version 1 | **Breaking.** See *Changes from contract version 1* |
| Unbuilt dependencies | UUID Generator and Cryptographic publish target contracts only |

## Install

Add `"@nuxt-layers/identity": "github:nuxt-layers/identity#master"` to the host's `dependencies`, resolve with pnpm and commit the lockfile. Requires Nuxt `^4.5.0`, Node.js `>=22`, PostgreSQL 18 and a `pg`-compatible driver installed by the host.

```ts
// nuxt.config.ts
export default defineNuxtConfig({ extends: ['@nuxt-layers/identity'], identity: { presentation: true, pages: { enabled: true } } })
```

```ts
// server/plugins/identity.ts
export default defineNitroPlugin(() => {
  composeIdentity({ database: { dialect: 'postgres', pool: runtimePool }, clock, cryptography, authority, workloads, eventPublisher })
})
```

`composeIdentity` is the one composition call and stays, with its adapters, within 50 lines. Only `database` is needed to start; an operation whose port is missing is refused. Nothing falls back to memory, to the system clock or to allow.

An operator first applies the schema with a separate privileged pool: `migrateIdentityDatabase({ pool: migrationPool, runtimeRole, schema? }) → Promise<string[]>`. The runtime role owns nothing, is not a superuser and has no `BYPASSRLS`.

| Import | Contents |
|---|---|
| `@nuxt-layers/identity` | The Nuxt layer |
| `@nuxt-layers/identity/contracts` | Zod schemas, types, constants and pure helpers. Imports only `zod` |
| `@nuxt-layers/identity/conformance` | `identityDirectoryConformance` |
| `@nuxt-layers/identity/capability` | `capability.json` |
| `@nuxt-layers/identity/presentation` | Messages, semantic classes, deliberate colour pairings |
| `@nuxt-layers/identity/tailwind.css` | Presentation source paths |

Server functions are Nitro auto-imports. Never import `server/internal`, migrations or database objects.

## Settings

| Setting | Default | Meaning and bounds |
|---|---|---|
| `NUXT_IDENTITY_BASE_URL` (`runtimeConfig.identity.baseUrl`) | empty | HTTPS public origin. Every mutation needs a matching `Origin` or `Referer`; empty refuses all mutations. Plain HTTP only for isolated development |
| `NUXT_PUBLIC_IDENTITY_LOCALE` | `en-GB` | BCP 47 screen locale |
| `runtimeConfig.public.identity.routes.*` | *Screens*; `signIn` `/sign-in` | Safe local paths that keep their parameters |
| `identity.presentation` / `identity.pages.enabled` | `true` / `true` | `presentation: false` registers no pages, components or styles |
| `identity.pages.paths` | *Screens* | Override paths |
| `database.schema` | `identity` | `^[a-z_][a-z0-9_]{0,62}$` |
| `policy` | below | `IdentityPolicyInput` |

`resolveIdentityPolicy(input)` returns the frozen policy or throws `TypeError`. These are technical controls, never organisational policy.

| Policy key | Default | Bounds |
|---|---|---|
| `defaultHomeTenantId`, `platformGroupId` | `null` | Required for uninvited registration and re-homing, and for installation governance. Neither grants access |
| `reservationLifetimeMinutes` | 1440 | 15–1440 |
| `invitationLifetimeMinutes` | 20160 | 5–20160 |
| `joinRequestLifetimeDays` | 7 | 1–30 |
| `changeRequestLifetimeDays` | 7 | 1–14 |
| `closureGraceDays` | 30 | 7–30. Restriction is immediate regardless |
| `exportLifetimeHours` | 24 | 1–24 |
| `guestTermDays` | 90 | 1–365; a group may be stricter |
| `pageSize`, `batchLimit` | 25, 100 | 1–100 |
| `rateLimit` | 120 reads and 30 mutations a minute per person; 1,000 reads a minute per workload | Positive integers |
| `invitationsPerInviterPerHour`, `invitationsPerGroupPerDay`, `acceptanceAttemptsPerHour` | 50, 200, 20 | 1–500, 1–5000, 1–100 |
| `retention` | *Retention* | Qualified lawful constraints override |
| `dataRegions` | `['uk']` | Regions this installation provides |
| `disposalParticipants` | `[]` | Owners whose disposal receipts are awaited |
| `riskTreatment` | `null` | Required to loosen any default |

Fixed, not settings: reservation at most 5 seconds; tree depth at most 64; page and batch at most 100; body at most 64 KiB; owner floor; isolation; no impersonation. New groups allow join requests, not open joining; pausing allowed; guests for 90 days; former-member history to administrators; departure attribution `anonymise`.

## Host passes

| Port | Shape | Without it |
|---|---|---|
| `database` | `{ dialect: 'postgres', pool: { query(text, values?), connect(), end() }, schema? }` | Composition throws |
| `clock` | `{ now(): string }`: the `ClockPort` of `@nuxt-layers/clock` contract 1.3, qualified server time | Time-dependent operations refused; nothing expires or is accepted |
| `cryptography` | below | Invitations, digests, cursors and exports refused |
| `authority` | below | Every protected operation and route refused |
| `workloads` | below | Every trusted operation refused |
| `eventPublisher` | `publish(event: IdentityEvent): Promise<void>`; rejects when undelivered | Events stay in the outbox |
| `invitationDelivery` | `deliver({ invitationId, audienceRef, secret }): Promise<{ receipt: string }>` | Asynchronous delivery refused |
| `policy` | `IdentityPolicyInput` | Defaults |

Each port also has `provideIdentity<Port>(port)` and `useIdentity<Port>()`. A missing port raises `IdentityCompositionError(port)`. A port that throws or answers malformed data fails the operation; it never allows.

Library dependencies (installed with the package, not ports): `@nuxt-layers/uuid-generator` (`generateUuid(7)`, `validateUuid`), `@nuxt-layers/error-normalisation` 0.1.0 (`normaliseError`, `prepareMessageReference`) and `@nuxt-layers/cryptographic`.

```ts
import type { Policy as CryptoPolicy, Authority as CryptoAuthority, Context, KeyProvider, Ownership, ProfileId } from '@nuxt-layers/cryptographic'
type CryptographyPort = {
  request(input: { purpose: 'invitation-digest' | 'command-digest' | 'cursor' | 'delivery' | 'export', scope: Scope, resource: string }):
    Promise<{ ownership: Ownership, profile: ProfileId, context: Context, policy: CryptoPolicy, authority: CryptoAuthority, provider?: KeyProvider }>
}
```

Invitation secrets are 256 random bits from the operating system. `provider` is required for `cursor`, `delivery` and `export`.

### Authority

The composition, never Identity, obtains who is calling, what is permitted and which rules apply. Identity imports no capability and only checks that the answer is bound to the request.

```ts
type AuthorityPort = { establish(event: unknown, intent: Intent): Promise<Authority | null> }  // null: no verified caller
type Intent = { operation: IdentityOperation, scope: Scope, requestId: string | null, requestDigest: string,
  expectedRevisions: Revisions, actorId: Id | null /* unset on input to establish */ }
type Authority = { caller: IdentitySubject, correlationId: CorrelationId, decision: Decision, disposition: Disposition | null }
type IdentitySubject = { principalId: Id, authenticatedAt: Instant, assurance: { level: 'aal1' | 'aal2', phishingResistant: boolean } }
type Decision =
  | { outcome: 'self' }                                   // an own-principal or own-membership operation
  | { outcome: 'permitted', permission: IdentityPermissionName, scope: Scope, decisionRef: string, requestDigest: string, issuedAt: Instant, expiresAt: Instant }
  | { outcome: 'refused' }
  | { outcome: 'step-up', requirement: StepUpRequirement }
type StepUpRequirement = { minimumLevel: 'aal1' | 'aal2', phishingResistant: boolean, maxAuthenticationAgeSeconds: number | null }
type Disposition =
  | { status: 'not-applicable', authorityRef: string, validUntil: Instant }
  | { status: 'completed', evidence: CompletionEvidence }
  | { status: 'required' | 'unknown' }
type CompletionEvidence = Intent & { evidenceRef: string, procedureRevision: string, issuedAt: Instant, expiresAt: Instant }
```

Queries pass `disposition: null`. For a command, `null`, `required` or `unknown` is `procedure-required`; `not-applicable` executes at once, with no approval or waiting period. A decision or evidence that does not match operation, scope, actor, digest or revisions, has expired or was already used is `invalid-evidence`. `requestDigest` is SHA-256, as lower-case hex, of `identityCommandBytes({ operation, scope, requestId, expectedRevisions, input })` from `./contracts` (canonical JSON, RFC 8785). `establish` is never called by a source read.

### Workloads

```ts
type WorkloadPort = { verify(context: unknown, operation: IdentityOperation): Promise<{ workloadId: string, scope: Scope, validUntil: Instant } | null> }
```

`null`, an expired answer or a scope that does not cover the target is `forbidden`. A workload string is never a user permission.

## Client and server functions

### Common types

```ts
type Id = string              // lower-case UUID; new ones are version 7; identifiers from version 1 remain valid
type CorrelationId = string   // lower-case UUID
type Instant = string         // ISO 8601 UTC with milliseconds
type ReasonCode = string      // ^[a-z][a-z0-9]*(-[a-z0-9]+)*$, at most 64
type SafeName = string        // 1–100 code points; checkSafeName
type Code = string            // jurisdiction or region code
type Scope = { kind: 'installation' } | { kind: 'tenant', tenantId: Id } | { kind: 'group', tenantId: Id, groupId: Id } | { kind: 'personal', identityId: Id }
type Ref = { owner: string, type: string, id: string, scope: Scope, version?: string }
type Revisions = Record<string /* record id */, number /* positive */>
type Meta = { revision: number, createdAt: Instant, updatedAt: Instant }
type Consistency = { consistency: 'strong' | 'bounded' }   // bounded is at most 30 seconds old and authorises nothing
type PageQuery = { cursor?: string, limit?: number, sort?: 'name' | 'created' | 'state', direction?: 'asc' | 'desc' }
type Result<T> = { value: T, sourceRevision: string, observedAt: Instant, consistency: 'strong' | 'bounded', coverage: 'complete' | 'partial', nextCursor?: string }
type Receipt = { requestId: string, status: 'applied' | 'accepted' | 'held' | 'rejected' | 'cancelled' | 'uncertain',
  resourceRef?: Ref, revision?: number, effectiveAt?: Instant, reason?: ReasonCode, operationStatusRef?: string }
type Command<T> = T & { requestId: string /* 1–128 */, expected?: Revisions }
type IdentityKind = 'person' | 'service' | 'break-glass'
type Standing = 'reserved' | 'active' | 'paused' | 'suspended' | 'closure-pending' | 'closed' | 'retired'
type GroupKind = 'personal' | 'standard'
type MembershipKind = 'member' | 'guest'
type MembershipState = 'active' | 'paused' | 'suspended' | 'ended'
type EndReason = 'left' | 'removed' | 'expired' | 'identity-closed' | 'group-archived' | 'group-deleted'
```

Every record, input and event is a strict object: unknown fields are refused. Cursors are opaque and bound to actor, scope, query and revision. `applied` means committed here only; `accepted` and `held` are stored intent, not effect. `uncertain` is resolved with `operationStatus`, never by repeating under a new `requestId`. The same `requestId` and content returns the same receipt; other content is `idempotency-conflict`. An `expected` revision that has moved is `stale-revision`.

### Records

```ts
type IdentityRecord = Meta & { identityId: Id, kind: IdentityKind, standing: Standing, previousStanding: 'active' | 'paused' | 'suspended' | null,
  homeTenantId: Id, personalGroupId: Id | null, ownerGroupId: Id | null, closureDueAt: Instant | null, recoveryRestrictionUntil: Instant | null }
type TenantRecord = Meta & { tenantId: Id, parentTenantId: Id | null, name: SafeName | null, jurisdiction: Code, dataRegion: Code,
  state: 'pending' | 'active' | 'restricted-recovery' | 'closing' | 'closed', partyRef: Ref | null, externalRequestRef: Ref | null, closureDueAt: Instant | null }
type GroupRules = { admissionMode: 'closed' | 'invitation' | 'request' | 'open', pauseAllowed: boolean, guestsAllowed: boolean, guestTermDays: number,
  departure: DeparturePolicy, source: Ref /* the authority that supplied these rules */ }
type DeparturePolicy = { attribution: 'keep-name' | 'pseudonymise' | 'anonymise', historyVisibility: 'all-members' | 'administrators' | 'nobody',
  deletionRequests: 'anonymise' | 'erase-where-lawful' | 'review', retentionReasons: ReasonCode[] /* at most 16 */ }
type GroupRecord = Meta & { groupId: Id, tenantId: Id | null /* null: the platform group */, kind: GroupKind, parentGroupId: Id | null, name: SafeName | null,
  state: 'active' | 'restricted-recovery' | 'archived' | 'deleted', rules: GroupRules | null /* null: personal */ }
type MembershipRecord = Meta & { membershipId: Id, identityId: Id, groupId: Id, tenantId: Id | null, kind: MembershipKind, state: MembershipState,
  owner: boolean, foundingOwner: boolean, startsAt: Instant, endsAt: Instant | null, endedAt: Instant | null, endReason: EndReason | null, reasonCode: ReasonCode | null }
type OwnerRecord = Meta & { assignmentId: Id, identityId: Id, target: { kind: 'group' | 'tenant', id: Id }, state: 'appointed' | 'withdrawn',
  effectiveFrom: Instant, effectiveTo: Instant | null, evidenceRef: Ref | null }
type InvitationRecord = Meta & { invitationId: Id, groupId: Id, kind: 'bound-principal' | 'registration', membershipKind: MembershipKind,
  inviteeIdentityId: Id | null, invitedBy: Id, expiresAt: Instant, membershipStartsAt: Instant | null, membershipEndsAt: Instant | null,
  state: 'issued' | 'accepted-pending' | 'accepted' | 'declined' | 'revoked' | 'expired' }  // never the token or its digest
type JoinRequestRecord = Meta & { joinRequestId: Id, groupId: Id, identityId: Id, state: 'pending' | 'accepted' | 'refused' | 'withdrawn' | 'expired',
  expiresAt: Instant, decisionRef: Ref | null }
type ChangeRecord = Meta & { changeId: Id, operation: IdentityOperation, scope: Scope, requestDigest: string, expectedRevisions: Revisions, requesterId: Id,
  input: object, evidenceRefs: Ref[], expiresAt: Instant, state: 'requested' | 'held' | 'applied' | 'rejected' | 'cancelled' | 'expired' }
type ServiceIdentity = { identityId: Id, owningGroupId: Id, tenantId: Id, name: SafeName | null, state: 'active' | 'suspended' | 'closed',
  groupIds: Id[], createdAt: Instant, stateChangedAt: Instant }
type RecoveryCase = Meta & { caseId: Id, target: Ref, reason: ReasonCode, claimantRef: Ref | null, evidenceRefs: Ref[],
  state: 'restricted' | 'reviewing' | 'disputed' | 'resolved' | 'refused' | 'closed', restrictedAt: Instant, reviewDueAt: Instant, outcomeRef: Ref | null }
type Association = Meta & { associationId: Id, sourceIdentityId: Id, target: Id | Ref, kind: 'duplicate' | 'retired-alias' | 'guest-claim' | 'external-link',
  evidenceRefs: Ref[], state: 'pending' | 'active' | 'revoked', linkedAt: Instant | null, revokedAt: Instant | null }
type Hold = Meta & { holdId: Id, target: Ref, constraintRef: Ref, scope: Scope, state: 'held' | 'released', reviewAt: Instant }
type Disposal = { subjectKind: 'group' | 'tenant', subjectId: Id, tenantId: Id, state: 'deferred' | 'due' | 'disposed' | 'retained',
  deletedAt: Instant, dueAt: Instant | null, confirmedBy: string[], receiptRefs: Ref[] }
type BreakGlassReview = Meta & { reviewId: Id, breakGlassIdentityId: Id, action: 'suspend-identity' | 'suspend-membership' | 'appoint-owner',
  targetId: Id, reasonCode: ReasonCode, correlationId: CorrelationId, usedAt: Instant, state: 'open' | 'closed', reviewReceipt: Ref | null, closedAt: Instant | null }
type ExportJob = Meta & { exportId: Id, target: Ref, format: 'json' | 'csv', state: 'accepted' | 'running' | 'ready' | 'cancelled' | 'failed' | 'expired',
  expiresAt: Instant, resultDigest: string | null, coverage: 'complete' | 'partial' }
```

### Provisioning (Authentication)

`getIdentityProvisioning()`:

| Method | Input | Output |
|---|---|---|
| `reserve` | `{ requestId: Id, kind: 'person', homeTenantId?: Id, invitationToken?: string, correlationId }` (not both) | `{ identityId: Id, state: 'pending', expiresAt: Instant }` |
| `confirm` | `{ identityId, correlationId }` | `{ identityId, state: 'active', personalGroupId: Id, homeTenantId: Id }` |
| `cancelReservation` | `{ identityId, requestId: Id, correlationId }` | `Receipt` |
| `signInStatus` | `identityId: Id` | `{ identityId, kind, state: 'pending' \| 'active' \| 'paused' \| 'suspended' \| 'closure-pending' \| 'closed', signIn, passkeyOnly: boolean } \| null` |

`reserve` is idempotent by `requestId` and takes the home tenant from a valid invitation or authorised onboarding, never a browser. Call `confirm` only after credential establishment succeeded: it atomically creates the personal group and membership, once. A cancelled or expired reservation refuses it. `signIn` is `allowed`, `resume-only` (paused), `cancel-closure-only`, `verification-only` (pending) or `refused`; always a strong read.

### Directory and governance facts (Authorisation and others)

Server-only, for trusted composition. No route, and no call back into any capability.

```ts
getIdentityDirectory(): {
  resolveActor(identityId: Id, options: Consistency): Promise<ActorContext | null>
  describeGroup(groupId: Id, options: Consistency): Promise<GroupDescription | null>
}
getIdentityAccessGovernance(): {   // always strong
  describeGroup(input: { groupId: Id, identityId: Id, correlationId: CorrelationId }): Promise<GovernedGroup | null>
  isOwner(input: { identityId: Id, groupId: Id }): Promise<boolean>
  countOwners(input: { groupId: Id, excluding: Id[] }): Promise<number>
}
type GroupDescription = { groupId: Id, tenantId: Id | null, lineage: Id[] /* root first, ends with itself, 1–64 */, kind: GroupKind, state: 'active' | 'orphaned' | 'archived' }
type ActorContext = { identityId: Id, kind: IdentityKind, identityState: 'active' | 'paused' | 'suspended' | 'closure-pending' | 'closed',
  personalGroup: GroupDescription | null, memberships: ActorMembership[], readAt: Instant }
type ActorMembership = { membershipId: Id, group: GroupDescription, kind: MembershipKind, state: 'active' | 'paused' | 'suspended',
  effectiveStatus: 'active' | 'paused' | 'suspended', owner: boolean, startsAt: Instant, endsAt: Instant | null }
type GovernedGroup = { groupId: Id, tenantId: Id | null, kind: GroupKind, state: 'active' | 'orphaned' | 'archived', parentGroupId: Id | null,
  rootGroupId: Id, personalOfIdentityId: Id | null }
```

Revisioned reads, for consumers that need commit guards. `context` is checked by `workloads.verify`; `scope` and ids must be exact and a batch holds at most 100:

```ts
getIdentityStandingQuery(context: unknown): {
  standing(principalId: Id, scope: Scope, options: Consistency): Promise<Result<{ principalId: Id, kind: IdentityKind, standing: Standing, restrictions: ReasonCode[] } | null>>
}
getIdentityDirectoryQuery(context: unknown): {
  group(groupId: Id, options: Consistency): Promise<Result<(GroupDescription & { personalOf: Id | null, ownerIds: Id[] }) | null>>
  tenant(tenantId: Id, options: Consistency): Promise<Result<Pick<TenantRecord, 'tenantId' | 'parentTenantId' | 'name' | 'state' | 'jurisdiction' | 'dataRegion'> | null>>
  memberships(query: { principalId: Id } & PageQuery, options: Consistency): Promise<Result<ActorMembership[]>>
}
getIdentityGovernanceFacts(context: unknown): {
  appointment(input: { scope: Scope, principalId: Id }): Promise<Result<{ eligible: boolean, owner: boolean, ownerCount: number, restrictions: ReasonCode[] }>>
}
getIdentityAdmission(context: unknown): {
  reserve(input: Intent & { resource: Ref }): Promise<{ reservationId: Id, expiresAt: Instant }>
  consume(input: { reservationId: Id, requestDigest: string }): Promise<Receipt>
  release(input: { reservationId: Id }): Promise<Receipt>
}
```

`null` means unknown, pending or out of scope. A failure **rejects**; never `null`, partial or stale. Reads decide nothing. Personal groups are not listed as memberships. `sourceRevision` is opaque: compare for equality. A reservation lasts at most 5 seconds, is single use and cannot be renewed or moved; stale or competing ones are `reservation-conflict`. Across the suite reserve in the order Identity, Authentication, Authorisation, resource owner.

### Disclosure (Profile)

`getIdentityDisclosureContext().describe(request: DisclosureRequest, options: Consistency): Promise<DisclosureContext>`

```ts
type DisclosureRequest = { viewerId: Id, subjectIds: Id[] /* 1–100 */, groupId: Id | null }
type DisclosureContext = { viewerId: Id, groupId: Id | null, departurePolicy: DeparturePolicy | null, readAt: Instant,
  subjects: { subjectId: Id, relationship: 'self' | 'same-group' | 'former-member' | 'same-tenant' | 'none',
    standing: 'visible' | 'paused' | 'suspended' | 'closing' | 'gone',
    membershipInGroup: { kind: MembershipKind, state: MembershipState, endedAt: Instant | null } | null }[] }
```

A viewer with no membership in effect in `groupId` learns nothing about it. Personal groups never relate two people. On failure the consumer shows no name.

### Commands and queries

Every method takes `(authority: Authority, input)`. A method marked ✎ takes `Command<input>` and returns `Receipt`; others return `Result<output>`. A server caller obtains `Authority` from the same composition the routes use.

| Factory.method | Input → output | Permission |
|---|---|---|
| `getIdentitySelf().me` | `{}` → `SelfView` | self |
| `.pause` ✎, `.resume` ✎ | `{}` | self |
| `.requestClosure` ✎ | `{ leaveGroupsOrphaned?: boolean }` | self |
| `.cancelClosure` ✎ | `{}` | self |
| `getIdentityGroups().list` | `{ tenantId?: Id, state?: GroupRecord['state'], kind?: GroupKind, namePrefix?: string } & PageQuery` → `GroupRecord[]` | `groups:view` |
| `.get` | `{ groupId }` → `GroupView` | `groups:view` |
| `.create` ✎ | `{ tenantId: Id, parentGroupId: Id \| null, name: SafeName, firstOwnerId?: Id }`; a root needs `firstOwnerId` | `groups:create`; `root-groups:create` |
| `.rename` ✎ | `{ groupId, name }` | `groups:rename` |
| `.reparent` ✎ | `{ groupId, parentGroupId: Id }` | `groups:reparent` |
| `.archive` ✎, `.restore` ✎ | `{ groupId }` | `groups:archive` |
| `.delete` ✎ | `{ groupId, dispositionRefs: Ref[] }` | `groups:delete` |
| `.setRules` ✎ | `{ groupId, rules: GroupRules }` | `group-settings:manage` |
| `getIdentityOwners().list` | `{ groupId } & PageQuery` → `OwnerRecord[]` | `groups:view` |
| `.appoint` ✎, `.withdraw` ✎ | `{ groupId, identityId, evidenceRef?: Ref }` | `group-owners:manage` |
| `getIdentityMemberships().list` | `MembershipListInput` → `MembershipListItem[]` | `memberships:view` |
| `.get` | `{ membershipId }` → `MembershipListItem` | `memberships:view` or self |
| `.pause` ✎, `.resume` ✎, `.leave` ✎ | `{ membershipId }` | self |
| `.suspend` ✎, `.restore` ✎ | `{ membershipId, reasonCode }` | `memberships:suspend` |
| `.remove` ✎ | `{ membershipId, reasonCode }` | `memberships:remove` |
| `.schedule` ✎ | `{ membershipId, startsAt: Instant, endsAt: Instant \| null }` | `memberships:schedule` |
| `getIdentityInvitations().list` | `{ groupId, state?: InvitationRecord['state'] } & PageQuery` → `InvitationRecord[]` | `invitations:manage` |
| `.status` | `{ invitationId }` → `{ status: InvitationRecord['state'] }` | verified recipient or `invitations:manage` |
| `.revoke` ✎ | `{ invitationId, reasonCode }` | `invitations:manage` |
| `.decideAcceptance` ✎ | `{ invitationId, decision: 'confirm' \| 'refuse' }` | `invitations:manage` |
| `getIdentityJoinRequests().list` | `{ groupId, state?: JoinRequestRecord['state'] } & PageQuery` → `JoinRequestRecord[]` | `join-requests:decide` |
| `.join` ✎ | `{ groupId }` | own admission |
| `.withdraw` ✎ | `{ joinRequestId }` | self |
| `.decide` ✎ | `{ joinRequestId, decision: 'accept' \| 'refuse' }` | `join-requests:decide` |
| `getIdentityTenants().list` | `{ state?: TenantRecord['state'], namePrefix?: string } & PageQuery` → `TenantRecord[]` | `tenants:view` |
| `.get` | `{ tenantId }` → `{ tenant: TenantRecord, lineage: Id[] }` | `tenants:view` |
| `.listOwners` | `{ tenantId } & PageQuery` → `OwnerRecord[]` | `tenants:view` |
| `.request` ✎ | `{ name, parentTenantId: Id \| null, jurisdiction, dataRegion, ownerIdentityId: Id, requestRef: Ref, evidenceRefs: Ref[] }` | `tenants:manage` |
| `.reparent` ✎ | `{ tenantId, parentTenantId: Id \| null, mandateRefs: Ref[] }` | `tenants:manage` |
| `.transferOwner` ✎ | `{ tenantId, add: Id[], remove: Id[], mandateRefs: Ref[] }` | `tenant-owners:manage` |
| `.restrict` ✎, `.restore` ✎ | `{ tenantId, reasonCode, evidenceRefs: Ref[] }` | `tenants:manage` |
| `.requestClosure` ✎ | `{ tenantId, reasonCode, closureDueAt?: Instant }` | `tenants:close` |
| `.cancelClosure` ✎ | `{ tenantId }` | `tenants:close` |
| `getIdentityPrincipals().suspend` ✎, `.restore` ✎ | `{ identityId, reasonCode, evidenceRefs: Ref[] }` | `identities:suspend` (installation scope) |
| `getIdentityServiceAccounts().list` | `{ groupId } & PageQuery` → `ServiceIdentity[]` | `service-identities:view` |
| `.get` | `{ identityId }` → `ServiceIdentity` | `service-identities:view` |
| `.create` ✎ | `{ groupId, name, purpose: ReasonCode }` | `service-identities:create` |
| `.rename` ✎, `.restrict` ✎, `.retire` ✎ | `{ identityId, name }` or `{ identityId, reasonCode }` | `service-identities:manage` |
| `.transferCustody` ✎ | `{ identityId, fromGroupId, toGroupId, impactRefs: Ref[] }` | `service-identities:manage` |
| `.admit` ✎ | `{ identityId, groupId, startsAt?: Instant, endsAt?: Instant }` | `service-identities:admit` |
| `.leave` ✎ | `{ identityId, groupId }` | `service-identities:manage` |
| `getIdentityChanges().request` ✎ | `{ operation, scope, input: object, expectedRevisions, expiresAt?: Instant }` | the permission of `operation` |
| `.get`, `.list` | `{ changeId }` → `ChangeRecord`; `{ scope } & PageQuery` → `ChangeRecord[]` | requester or `changes:view` |
| `.cancel` ✎ | `{ changeId }` | requester |
| `.execute` ✎ | `{ changeId, requestDigest }` | the permission of the recorded operation |
| `.object` ✎ | `{ changeId, reasonCode, evidenceRef: Ref }` | affected claimant or `changes:review` |
| `getIdentityRecovery().open` ✎ | `{ target: Ref, reason, claimantRef?: Ref, evidenceRefs: Ref[] }` | `recovery:request` |
| `.get`, `.list` | `{ caseId }` → `RecoveryCase`; `{ scope } & PageQuery` → `RecoveryCase[]` | `recovery:view` |
| `.resolve` ✎ | `{ caseId, outcome: 'resolved' \| 'refused' \| 'closed', ownerIdentityId?: Id, outcomeRef: Ref }` | `orphaned-groups:recover` or `tenant-owners:manage` |
| `getIdentityAssociations().request` ✎ | `{ sourceIdentityId, target: Id \| Ref, kind, evidenceRefs: Ref[] }` | self or `associations:manage` |
| `.get` | `{ associationId }` → `Association` | self or `associations:manage` |
| `.resolve` ✎, `.revoke` ✎ | `{ associationId, outcomeRefs: Ref[] }`; `{ associationId, reasonCode }` | self or `associations:manage` |
| `getIdentityHolds().place` ✎ | `{ target: Ref, constraintRef: Ref, reviewAt: Instant }` | `legal-holds:manage` |
| `.release` ✎ | `{ holdId, constraintRef: Ref }` | `legal-holds:manage` |
| `.disposition` | `{ dispositionId }` → `Disposal` | `dispositions:view` |
| `getIdentityBreakGlass().act` ✎ | `{ action: BreakGlassReview['action'], targetId: Id, reasonCode }` | emergency authority |
| `.closeReview` ✎ | `{ reviewId, reviewReceipt: Ref }` | `break-glass-reviews:close` |
| `getIdentityExports().exportSelf` ✎ | `{ format: 'json' \| 'csv' }` | self with step-up |
| `.exportTenant` ✎ | `{ tenantId, format }` | `tenants:export` |
| `.status` | `{ exportId }` → `ExportJob` | original authority or self |
| `.content` | `{ exportId }` → `{ stream: ReadableStream<Uint8Array>, digest: string }` | original authority, rechecked |
| `.cancel` ✎ | `{ exportId }` | original authority or self |
| `getIdentityOperations().status` | `{ requestId }` → `Receipt` | original authority or self |
| `.summary` | `{ scope, from: Instant, to: Instant }` → `{ counts: Record<string, number \| 'suppressed'> }` | `reports:view` |
| `.health` | `{}` → `{ state: Readiness, checkedAt: Instant, overdue: number, oldestPendingSeconds: number }` | `operations:manage` |
| `.replay` ✎, `.retry` ✎ | `{ scope, ids: Id[] /* 1–100 */, reasonCode }` | `operations:manage` |

```ts
type SelfView = { identity: IdentityRecord, actor: ActorContext, groupNames: { groupId: Id, name: SafeName }[],
  formerGroupNames: { groupId: Id, name: SafeName }[], lastOwnerOf: Id[] }
type GroupView = { group: GroupRecord, lineage: Id[], memberCount: number, ownerCount: number }
type Readiness = 'ready' | 'restricted' | 'degraded' | 'unavailable' | 'unknown'
```

`IdentityOperation` is the closed union of `<factory>.<method>` names above and below (for example `groups.create`), exported as `IDENTITY_OPERATIONS`.

`MembershipListInput` and `MembershipListItem`:

```ts
type MembershipListInput = { groupId: Id,
  kinds?: MembershipKind[], states?: MembershipState[], standings?: Standing[],
  effectiveFrom?: Instant, effectiveTo?: Instant, owner?: boolean,
  sort?: 'started' | 'created' | 'state' | 'reference', direction?: 'asc' | 'desc', cursor?: string, limit?: number }
type MembershipListItem = MembershipRecord & { standing: Standing | null /* null: may not be disclosed to this viewer */ }
```

Without `states`, ended memberships are excluded. The effective interval selects memberships whose start-to-end period overlaps it. Fields combine with AND and values with OR, within the authorised memberships and before pagination and counts, tie-broken by `membershipId`. `reference` sorts by `membershipId`. A `standings` filter never matches an undisclosed standing. On `GET /groups/:groupId/members` several values repeat the `kind`, `state` and `standing` parameters.

### Admission by token

`getIdentityJoining()` (inputs include `subject: IdentitySubject` and `correlationId`):

| Method | Input | Output |
|---|---|---|
| `invite` | `{ groupId, kind: MembershipKind, inviteeIdentityId?: Id, membershipStartsAt?: Instant, membershipEndsAt?: Instant, delivery?: { audienceRef: Ref }, authority: Authority }` | `{ invitationId: Id, token?: string, expiresAt: Instant, requiresConfirmation: boolean }` |
| `accept`, `decline` | `{ token }` (43 base64url characters) | always `{ status: 'accepted' }` when well formed and within limits |

Without `delivery`, `token` is returned once and the caller delivers it in a link fragment (`…/invitations/accept#token=…`). With it, the secret is sealed, handed to `invitationDelivery`, erased after handoff, revocation or expiry, and not returned. Identity never holds an address. Invitations are single use. Nobody accepts their own unbound invitation, confirms their own acceptance or decides their own request. An unbound guest invitation waits for another manager's confirmation. Refusing confirmation revokes. Open joining and join requests are limited to people already in the tenant.

### Service custody and interoperability

| Function | Input → output |
|---|---|
| `getIdentityServiceIdentities().mayManageCredentials` | `{ subject, identityId, correlationId }` → `boolean` (a custody fact, not an access decision) |
| `.get` | `{ subject, identityId, correlationId }` → `ServiceIdentity`; rejects `forbidden` |
| `.describe` | `identityId` → `{ identityId, owningGroupId, ownerIds: Id[] } \| null` |
| `getIdentityScimStructure().user` / `.group` | `{ identityId, tenantId }` / `{ groupId }` → structural SCIM 2.0 `id`, `externalId`, `active`, `displayName`, `members`, `meta`; `null` if none. No name or address |

### Trusted operations

Server-only; never routes. `recordIdentityCredentialRecovery`, `recordIdentityDisposal`, `getIdentityDisposal`, `identityLegalHoldCovers`, `exportIdentityData`, `runIdentityMaintenance`, `relayIdentityOutbox` and `getIdentityTasks` take exactly the input shown, so trusted composition binds them directly. Every other function takes `(context: unknown, input)` and is verified by `workloads.verify`.

| Function | Input → output |
|---|---|
| `provisionIdentityTenant` | `Command<{ jurisdiction, dataRegion, name, ownerIdentityId: Id, requestRef: Ref, evidenceRefs: Ref[] }>` → `{ tenantId: Id }`, state `pending` |
| `bootstrapIdentityRootGroup` | `Command<{ tenantId, name, firstOwnerId: Id }>` → `{ groupId: Id }` |
| `activateIdentityTenant`, `finaliseIdentityTenantClosure` | `Command<{ tenantId, receiptRefs: Ref[] }>` → `Receipt` |
| `provisionIdentityBreakGlass` | `Command<{ homeTenantId, evidenceRefs: Ref[] }>` → `{ identityId: Id }` |
| `recordIdentityCredentialRecovery` | `{ identityId, recoveredAt: Instant, correlationId }` → `{ recorded: boolean }` |
| `recordIdentityDisposal` | `{ subject, member: string, eventId: Id, correlationId }` → `{ recorded: boolean }` |
| `getIdentityDisposal` | `{ kind: 'group' \| 'tenant', id: Id }` → `Disposal \| null` |
| `identityLegalHoldCovers` | `{ kind: 'group' \| 'tenant', id: Id }` → `boolean` |
| `correctIdentityFact` | `Command<{ record: Ref, field: string, value: string \| null, evidenceRefs: Ref[] }>` → `Receipt`; history is kept |
| `reconcileIdentityAssociation`, `finaliseIdentityClosure` | `Command<{ target: Ref, receiptRefs: Ref[] }>` → `Receipt` |
| `dispatchIdentityInvitation` | `{ invitationId, deliveryId: Id }` → `{ receipt: string }` |
| `exportIdentityData` | `{ identityId, correlationId }` → `IdentityExport \| null` |
| `exportIdentityPart`, `importIdentityPart` | `{ scope, format: 'json' }` → `ExportJob`; `Command<{ manifest: Uint8Array, dryRun: boolean /* default true */ }>` → per-record `accept \| reject \| hold` |
| `getIdentityReadiness`, `getIdentitySourceReport`, `getIdentitySourceEvents` | `{}` → `Readiness`; `{ scope, from, to }` → counts; `{ scope } & PageQuery` → `Result<IdentityEvent[]>` |
| `runIdentityMaintenance`, `relayIdentityOutbox`, `getIdentityTasks` | `{}`; `{ limit?: number }` → `{ published: number, failed: number }`; `{ name, every, run }[]` |

`IdentityExport = { identity: IdentityRecord, externalIds: { tenantId: Id, identityId: Id, externalId: string }[], memberships: MembershipRecord[], exportedAt: Instant, correlationId }`. Exports are versioned UTF-8 JSON (manifest, scope, schema revision, records, redactions, holds, coverage, digest); CSV is for tabular data and neutralises formula-leading cells. They are encrypted, expire and contain no token or credential. Import never overwrites a live conflict and grants nothing.

### Behaviour

- **Registration.** A person is `reserved` (read as `pending`) until confirmed; confirmation creates the personal group, membership and ownership atomically. Service and emergency identities are commissioned separately.
- **Self.** Pause is always available and ends access; resume needs fresh proof and restores no removed role, revoked credential or expired membership. Closure restricts at once, never blocks on a last owner (the group or tenant is restricted and a case opened) and can be cancelled before disposal. Nobody acts inside another's personal group or impersonates.
- **Groups and tenants.** One parent, same scope, no cycles; parentage grants nothing. A group and tenant always keep an eligible human owner; ordinary removal of the last is `owner-floor`, forced loss restricts and opens a case reviewed within 7 days, with no automatic appointment. Delete needs an archived group, no undeleted child, no hold and required receipts. A tenant activates only with a verified human owner and its prerequisites. `dataRegion` changes only through verified residency migration.
- **Membership.** Direct and explicit; grants no role. Effective only inside `[startsAt, endsAt)`, checked on every strong read. A paused member is hidden from ordinary members. Leaving, removal and expiry are permanent. The personal membership cannot be changed on its own.
- **Guests** have a required end, default 90 days, are never owners and are renewed only before expiry.
- **Service identities** have one owning group, join only groups of that tenant, are never guests or owners, and retirement is irreversible.
- **Associations.** Matching names or addresses never join two principals. Consolidation waits for each domain owner's receipts, keeps the survivor's personal group and retires the other. No identifier is reused.
- **Emergency accounts** use offline passkeys only and may only suspend an identity or membership, or appoint an owner to an orphaned group. The action takes effect at once, alerts platform operators and affected owners, opens a review, and spends the account until Authentication confirms passkey rotation.
- **Change requests** record intent only: no stages, votes, separation of duties or waiting periods. Procedure happens outside; `execute` applies the exact recorded digest once, with current evidence. An objection restricts or refers; it decides nothing.
- **Effects.** One transaction holds state, receipt, evidence intent and outbox. Restrictions apply on commit. No effect commits after its authority or reservation expires.

### Scheduled work

`getIdentityTasks()`: `identity:expiry` and `identity:outbox` every minute, `identity:retention` every five minutes. The host's scheduler runs them. All are idempotent, work in batches of at most 100 with leases of at most 60 seconds, retry from 5 seconds to 15 minutes with jitter, alert after 10 failures and never abandon pending work.

### Retention

Unconfirmed reservations and invitation digests go on expiry or use, remaining metadata within 30 days; join requests and receipts 90 days after their terminal state; closed records and ended-membership detail are reviewed at 90 days and removed or pseudonymised within 365 unless a lawful reason or live disclosure rule needs them; delivered event payloads 30 days; exports 24 hours. Holds stop disposal, never restore access and never expire into deletion. A restored backup stays restricted until revocations, holds, retired identifiers, reservations and outbox are reconciled.

### HTTP routes and client

Rooted at `/api/identity` (`IDENTITY_API_PREFIX`). Strict JSON of at most 64 KiB; fields are the method's input. Commands carry `requestId` and `expected` in the body; `x-correlation-id` may carry a UUID. 200 for reads and applied commands, 201 for creation, 202 for `accepted` or `held`, 503 with a status reference for `uncertain`. `no-store`, same-origin only; no unauthenticated lookup.

| Method and path | Operation |
|---|---|
| `GET /me`; `POST /me/pause`, `/me/resume`; `POST`, `DELETE /me/closure`; `POST /me/export` | `self.*`, `exports.exportSelf` |
| `GET`, `POST /groups`; `GET`, `PATCH`, `DELETE /groups/:groupId`; `POST /groups/:groupId/reparent`, `/archive`, `/restore`; `PUT /groups/:groupId/settings` | `groups.*` |
| `GET`, `POST /groups/:groupId/owners`; `DELETE /groups/:groupId/owners/:ownerId` | `owners.*` |
| `GET /groups/:groupId/members`; `GET /memberships/:id`; `POST /memberships/:id/pause`, `/resume`, `/leave`, `/suspend`, `/restore`, `/remove`; `PUT /memberships/:id/dates` | `memberships.*` |
| `GET`, `POST /groups/:groupId/invitations` (`POST` needs `delivery`); `POST /invitations/accept`, `/decline`; `GET /invitations/:id/status`; `POST /invitations/:id/revoke`, `/decision` | `invitations.*`, `joining.*` |
| `POST /groups/:groupId/join`; `GET /groups/:groupId/join-requests`; `POST /join-requests/:id/withdraw`, `/decision` | `joinRequests.*` |
| `GET /tenants`, `/tenants/:tenantId`, `/tenants/:tenantId/owners`; `POST /tenants/requests`; `POST /tenants/:tenantId/reparent`, `/owners/transfer`, `/restrict`, `/restore`, `/closure`, `/export`; `DELETE /tenants/:tenantId/closure` | `tenants.*`, `exports.exportTenant` |
| `POST /principals/:id/suspend`, `/restore` | `principals.*` |
| `GET`, `POST /groups/:groupId/service-identities`; `GET`, `PATCH /service-identities/:id`; `POST /service-identities/:id/restrict`, `/retire`, `/custody`, `/memberships`; `DELETE /service-identities/:id/memberships/:groupId` | `serviceAccounts.*` |
| `POST /changes`; `GET /changes/:id`; `GET /groups/:groupId/changes`; `POST /changes/:id/cancel`, `/execute`, `/objection` | `changes.*` |
| `POST`, `GET /recovery`; `GET /recovery/:caseId`; `POST /recovery/:caseId/resolve`; `POST /associations`; `GET /associations/:id`; `POST /associations/:id/resolve`, `/revoke` | `recovery.*`, `associations.*` |
| `POST /emergency/actions`, `/emergency/reviews/:reviewId/close` | `breakGlass.*` |
| `POST /holds`, `/holds/:id/release`; `GET /dispositions/:id` | `holds.*` |
| `GET /exports/:id`, `/exports/:id/content`; `POST /exports/:id/cancel` | `exports.*` |
| `GET /operations/:requestId`, `/reports`, `/health/detail`; `POST /operations/replay`, `/retry` | `operations.*` |

`useIdentity()` has one typed method per route, named `<factory><Method>` (`groupsCreate`, `membershipsLeave`), taking the method's input and resolving to its `Receipt` or `Result`. It decides nothing and rejects with the error body. Where a route serves two factories the client method follows the factory that defines the operation: `POST /groups/:groupId/invitations` is `joiningInvite`, and `GET` on the same path is `invitationsList`.

### Events

Written with the change and delivered at least once. Deduplicate by `eventId`, discard an older `aggregate.version`, reread on a gap and **ignore unknown types**. An event is never permission.

```ts
type IdentityEvent = { eventId: Id, type: string, schemaVersion: 2, occurredAt: Instant, recordedAt: Instant, correlationId: CorrelationId,
  causeId: Id | null, actorId: Id | null, scope: Scope, aggregate: { type: string, id: Id, version: number }, tenantId: Id | null, data: object }
```

`data` holds identifiers, states, codes and instants only: never a name, token or evidence. `m` = `{ membershipId, identityId, groupId }`.

| Types | `data` |
|---|---|
| `identity.reserved`, `.reservation-cancelled`, `.provisioning-expired`, `.paused`, `.resumed`, `.renamed`, `.closure-cancelled`, `.recovery-restricted`, `.retired` | `identityId` |
| `identity.provisioned` | `identityId, kind, homeTenantId, personalGroupId \| null` |
| `identity.suspended`, `.reinstated` | `identityId, reasonCode, changeId \| null` |
| `identity.closure-requested`, `.closed` | `identityId, closesAt`; `identityId, personalGroupId \| null` |
| `identity.rehoming-scheduled`, `.rehomed` | `identityId, tenantId, at`; `identityId, fromTenantId, toTenantId` |
| `identity.retention-applied` | `counts` |
| `membership.added`, `.dates-changed`, `.ended` | `m, kind, owner, startsAt, endsAt \| null`; `m, startsAt, endsAt \| null`; `m, endReason, reasonCode \| null` |
| `membership.paused`, `.resumed`, `.suspended`, `.reinstated` | `m` (with `reasonCode` for suspension) |
| `group.created`, `.reparented`, `.owners-changed`, `.settings-changed` | `groupId, lineage, foundingOwnerId`; `groupId, previousLineage, lineage`; `groupId, added[], removed[]`; `groupId, changed[]` |
| `group.renamed`, `.orphaned`, `.restricted`, `.restored`, `.recovered`, `.archived`, `.deleted`, `.disposal-due`, `.disposal-overdue` | `groupId` (deletion adds `tenantId, kind, disposal`; overdue adds `members[]`) |
| `tenant.created`, `.activated`, `.reparented`, `.restricted`, `.restored`, `.owners-changed`, `.closing`, `.closing-cancelled`, `.closed`, `.disposal-due`, `.disposal-overdue`, `.exported` | `tenantId` with state facts |
| `invitation.issued`, `.accepted-pending`, `.accepted`, `.refused`, `.declined`, `.revoked`, `.expired` | `invitationId, groupId` |
| `join-request.created`, `.decided`, `.withdrawn`, `.expired` | `joinRequestId, groupId, identityId, state` |
| `change.requested`, `.held`, `.applied`, `.rejected`, `.cancelled`, `.expired` | `changeId, state` |
| `recovery.opened`, `.restricted`, `.disputed`, `.resolved`, `.refused`, `.closed` | `caseId, state` |
| `association.requested`, `.linked`, `.revoked`, `.consolidated` | `associationId, state` |
| `legal-hold.placed`, `.ended` | `holdId, target` |
| `break-glass.used`, `.review-closed` | `reviewId, breakGlassIdentityId, action, targetId` |
| `disposition.export-ready`, `.disposed`, `.retained`, `.corrected` | `targetId, state` |

`PROFILE_CONSUMED_EVENT_TYPES` and `AUTHENTICATION_CONSUMED_EVENT_TYPES` list those consumers' types.

### Errors

Calls reject with `IdentityError { code, detail, reason?, retry }`; HTTP bodies are `{ code, detail, messageKey: 'identity.<suffix>', reason? }`. `detail` is `identity.<suffix>`, mapped through `identityErrorCatalogue` for Error Normalisation.

| `code` (HTTP) | `detail` suffixes |
|---|---|
| `unauthenticated` (401) | `unauthenticated` |
| `forbidden` (403) | `forbidden`: refused **or does not exist**, never which |
| `insufficient-assurance` (403) | `insufficient-assurance` |
| `validation-failed` (400) | `invalid-input`, `invitation-invalid` (never from accept or decline) |
| `conflict` (409) | `invalid-evidence`, `procedure-required`, `stale-revision`, `idempotency-conflict`, `reservation-conflict`, `invalid-transition`, `membership-conflict`, `owner-floor`, `hierarchy-conflict`, `restricted` |
| `rate-limited` (429) | `rate-limited` |
| `unavailable` (503) | `clock-unavailable`, `dependency-unavailable`, `outcome-uncertain`, `internal` |
| `not-found` (404) | `not-found`, only to callers entitled to know |

Retry: reread then retry a `conflict`; retry `rate-limited` and `unavailable` later; for `outcome-uncertain` query `operationStatus`.

### Audit and diagnostics

Every command records audit source evidence `identity.<operation>.<status>`, plus `identity.access.denied`, `identity.directory.disclosed`, `identity.export.disclosed`, `identity.emergency.review-overdue` and `identity.reconciliation.failed`: actor or workload, action, scope, revision, assurance, correlation, outcome and reason. Where independent custody is mandatory and unavailable, the change is refused or held. Diagnostic codes, prefixed `identity.`: `operation.failed`, `validation.rejected`, `authority.refused`, `dependency.unavailable`, `clock.unavailable`, `invariant.violation`, `reservation.conflict`, `outbox.delayed`, `outbox.failed`, `reconciliation.failed`, `recovery.overdue`, `capacity.throttled`, `lifecycle.ready`, `lifecycle.restricted`, `restore.fenced`. Neither carries names, secrets, raw requests or error text.

### Contract helpers

`./contracts` exports a schema for every type above, the constants `IDENTITY_OPERATIONS`, `IDENTITY_PERMISSIONS`, `IDENTITY_EVENT_TYPES`, `IDENTITY_POLICY_BOUNDS`, `STEP_UP_REQUIREMENTS`, `IDENTITY_MAX_STALENESS_SECONDS` (30), `DISCLOSURE_MAX_SUBJECTS` (100), `identityErrorCatalogue`, and pure rules for substitutes: `identityTransition`, `effectiveStatus`, `signInOutcome`, `standingOf`, `checkSafeName`, `confusableSkeleton`, `wouldCreateCycle`, `meetsStepUp`, `refuseAuthority`, `identityCommandBytes`, `refuseBreakGlass`, `invitationRequiresConfirmation`, `resolveIdentityPolicy`, `scimActive`, `scimVersion`.

## Permissions

The composition registers `IDENTITY_PERMISSIONS`; each is prefixed `identity.`.

| Risk | Permissions |
|---|---|
| low | `groups:view`, `memberships:view`, `service-identities:view`, `tenants:view`, `changes:view`, `recovery:view`, `dispositions:view`, `reports:view` |
| medium | `groups:create`, `groups:rename`, `invitations:manage`, `join-requests:decide`, `memberships:remove`, `memberships:suspend`, `memberships:schedule`, `recovery:request`, `changes:review` |
| high | `root-groups:create`, `groups:archive`, `group-settings:manage`, `service-identities:create`, `service-identities:manage`, `service-identities:admit`, `identities:suspend`, `tenants:export`, `break-glass-reviews:close`, `operations:manage` |
| critical | `groups:reparent`, `groups:delete`, `group-owners:manage`, `tenants:manage`, `tenants:close`, `tenant-owners:manage`, `orphaned-groups:recover`, `associations:manage`, `legal-holds:manage` |

Risk does not by itself require a procedure. Removing or suspending an owner needs `group-owners:manage`. Own-principal actions need no permission and cannot be delegated. Membership and hierarchy grant nothing.

| Assurance | Required |
|---|---|
| low, medium | Verified current session |
| high, critical | AAL2 at most 5 minutes old; phishing resistant for privileged administration |
| own closure, export, recovery, association, restoration | Authentication at most 5 minutes old |
| own pause | Current reauthentication as Authentication requires; never elevated assurance |

Unknown assurance, time or standing denies.

## Screens

| Screen | Default path |
|---|---|
| Own account, groups, closure and export | `/account/groups` |
| Own recovery and associations | `/account/identity/recovery` |
| Group: members, owners, admission, changes, service identities | `/groups/:groupId` |
| Invitation acceptance (token stays in the fragment) | `/invitations/accept` |
| Change and its external procedure link | `/changes/:changeId` |
| Administration | `/admin/identity`, `/groups`, `/tenants`, `/tenants/:tenantId`, `/service-identities`, `/recovery`, `/operations` (each under `/admin/identity`) |

Components (props): `IdentityAccount`, `IdentityGroup` (`groupId`), `IdentityMembers` (`groupId`), `IdentityOwners` (`groupId`), `IdentityInvitations` (`groupId`), `IdentityInvitationResponse`, `IdentityJoinRequests` (`groupId`), `IdentityChanges` (`groupId`), `IdentityChange` (`changeId`), `IdentityServiceIdentities` (`groupId`), `IdentityTenants`, `IdentityTenant` (`tenantId`), `IdentityRecovery`, `IdentityOperations`, `IdentityPersonName` (`identityId`; override it to show names under Profile's rules), `IdentityAlert` (`tone`, `title`, `focusOnMount`), `IdentitySignedOut`, `IdentityUnavailable` (`code`). Composables: `useIdentityText()`, `useIdentityRoutes()`, `useIdentityAction()`. Wording and locales come from `app.config` `identity.messages`.

Screens show pending, held, uncertain, partial and unavailable states distinctly, keep `requestId` on resubmission and clear a context's data on switching. They send `X-Frame-Options: DENY`, `frame-ancestors 'none'`, `Referrer-Policy: no-referrer` and `Cache-Control: no-store`, use semantic theme tokens, work unstyled and meet WCAG 2.2 AA. Contextual help: `identity.self`, `.groups`, `.memberships`, `.admission`, `.invitations`, `.tenants`, `.service-identities`, `.changes`, `.recovery`, `.operations`, `.integration`, `.errors`, `.privacy`, `.emergency`, `.status`. Source catalogue `en-GB`; families `identity.screen.*`, `identity.state.*`, `identity.permission.*`, `identity.<error-suffix>`, `identity.validation.*`, `identity.feedback.*`.

## Headless surface

With `identity.presentation: false`, every function, route and event remains. A custom screen keeps server checks, never reveals existence behind `forbidden`, keeps tokens out of server URLs, logs and referrers, and serves administration non-cacheable, non-frameable and `no-referrer`.

## You will hit this

- **`forbidden` for something that does not exist**, and `accepted` for an unusable invitation, are deliberate.
- **`procedure-required`:** the composition supplied no disposition. Absence of a procedure service is not absence of a requirement.
- **Every mutation returns 403:** the base URL is unset or differs from the origin.
- **Nothing expires or is delivered:** run `getIdentityTasks()` and supply `eventPublisher` and `clock`.
- **Pause is not leaving.**
- **Group, tenant and service names must not be personal data.**

## Changes from contract version 1

| Removed or changed | What a host or consumer does |
|---|---|
| Approvals engine: `getIdentityApprovals()`, `PendingChange`, `approvalPolicy` port, `/changes/:id/decision`, `approval.*` events, `group.change-approvals`, `GroupSettings.approvals` | Remove the approval wiring. Supply dispositions and completion evidence through `authority`; use `getIdentityChanges()` to stage intent |
| Safety periods, published delays and recovery holds, `IdentitySafetyPeriods` | Remove the settings; express any waiting period in the external procedure |
| Permission `identity.group-approvals:manage` | Remove it from catalogues and roles |
| `accessDecision` and `subjectResolver` ports | Replace with `authority`; add `clock`, `cryptography`, `workloads` |
| `GovernedGroup` loses `approvals`, `safetyPeriods`, `requester` (Authorisation) | Take rules and holds from their owners; use `getIdentityGovernanceFacts` for eligibility |
| Disclosure batch 200 → 100 (Profile) | Split larger lookups |
| Tree depth: `lineage` may hold 64 entries | Accept up to 64 |
| `getIdentityGovernance()`, `getIdentityLifecycle()`, `getIdentityQueries()`; other `getIdentityJoining()` methods | Use the factories in *Commands and queries* |
| `/break-glass/actions` | Use `/emergency/actions` |
| `invite` also takes `authority` (IAM Integration) | Pass the `Authority` for the request |
| The platform group has `tenantId: null` in `GroupDescription` and `GovernedGroup` | Accept installation scope |
| Operator functions take a workload context and a command, not a pool; `exportIdentityTenantData` is removed | Update operator scripts; use `getIdentityExports().exportTenant` |
| Service identity `list`, `rename` and `leave` | Use `getIdentityServiceAccounts()` |
| Identity, group, membership and other records use `revision`, `standing` and `updatedAt` | Update any reader of exports or records |
| Invitation and join-request states, `JoinRequestRecord` decisions (`approve` → `accept`) | Use the states above |

Unchanged: the version 1 methods of `getIdentityProvisioning`, the read shapes of `getIdentityDirectory` and `getIdentityDisclosureContext` except as listed, `mayManageCredentials`, `get` and `describe` of `getIdentityServiceIdentities`, `getIdentityScimStructure`, `identityLegalHoldCovers`, disposal receipts, event names consumed by Profile and Authentication, the version 1 error `code` values (`not-found` is added) and all other permissions. Data migration keeps identifiers, provenance, memberships and both trees; pending changes are cancelled, not applied; safety periods are dropped; an uncertain tenant owner enters restricted review; an out-of-bounds setting must be corrected before composition.

## Ownership and relationships

| Counterpart | Gives Identity (through the composition) | Takes from Identity |
|---|---|---|
| Authentication | Verified caller, credential and recovery receipts, passkey rotation | Provisioning, sign-in status, service custody, events |
| Authorisation | Decisions bound to the request | Directory, standing, governance facts, admission |
| Profile | Display names, through the host's component | Disclosure context, lifecycle events |
| Policy, Workflow | Dispositions and completion evidence | Intent and receipts |
| Audit, Notifications, Reporting, Search, Message Queue, Scheduler | Custody, delivery and execution | Evidence, events, tasks, scoped measures |

Identity stores only identifiers, states, codes, instants, digests, sealed short-lived delivery secrets and group, tenant and service names, isolated by tenant in code and in the database. Identifiers and relationships are personal data.

## Open consumer requests

Recorded for the owner; not part of this contract.

| Consumer | Request | Effect meanwhile |
|---|---|---|
| User | Delivery status on `InvitationRecord` | Delivery is not shown |
| User | A bounded batch read of memberships by ID | Name matches are read one at a time |

## Test substitutes

Implement the functions used with the shapes above, validated by the `./contracts` schemas and its pure rules; run `identityDirectoryConformance({ directory, fixture, boundedStalenessSeconds: 30 })` (`fixture`: `seed`, `endMembership`, `breakSource`, `restore`, `advanceSeconds`; each result `{ name, run }` is a test). Reproduce `null` for unknown, rejection for failure, hidden resources, step-up, missing procedure, owner floor, tenant isolation, immediate restriction and expiry, duplicate and late events, repeated `requestId` and `uncertain`. Substitutes stay in test configuration and prove no integration.

## Acceptance

Accepted when everything above works against real PostgreSQL 18; concurrent confirmation creates one personal group; isolation, owner floor, admission, revocation and evidence refusals are proven negatively; a consumer composes from this file within 50 lines; screens pass WCAG 2.2 AA; and these targets are measured: with 100 tenants, 100,000 principals, 500,000 memberships, 10,000 groups and 100 clients, 100 strong reads and 20 mixed writes a second for 15 minutes, p95 at most 150 ms and 500 ms; read deadline 2 seconds, command 5 seconds; revocation confirmed downstream within 60 seconds; at most 15 minutes of data loss and 4 hours to restore. Integrated acceptance also needs real Authentication, Authorisation and Profile bindings.

## Versioning

Adding a function, route, permission, event type or optional input keeps the major version. Removing or narrowing anything, adding a field to a strict record or requiring more of the host needs a new one.

### Message Queue standing-query binding (target v2)

The existing `getIdentityStandingQuery(context).standing(principalId, scope, {consistency:'strong'})` is the sufficient target read; no new export. For MQ tenant group ownership select `{kind:'group',tenantId,groupId:owningGroupId}`; for truly installation-owned transport select `{kind:'installation'}` on the verified installation service only. Workloads.verify binds the actual workload ID, permitted operation, exact scope and validity; match it to the authenticated service principal (kind service); person standing is queried for the actual authenticated person. Only complete strong, active result with no applicable restriction, matching principal/kind, current workload validity and source revision qualifies standing. An inactive/unknown identity or group/tenant cannot permit; for tenant context also query the relevant directory/tenant and group state when applicable. Independent authorisation checks current resource ownership and access; standing grants no role, inherited group rights, transfer of ownership or approval. Before each consequential admission re-read strong facts, compare the observed revision and reject change/uncertainty. No conversion of workload into a person or cross-installation identity. Server-only; v1 reads unchanged. This clarifies the owner-side standing facet without an MQ dependency.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for new owned opaque identifiers; New identifier validation. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(7)`. Accept only `result.ok === true` with the requested supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. 
Use the published `validate-uuid` operation, `validateUuid(input, 7)` for newly allocated v7 identifiers; use `validateUuid(input)` for existing supported v4/v7 identifiers, and accept only `ok: true, value: true`; use `formatUuid` for canonical conversion where needed. Reject malformed or inappropriate versions using the existing owner error contract; preserve previously authorised legacy identifiers under Identity's existing compatibility rules. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.


## Process source cooperation facet (target compatibility 1)

These are additive, server-only, compatibility-1 target projections of this owner's existing public service, not a replacement contract, new runtime dependency on Process, new HTTP route, new permission, alternative owner, or claim of implementation. The source's context and reference types are structural projections; a recipient validates them, does not trust request values or widen scope. The source event identifies the registered workload and current actor/authority independently; authenticate the invoking workload, re-establish current authority, deadline and purpose, validate the exact source, subject, scope, revision and allowed operation using owner-public bindings. Source Scope remains the actual source scope; provider-owned references use their actual context and a separately qualified association to the source; do not fabricate a tenant/group, elevate personal use to installation, or assume scope from identity, a UUID, role, membership or reference. Tenant-wide uses the exact independently verified tenant and authority anchor only; personal uses the permanent group and its actual tenant or null. An optional mode unsupported in the actual scope refuses; mandatory unavailable operations fail closed. Scope, revision, observedAt, validUntil and provenance on verified query results reflect independently qualified current facts; partial, stale, denied or unrepresentable facts do not become confirmed. Safe codes only; no sensitive data or protected existence in refusal. Command UUID is stable, exact input and source fingerprint; same identity and content reconciles original result, conflicting identity refuses, unknown is reconciled before any repeat. Provider implementation owns this projection and native mapping; host only supplies composed owner projection, never access, retry, data or business mappings.

The following projection is supplied by the owner through its composed service, retaining the native target's operations and behaviour.

```ts
export type ProcessSourceScope =
  | { installationId: string; kind: 'installation' }
  | { installationId: string; kind: 'tenant'; tenantId: string }
  | { installationId: string; kind: 'group'; tenantId: string; groupId: string }
  | { installationId: string; kind: 'personal'; tenantId: string | null; groupId: string }
export type ProcessSourceRef = { owner: string; type: string; id: string; scope: ProcessSourceScope; revision?: string }
export type ProcessBindingCall<E> = { event: E; scope: ProcessSourceScope; purpose: string; correlationId: string; deadline: string; signal?: AbortSignal }
export type ProcessQualification<T> =
  | { status: 'verified'; value: T; scope: ProcessSourceScope; source: ProcessSourceRef; revision: string; observedAt: string; validUntil: string }
  | { status: 'refused' | 'unavailable' | 'unknown'; code: string }
export type ProcessBindingCommand = { commandId: string; expectedRevision?: string; source: ProcessSourceRef }
export type ProcessBindingReceipt<T> =
  | { status: 'committed'; value: T; receipt: ProcessSourceRef; revision: string }
  | { status: 'pending' | 'unknown'; reconciliation: ProcessSourceRef; code: string }
  | { status: 'refused'; code: string }
export type ProcessIdentityStanding = { actor: ProcessSourceRef; kind: 'person' | 'service'; active: boolean;
  groups: readonly { ref: ProcessSourceRef; active: boolean; direct: boolean; owner: boolean }[];
  personalGroup?: ProcessSourceRef }
export type ProcessScopeIdentity = { scope: ProcessSourceScope; active: boolean; authorityAnchor?: ProcessSourceRef;
  personalOwner?: ProcessSourceRef }
export interface ProcessIdentityFacet<E> {
  qualifyScope(c: ProcessBindingCall<E>): Promise<ProcessQualification<ProcessScopeIdentity>>
  qualifyPrincipal(c: ProcessBindingCall<E>, principal: ProcessSourceRef): Promise<ProcessQualification<ProcessIdentityStanding>>
  qualifyGroup(c: ProcessBindingCall<E>, group: ProcessSourceRef): Promise<ProcessQualification<{ active: boolean; ownScope: ProcessSourceScope; membersEligible: boolean }>>
}
```

Project getIdentityDirectoryQuery, getIdentityStandingQuery and current authorised directory/governance facts. The tenant-wide anchor is the exact independently established founding/root group of that tenant, not guessed from an arbitrary group or used as source ownership. A personal context verifies the unique permanent group, owner and home scope (null tenant only if truly installation-personal). No permissions or membership invented; groups and member eligibility are qualified; ambiguous/absent/inactive references refuse affected use. Revalidate before any role change.
