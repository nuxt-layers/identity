# Identity — Consumer Contract

> **In short:** compose Identity as a Nuxt layer, give it a PostgreSQL pool and server-side authority ports, and consume only the server functions, HTTP routes, events and components declared here. Identity owns principals, groups, tenants and memberships; it never holds credentials, personal profiles or permission decisions.

| Status | Value |
|---|---|
| Document | **Target contract**, contract version 2 (`2.0.0-target`) |
| Implemented today | Contract version 1, package `0.0.0`. Everything not marked **[v2]** is implemented as version 1 |
| Not implemented | Everything marked **[v2]**. No implementation, release or verification of version 2 exists |
| Compatibility | Version 2 only adds. Every version 1 export, function, route, permission, error code, event type and schema keeps its name and shape |
| Deprecated in version 2 | Identity's built-in approvals engine and safety periods (see *Governance and evidence*). Still available; removal needs a later contract version |
| Behaviour that changes in version 2 | Sensitive actions require authentication at most 5 minutes old (version 1: 15 minutes, `critical` only). Some limits narrow for new settings only (see *Settings*) |

Markers: unmarked items behave as described today. **[v2]** items are specified but unavailable: calling one on version 1 fails because it does not exist. Consumers may build against **[v2]** items with a substitute (see *Test substitutes*), never assume them in production.

## Install

Add `"@nuxt-layers/identity": "github:nuxt-layers/identity#master"` to the host's `dependencies`, resolve with pnpm and commit the lockfile (CI installs with `--frozen-lockfile`). Requires Nuxt `^4.5.0`, Node.js `>=22`, PostgreSQL 16 or later (version 2 is accepted against 18) and a `pg`-compatible driver installed by the host.

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  extends: ['@nuxt-layers/identity'],
  identity: { presentation: true, pages: { enabled: true } },
})
```

```ts
// server/plugins/identity.ts
export default defineNitroPlugin(() => {
  composeIdentity({ database: { dialect: 'postgres', pool: runtimePool }, accessDecision, approvalPolicy, subjectResolver, eventPublisher })
})
```

`composeIdentity` is the one composition call. With `database` alone it starts **refusal-only**: every privileged decision is denied, no approver qualifies, every caller is anonymous and outbox delivery fails. That is a safe start, not a working installation. Composition of all capability-specific wiring stays within 50 lines.

Before first use, an operator applies the schema with a separate privileged pool: `migrateIdentityDatabase({ pool: migrationPool, runtimeRole, schema? })`. The runtime role must own nothing, not be a superuser and not have `BYPASSRLS`.

### Package entry points

| Import | Contents |
|---|---|
| `@nuxt-layers/identity` | The Nuxt layer |
| `@nuxt-layers/identity/contracts` | Schemas (Zod), types, constants and pure helpers. Imports only `zod` |
| `@nuxt-layers/identity/conformance` | `identityDirectoryConformance` |
| `@nuxt-layers/identity/capability` | `capability.json` |
| `@nuxt-layers/identity/presentation` | Messages, message formatting, semantic classes, deliberate colour pairings |
| `@nuxt-layers/identity/tailwind.css` | Presentation source paths |

Server functions are Nitro auto-imports. Nothing else is public: never import `server/internal`, migrations or database objects.

## Settings

| Setting | Default | Meaning |
|---|---|---|
| `NUXT_IDENTITY_BASE_URL` (`runtimeConfig.identity.baseUrl`) | empty | Public origin. Mutations need a matching `Origin` or `Referer`; empty refuses all mutations |
| `NUXT_PUBLIC_IDENTITY_LOCALE` (`runtimeConfig.public.identity.locale`) | `en-GB` | Screen locale |
| `runtimeConfig.public.identity.routes.signIn` | `/sign-in` | Sign-in destination |
| `runtimeConfig.public.identity.routes.{account,group,invitation,change}` | the paths in *Screens* | Links between screens |
| `identity.presentation` | `true` | `false` registers no pages, components or styles |
| `identity.pages.enabled` | `true` | `false` keeps components without pages |
| `identity.pages.paths` | *Screens* | `group` keeps `:groupId`; `change` keeps `:changeId` |
| `database.schema` | `identity` | `^[a-z_][a-z0-9_]{0,62}$` |
| `policy` | secure defaults | `IdentityPolicyInput`, below. Loosening past a default needs `riskTreatment` |

### Policy

`IdentityPolicyInput` takes any of these, plus `jurisdictions` (default `['uk-gdpr']`), `dataRegions` (`['uk']`), `defaultHomeTenantId` and `platformGroupId` (both `null`), `disposalParticipants` (`[]`) and `riskTreatment` (`null`).

| Key | Default | Bounds (v1) | **[v2]** bounds for new values |
|---|---|---|---|
| `closureGraceDays` | 30 | 7–90 | 7–30 |
| `pendingConfirmationHours` | 24 | 1–72 | 0.25–24 (`reservationLifetime`) |
| `invitationExpiryDays` | 14 | 1–30 | 5 minutes–14 days |
| `approvalExpiryDays` | 7 | 1–14 | unchanged; join requests gain their own `joinRequestLifetimeDays` 7 (1–30) |
| `publishedDelayHighHours` / `publishedDelayCriticalHours` | 72 / 168 | 24–336 / 72–720 | deprecated |
| `orphanRecoveryDelayDays` / `recoveryHoldHours` | 14 / 72 | 7–60 / 24–336 | deprecated |
| `guestTermDays` | 90 | 1–365 | unchanged |
| `maxHierarchyDepth` | 10 | 1–32 | unchanged |
| `invitationsPerInviterPerHour`, `invitationsPerGroupPerDay`, `acceptanceAttemptsPerHour` | 50, 200, 20 | 1–500, 1–5000, 1–100 | unchanged |
| `tenantClosingNoticeDays` | 30 | 30–180 | unchanged |
| `retentionOutboxDays`, `retentionInvitationDays` | 30, 90 | 7–365, 14–365 | unchanged; unused invitation digests are removed on expiry or use |
| `retentionJoinRequestDays` | 365 | 30–2555 | default 90 |
| `retentionGovernanceChangeDays`, `retentionBreakGlassReviewDays` | 730, 2555 | 365–2555, 730–2555 | unchanged |

`resolveIdentityPolicy(input)` returns the frozen `IdentityPolicy` or throws `TypeError`. **Upgrades keep effective values:** narrowed bounds and changed defaults apply to new installations and new amendments. An existing value outside a **[v2]** bound keeps working and readiness reports `degraded` until amended.

**[v2]** settings: `identity.exportLifetimeHours` 24 (1–24); `identity.pageSize` 25 and `identity.batchLimit` 100 (1–100); `identity.rateLimit` 120 reads and 30 mutations per minute per person, 1,000 reads per minute per workload. Page size applies to new queries only; the version 1 member list stays at 100.

## Host passes

| Port | Shape | Required | Without it |
|---|---|---|---|
| `database` | `{ dialect: 'postgres', pool: { query(text, values?), connect(), end() }, schema? }` | Yes | Composition throws |
| `accessDecision` | `decide({ subject, permission, groupId, correlationId }) → Promise<AccessDecision>` | For protected operations | Deny all |
| `approvalPolicy` | `riskOf(permission)`, `qualifies({ approverId, permission, groupId })`, `countQualifying({ permission, groupId, excludingId, limit })`, all async | For built-in approvals | No approver |
| `subjectResolver` | `resolve(event) → Promise<IdentitySubject \| null>` | For HTTP | Anonymous (401) |
| `eventPublisher` | `publish(event: IdentityEvent) → Promise<void>`; rejects when undelivered | For relay | Delivery refused |
| `clock` | `now(): Date` | No | System clock |
| `policy` | `IdentityPolicyInput` | No | Secure defaults |

Each has an individual `provideIdentity{Database,AccessDecision,ApprovalPolicy,SubjectResolver,EventPublisher,Clock,Policy}(port)` and `useIdentity…()` counterpart. A missing mandatory port raises `IdentityCompositionError(port)`. A port that throws or answers malformed data fails the operation with `unavailable`; nothing defaults to allow.

```ts
type IdentitySubject = { principalId: Id, authenticatedAt: Instant, assurance: { level: 'aal1' | 'aal2', phishingResistant: boolean } }
type StepUpRequirement = { minimumLevel: 'aal1' | 'aal2', phishingResistant: boolean, maxAuthenticationAgeSeconds: number | null }
type AccessDecision =
  | { allowed: true }
  | { allowed: false, reason: 'not-permitted' }
  | { allowed: false, reason: 'insufficient-assurance', requirement: StepUpRequirement }
```

The subject comes only from a verified server session. `principalId` is Identity's identifier.

### **[v2]** ports

`composeIdentity` also accepts the following. Supplying both a shared port and its version 1 counterpart is a composition error.

```ts
// Shared ADR-0012 shapes; alternatives to subjectResolver and accessDecision.
resolveCaller(event): Promise<{ tenantId: Id | null, subjectId: Id | null, assurance: IdentitySubject['assurance'] & { authenticatedAt: Instant } | null }>
decide(caller, action: IdentityPermissionName, resource: { kind: 'group' | 'tenant' | 'identity' | 'installation', id: Id | null }): Promise<{ allowed: boolean, reason: string }>
// Governing rules and procedural completion, evaluated by the composition, never by Identity.
procedure.disposition(intent: CommandIntent): Promise<
  | { status: 'not-applicable', authorityRef: string, validUntil: Instant }
  | { status: 'completed', evidence: CompletionEvidence }
  | { status: 'required' | 'unknown' }>
// Verified callers of the trusted server-only operations.
workloads.verify(context: unknown, operation: string): Promise<{ workloadId: string, scope: Scope, validUntil: Instant } | null>
// Protected delivery of an invitation secret; the only holder of the recipient's address.
invitationDelivery.deliver(input: { invitationId: Id, audienceRef: Ref, secret: string }): Promise<{ receipt: string }>

type CommandIntent = { operation: string, scope: Scope, requestId: string, requestDigest: string, expectedRevisions: Revisions, actorId: Id }
type CompletionEvidence = CommandIntent & { evidenceRef: string, procedureRevision: string, issuedAt: Instant, expiresAt: Instant }
type Scope = { kind: 'installation' } | { kind: 'tenant', tenantId: Id } | { kind: 'group', tenantId: Id, groupId: Id } | { kind: 'personal', identityId: Id }
type Revisions = Record<string, number>
type Ref = { owner: string, type: string, id: string, scope: Scope, version?: string }
```

Missing, `required` or `unknown` disposition refuses with `procedure-required`. Evidence that does not match the intent exactly, is expired or was used before refuses with `invalid-evidence`. A verified `not-applicable` executes at once: Identity invents no approval or waiting period. A confirmed absence needs no live provider call.

## Client and server functions

### Common types

```ts
type Id = string       // lower-case UUIDv7 issued by Identity
type CorrelationId = string // any lower-case UUID
type Instant = string  // ISO 8601 UTC
type ReasonCode = string // ^[a-z][a-z0-9]*(-[a-z0-9]+)*$, at most 64
type SafeName = string // 1–100 code points; see checkSafeName
type IdentityKind = 'person' | 'service' | 'break-glass'
type IdentityState = 'pending' | 'active' | 'paused' | 'suspended' | 'closure-pending' | 'closed'
type GroupKind = 'personal' | 'standard'
type GroupState = 'active' | 'orphaned' | 'archived'          // records may also be 'deleted'
type MembershipKind = 'member' | 'guest'
type MembershipState = 'active' | 'paused' | 'suspended' | 'ended'
type EffectiveStatus = MembershipState | 'not-started'
type EndReason = 'left' | 'removed' | 'expired' | 'identity-closed' | 'group-archived' | 'group-deleted'
type RiskLevel = 'low' | 'medium' | 'high' | 'critical'
type Consistency = { consistency: 'strong' | 'bounded' }      // bounded is at most 30 seconds old
```

Every exported record is a strict object: unknown fields are refused. Identifiers are opaque; never derive them from names or addresses. Server functions take `correlationId` and, where a person acts, a verified `subject`. Each rejects with `IdentityError`.

### Records

```ts
type IdentityRecord = { identityId: Id, kind: IdentityKind, state: IdentityState, previousState: 'active' | 'paused' | 'suspended' | null,
  homeTenantId: Id, personalGroupId: Id | null, ownerGroupId: Id | null, createdAt: Instant, stateChangedAt: Instant, deadlineAt: Instant | null, version: number }
type TenantRecord = { tenantId: Id, externalId: string | null, state: 'active' | 'closing' | 'closed', jurisdiction: string, dataRegion: string,
  createdAt: Instant, closesAt: Instant | null, version: number }
type DeparturePolicy = { attribution: 'keep-name' | 'pseudonymise' | 'anonymise', historyVisibility: 'all-members' | 'administrators' | 'nobody',
  deletionRequests: 'anonymise' | 'erase-where-lawful' | 'review', retentionReasons: ReasonCode[] /* max 16 */ }
type GroupSettings = {
  joining: { requests: boolean, open: boolean, invitationAcceptance: { member: 'immediate' | 'confirm', guest: 'immediate' | 'confirm' } },
  pausing: 'allowed', guests: { allowed: boolean, termDays: number },
  approvals: { required: { low: 0 | 1, medium: 0 | 1, high: 1 | 2, critical: 1 | 2 }, referenceRequired: boolean },
  onArchive: 'end-memberships' | 'read-only', departure: DeparturePolicy }
type GroupRecord = { groupId: Id, tenantId: Id, kind: GroupKind, parentGroupId: Id | null, name: SafeName | null, externalId: string | null,
  state: GroupState | 'deleted', settings: GroupSettings | null, createdAt: Instant, version: number }
type MembershipRecord = { membershipId: Id, identityId: Id, groupId: Id, tenantId: Id, kind: MembershipKind, state: MembershipState, owner: boolean,
  foundingOwner: boolean, startsAt: Instant, endsAt: Instant | null, endedAt: Instant | null, endReason: EndReason | null,
  reasonCode: ReasonCode | null, createdAt: Instant, version: number }
type InvitationRecord = { invitationId: Id, groupId: Id, tenantId: Id, kind: MembershipKind, inviteeIdentityId: Id | null, tokenDigest: string,
  invitedBy: Id, createdAt: Instant, expiresAt: Instant, membershipStartsAt: Instant | null, membershipEndsAt: Instant | null,
  requiresConfirmation: boolean, state: 'open' | 'awaiting-confirmation' | 'accepted' | 'refused' | 'declined' | 'revoked' | 'expired',
  acceptedBy: Id | null, acceptedAt: Instant | null, confirmedBy: Id | null, decidedAt: Instant | null, version: number }
type JoinRequestRecord = { joinRequestId: Id, groupId: Id, tenantId: Id, identityId: Id, state: 'open' | 'approved' | 'refused' | 'withdrawn' | 'expired',
  createdAt: Instant, expiresAt: Instant, decidedBy: Id | null, decidedAt: Instant | null, version: number }
```

A guest has `endsAt` and is never an owner. A personal group has no parent, name or settings. `tokenDigest` is SHA-256; the raw token is never returned in a record.

### Provisioning (Authentication)

`getIdentityProvisioning()`:

| Method | Input | Output |
|---|---|---|
| `reserve` | `{ requestId: Id, kind: 'person', homeTenantId?: Id, invitationToken?: string, correlationId }` (not both) | `{ identityId, state: 'pending', expiresAt }` |
| `confirm` | `{ identityId, correlationId }` | `{ identityId, state: 'active', personalGroupId, homeTenantId }` |
| `signInStatus` | `identityId` | `{ identityId, kind, state, signIn, passkeyOnly } \| null` |

`reserve` is idempotent by `requestId`. `confirm` is called once the sign-in identifier is verified; it atomically creates the personal group and membership, and is idempotent. `signIn` is `allowed` (active), `resume-only` (paused), `cancel-closure-only` (closure-pending), `verification-only` (pending) or `refused`. Always a strong read. `passkeyOnly` is `true` for break-glass identities. Errors: `validation-failed`, `forbidden`, `conflict` (not pending, or window passed), `unavailable`.

**[v2]** `cancelReservation({ identityId, requestId, correlationId }) → Receipt` releases an unconfirmed reservation; a later `confirm` is refused.

### Directory and governance facts (Authorisation)

```ts
getIdentityDirectory(): {
  resolveActor(identityId: Id, options: Consistency): Promise<ActorContext | null>
  describeGroup(groupId: Id, options: Consistency): Promise<GroupDescription | null>
}
getIdentityAccessGovernance(): {
  describeGroup(input: { groupId, identityId, correlationId }): Promise<GovernedGroup | null>
  isOwner(input: { identityId, groupId }): Promise<boolean>
  countOwners(input: { groupId, excluding: Id[] }): Promise<number>
}
type GroupDescription = { groupId: Id, tenantId: Id, lineage: Id[] /* root first, ends with itself, 1–32 */, kind: GroupKind, state: GroupState }
type ActorContext = { identityId: Id, kind: IdentityKind, identityState: Exclude<IdentityState, 'pending'>, personalGroup: GroupDescription | null,
  memberships: { membershipId: Id, group: GroupDescription, kind: MembershipKind, state: Exclude<MembershipState, 'ended'>,
    effectiveStatus: 'active' | 'paused' | 'suspended', owner: boolean, startsAt: Instant, endsAt: Instant | null }[], readAt: Instant }
type GovernedGroup = { groupId: Id, tenantId: Id, kind: GroupKind, state: GroupState, parentGroupId: Id | null, rootGroupId: Id,
  personalOfIdentityId: Id | null, approvals: GroupSettings['approvals'],
  safetyPeriods: { publishedDelayHighHours: number, publishedDelayCriticalHours: number, approvalExpiryDays: number, recoveryHoldHours: number },
  requester: { recoveryHoldUntil: Instant | null, controls: Id[] } }
```

`null` means unknown or pending. A source failure **rejects**; it never answers `null`, partial or stale data. Governance reads are always strong and decide nothing. Personal groups are never listed as memberships. Server-only: never expose over HTTP.

**[v2]** adds revisioned reads for consumers that need commit guards, without changing the shapes above:

```ts
getIdentityStandingQuery(context).standing(principalId: Id, scope: Scope, options: Consistency): Promise<Result<{ principalId: Id, kind: IdentityKind,
  standing: 'reserved' | 'active' | 'paused' | 'suspended' | 'closure-pending' | 'closed' | 'retired', restrictions: ReasonCode[] } | null>>
getIdentityDirectoryQuery(context): {
  group(groupId: Id, options): Promise<Result<(GroupDescription & { personalOf: Id | null, ownerIds: Id[] }) | null>>
  tenant(tenantId: Id, options): Promise<Result<TenantDescription | null>>
  memberships(query: { principalId: Id } & PageQuery, options): Promise<Result<ActorContext['memberships']>>
}
getIdentityGovernanceFacts(context).appointment(input: { scope: Scope, principalId: Id }): Promise<Result<{ eligible: boolean, ownerCount: number }>>
getIdentityAdmission(context): {
  reserve(input: CommandIntent & { resource: Ref }): Promise<{ reservationId: Id, expiresAt: Instant }> // at most 5 s; no transfer or renewal
  consume(input: { reservationId: Id, requestDigest: string }): Promise<Receipt>
  release(input: { reservationId: Id }): Promise<Receipt>
}
type Result<T> = { value: T, sourceRevision: string, observedAt: Instant, consistency: 'strong' | 'bounded', coverage: 'complete' | 'partial', nextCursor?: string }
type PageQuery = { cursor?: string, limit?: number /* default 25, max 100 */ }
type TenantDescription = { tenantId: Id, parentTenantId: Id | null, name: SafeName | null,
  state: 'pending' | 'active' | 'restricted-recovery' | 'closing' | 'closed', jurisdiction: string, dataRegion: string }
```

`context` is passed to `workloads.verify`. A source revision is opaque: compare for equality only. A reservation that is stale, competing or expired refuses with `reservation-conflict`; admission order across the suite is Identity, Authentication, Authorisation, then the resource owner.

State names on version 1 reads: a `reserved` principal is `pending`; a `retired` one is `closed`; a `restricted-recovery` group is `orphaned`; a `restricted-recovery` tenant is `closing`; an unactivated tenant is not disclosed.

### Disclosure (Profile)

`getIdentityDisclosureContext().describe(request, options: Consistency)`:

```ts
type DisclosureRequest = { viewerId: Id, subjectIds: Id[] /* 1–200 */, groupId: Id | null }
type DisclosureContext = { viewerId: Id, groupId: Id | null, departurePolicy: DeparturePolicy | null, readAt: Instant,
  subjects: { subjectId: Id, relationship: 'self' | 'same-group' | 'former-member' | 'same-tenant' | 'none',
    standing: 'visible' | 'paused' | 'suspended' | 'closing' | 'gone',
    membershipInGroup: { kind: MembershipKind, state: MembershipState, endedAt: Instant | null } | null }[] }
```

A viewer with no membership in effect in `groupId` learns nothing about it. Personal groups never relate two people. A failure rejects, and the consumer shows no name. Not for direct client use.

### Group and membership management

`getIdentityGovernance()` (changes needing no approver; all take `subject` and `correlationId`):

| Method | Input | Output | Permission |
|---|---|---|---|
| `createGroup` | `{ parentGroupId, name }` | `{ groupId }`; the creator is founding owner | `identity.groups:create` |
| `renameGroup` | `{ groupId, name }` | `void` | `identity.groups:rename` |
| `pauseMembership`, `resumeMembership`, `leaveGroup` | `{ membershipId }` | `void` | own membership |
| `actOnMember` | `{ membershipId, action: 'remove' \| 'suspend', reasonCode }` (not an owner, not oneself) | `void` | `identity.memberships:remove` / `:suspend` |

`getIdentityLifecycle()` (the person's own):

| Method | Output |
|---|---|
| `lastOwnerOf({ subject })` | `Id[]` |
| `pauseIdentity({ subject, correlationId })` | `{ state: 'paused', orphanedGroupIds: Id[] }` |
| `resumeIdentity(…)` | `{ state: 'active' }` |
| `requestClosure({ subject, leaveGroupsOrphaned?, correlationId })` | `{ state: 'closure-pending', closesAt }`; `conflict` `last-owner` without the flag |
| `cancelClosure(…)` | `{ state }`, the previous state |

### Joining

`getIdentityJoining()` (all take `subject` and `correlationId`):

| Method | Input | Output |
|---|---|---|
| `invite` | `{ groupId, kind, inviteeIdentityId?, membershipStartsAt?, membershipEndsAt? }` | `{ invitationId, token, expiresAt, requiresConfirmation }`; the token is returned once |
| `accept`, `decline` | `{ token }` (43 base64url characters) | always `{ status: 'accepted' }` when well formed and within limits |
| `revoke` | `{ invitationId }` | `InvitationRecord` |
| `decideAcceptance` | `{ invitationId, decision: 'confirm' \| 'refuse' }` | `InvitationRecord` |
| `listInvitations` | `{ groupId, limit? /* ≤500 */ }` | `InvitationRecord[]` |
| `requestToJoin` | `{ groupId }` | `{ outcome: 'joined' \| 'requested', joinRequestId: Id \| null }` |
| `withdrawJoinRequest` | `{ joinRequestId }` | `JoinRequestRecord` |
| `decideJoinRequest` | `{ joinRequestId, decision: 'approve' \| 'refuse' }` | `JoinRequestRecord` |
| `listJoinRequests` | `{ groupId }` | `JoinRequestRecord[]` |

Invitations are single use. Nobody accepts their own unbound invitation, confirms their own acceptance or decides their own request. An unbound guest invitation waits for confirmation by default. Open joining and join requests are limited to people already in the group's tenant.

**The host delivers the token.** On version 1 the host calls `invite` server-side and sends the token in a link fragment (`…/invitations/accept#token=…`). Identity never receives the address.

**[v2]** `invite` may instead take `delivery: { audienceRef: Ref }`: the token is sealed, handed to `invitationDelivery` by `dispatchInvitation`, erased after handoff or revocation, and not returned. `invitationStatus({ invitationId | receiptRef })` returns `{ status: 'issued' | 'accepted-pending' | 'accepted' | 'declined' | 'revoked' | 'expired' }` to the verified recipient or an invitation manager.

### Governance and evidence

**Version 1, deprecated in version 2.** `getIdentityApprovals()`:

| Method | Input (plus `subject`) | Output |
|---|---|---|
| `request` | `{ request: GovernanceRequest, correlationId }` | `PendingChange` |
| `decide` | `{ changeId, changeDigest, decision: 'approve' \| 'reject', correlationId }` | `PendingChange` |
| `cancel`, `object` | `{ changeId, correlationId }` | `PendingChange` |
| `getPendingChange` | `{ changeId }` | `PendingChange` |

```ts
type GovernanceRequest = { type: RequestableChangeType, target: /* by type, below */, justification: { reasonCode: ReasonCode, reference: string | null } }
type PendingChange = { changeId: Id, type: string, tenantId: Id, groupId: Id | null, requesterId: Id, beneficiaryId: Id | null, risk: RiskLevel,
  justification: GovernanceRequest['justification'], target: object, createdId: Id | null, requiredApprovals: 0 | 1 | 2,
  route: 'approvers' | 'parent-owner' | 'tenant-owner' | 'published-delay' | 'platform-operator' | 'none',
  approvals: { approverId: Id, decision: 'approve' | 'reject' | 'object', decidedAt: Instant, changeDigest: string,
    assurance: IdentitySubject['assurance'] & { authenticatedAt: Instant } }[],
  changeDigest: string, delayEndsAt: Instant | null, expiresAt: Instant | null,
  state: 'awaiting-approval' | 'delayed' | 'applied' | 'rejected' | 'expired' | 'cancelled', correlationId: CorrelationId,
  createdAt: Instant, decidedAt: Instant | null, version: number }
```

| Change type | `target` |
|---|---|
| `group.create-root` | `{ tenantId, name, firstOwnerId }` |
| `group.reparent` | `{ groupId, parentGroupId }` |
| `group.archive`, `group.delete` | `{ groupId }` |
| `group.change-settings` | `{ groupId, settings }` (without `approvals`) |
| `group.change-approvals` | `{ groupId, approvals }` |
| `group.change-safety-periods` | `{ groupId, safetyPeriods }` |
| `group.add-owner`, `.remove-owner`, `.suspend-owner`, `.appoint-owner`, `membership.reinstate` | `{ membershipId }` |
| `membership.schedule` | `{ membershipId, startsAt, endsAt }` |
| `identity.suspend`, `.reinstate`, `service-identity.suspend`, `.reinstate`, `.close` | `{ identityId }` |
| `service-identity.create` | `{ groupId, name }` |
| `service-identity.join` | `{ identityId, groupId }` |
| `tenant.close`, `tenant.cancel-closing` | `{ tenantId }` |
| `legal-hold.place` | `{ subjectKind: 'group' \| 'tenant', subjectId, endsAt }` |
| `legal-hold.release` | `{ holdId }` |

Built-in approval rules: no self-grant outside one's own personal group; an approver is never the requester, beneficiary or a service identity the requester controls, approves the exact digest once, and needs the risk's step-up; `high` and `critical` need one approver (groups may raise, never lower); with no eligible approver a published delay applies; a change awaiting approval expires; `critical` changes wait out a recovery hold; every rule is checked again when the change applies.

Safety periods (`publishedDelayHighHours`, `publishedDelayCriticalHours`, `approvalExpiryDays`, `orphanRecoveryDelayDays`, `recoveryHoldHours`, `closureGraceDays`, `tenantClosingNoticeDays`) are set by the policy, then changed by `group.change-safety-periods`: the platform group within the hard bounds (less safe needs a reference); root groups and groups only safer; the last two by the platform only. A less safe value waits out the old one.

**[v2] evidence mode.** When `procedure` is supplied, the built-in approval routes, delays and safety periods do not apply. Every operation in the next section runs as a direct guarded command. `request` records intent only; `decide` and `object` refuse with `procedure-required` (HTTP `conflict`); `executeChange({ changeId, changeDigest })` applies an intent once its disposition permits. `cancel` still works. Changes pending at the switch are re-evaluated and none applies without evidence. Without `procedure`, version 1 behaviour is unchanged.

### **[v2]** commands and queries

Commands take `{ requestId: string, expected?: Revisions, correlationId }` plus the fields shown, and return a `Receipt`. Queries return `Result<T>`.

```ts
type Receipt = { requestId: string, status: 'applied' | 'accepted' | 'held' | 'rejected' | 'cancelled' | 'uncertain',
  resourceRef?: Ref, revision?: number, effectiveAt?: Instant, reason?: ReasonCode, operationStatusRef?: string }
```

`applied` means committed here only. `accepted` and `held` are stored intent, not effect. `uncertain` is resolved with `operationStatus(requestId)`, never by retrying under a new key. The same `requestId` with the same content returns the same receipt; different content is `idempotency-conflict`.

| Factory and methods | Fields | Permission |
|---|---|---|
| `getIdentityGroups()`: `list`, `get` | scope, state, kind, name prefix, `PageQuery` | `groups:view` |
| — `create`, `reparent`, `archive`, `restore`, `delete`, `setRules` | tenant, parent, name; `parentGroupId`; disposition receipts; `admissionMode: 'closed' \| 'invitation' \| 'request' \| 'open'`, pause, departure and guest rules | `groups:create` or `root-groups:create`; `groups:reparent`; `groups:archive`; `groups:archive`; `groups:delete`; `group-settings:manage` |
| `getIdentityOwners()`: `list`, `appoint`, `withdraw` | `groupId`, `principalId`, evidence reference | `groups:view`; `group-owners:manage` |
| `getIdentityMemberships()`: `get`, `restore`, `schedule` | `membershipId`; `startsAt`, `endsAt` | `memberships:view`; `memberships:suspend`; `memberships:schedule` |
| `getIdentityTenants()`: `list`, `get`, `listOwners` | filters; `tenantId` | `tenants:view` |
| — `request`, `reparent`, `restrict`, `restore` | name, `parentTenantId`, jurisdiction, region, owner reference, onboarding evidence; reason | `tenants:manage` |
| — `transferOwner` | owners added and removed, mandate evidence | `tenant-owners:manage` |
| — `requestClosure`, `cancelClosure` | reason, dependency receipts | `tenants:close` |
| `getIdentityPrincipals()`: `suspend`, `restore` | `principalId`, reason, evidence | `identities:suspend` |
| `getIdentityServiceAccounts()`: `create`, `restrict`, `retire`, `transferCustody`, `admit` | group, name, purpose; `identityId`; old and new group; target group and dates | `service-identities:create`, `:manage`, `:manage`, `:manage`, `:admit` |
| `getIdentityRecovery()`: `open`, `get`, `list`, `resolve` | scope, reason, claimant and evidence references; disposition | `recovery:request`; `recovery:view`; `recovery:view`; `orphaned-groups:recover` or `tenant-owners:manage` |
| `getIdentityAssociations()`: `request`, `get`, `resolve`, `revoke` | source, target, `kind: 'duplicate' \| 'retired-alias' \| 'guest-claim' \| 'external-link'`, evidence | own principal or `associations:manage` |
| `getIdentityHolds()`: `place`, `release`, `disposition` | target, constraint reference, review date | `legal-holds:manage`; `dispositions:view` |
| `getIdentityExports()`: `exportSelf`, `exportTenant`, `status`, `content`, `cancel` | scope, `format: 'json' \| 'csv'` | own principal with step-up; `tenants:export`; original authority |
| `getIdentityOperations()`: `status`, `summary`, `health`, `replay`, `retry` | `requestId`; scope, interval; retained event or request identifiers | original authority; `reports:view`; `operations:manage` |

`delete` needs an archived group with no undeleted child, no unresolved hold and required disposal receipts. Ordinary owner removal never removes the last owner (`owner-floor`); forced loss restricts the group or tenant and opens a recovery case, reviewed within 7 days. A tenant activates only with a verified human owner and its prerequisites. A retired principal is never reactivated and no identifier is reused. Matching names or addresses never establish that two principals are one.

Trusted server-only operations (workload-verified; never endpoints):

| Operation | Use |
|---|---|
| `activateTenant`, `finaliseTenantClosure` | Complete onboarding or closure from source receipts |
| `recordCredentialRecovery`, `provisionEmergencyIdentity` | Version 1 names remain below |
| `correctIdentityFact` | Approved correction; history is kept |
| `reconcileAssociation`, `finaliseClosure` | Record other owners' receipts |
| `dispatchInvitation` | Hand a sealed invitation secret to delivery |
| `exportIdentityPart`, `importIdentityPart` | Rights or migration. Import dry-runs by default, never overwrites a live conflict and grants nothing |
| `getIdentityReadiness`, `getIdentitySourceReport`, `getIdentitySourceEvents` | `ready \| restricted \| degraded \| unavailable \| unknown`; scoped counts (cohorts under 5 suppressed); retained events |

Exports are versioned UTF-8 JSON with manifest, scope, redactions, coverage and digest; CSV is for tabular reports and neutralises formula-leading cells. They are encrypted, expire, recheck authority at retrieval and contain no token or credential.

### Server functions available today

| Function | Purpose |
|---|---|
| `migrateIdentityDatabase({ pool, runtimeRole, schema? }) → string[]` | Operator: apply migrations (privileged pool) |
| `provisionIdentityTenant({ pool, schema?, jurisdiction, dataRegion, externalId?, correlationId }) → { tenantId }` | Operator: create a tenant |
| `bootstrapIdentityRootGroup({ pool, schema?, tenantId, name, firstOwnerId, correlationId }) → { groupId }` | Operator: the tenant's first root group only |
| `provisionIdentityBreakGlass({ pool, schema?, homeTenantId, correlationId }) → { identityId }` | Operator: emergency account |
| `getIdentityBreakGlass()`: `act({ subject, action, targetId, reasonCode, correlationId })`, `closeReview({ subject, reviewId, outcome, closerHeldPasskey, correlationId })` → `BreakGlassReview` | Emergency actions |
| `recordIdentityCredentialRecovery({ identityId, recoveredAt, correlationId }) → { recorded }` | Authentication recovered a credential |
| `getIdentityQueries()`: `self`, `group`, `members`, `changes` | Administration reads (*HTTP routes*) |
| `getIdentityServiceIdentities()`: `list`, `get`, `rename`, `leave`, `mayManageCredentials` (`→ boolean`), `describe` (`→ { identityId, owningGroupId, ownerIds } \| null`) | Service identities |
| `getIdentityScimStructure()`: `user({ identityId, tenantId })`, `group({ groupId })` | Structural SCIM 2.0 `id`, `externalId`, `active`, `displayName`, `members`, `meta`; `null` if none. No name or address |
| `identityLegalHoldCovers({ kind: 'group' \| 'tenant', id }) → boolean` | Other owners' retention |
| `recordIdentityDisposal({ subject, member, eventId, correlationId }) → { recorded }`, `getIdentityDisposal({ kind, id }) → Disposal \| null` | Disposal confirmations |
| `exportIdentityData({ identityId, correlationId }) → IdentityExport \| null` | Verified access request |
| `exportIdentityTenantData({ subject, tenantId, correlationId }) → TenantGovernanceExport` | A closing tenant's governance records, for a root-group owner |
| `runIdentityMaintenance()`, `relayIdentityOutbox({ limit? }) → { published, failed }`, `getIdentityTasks()` | Scheduled work |

```ts
type ServiceIdentity = { identityId: Id, owningGroupId: Id, tenantId: Id, name: SafeName | null, state: 'active' | 'suspended' | 'closed',
  groupIds: Id[], createdAt: Instant, stateChangedAt: Instant }
type BreakGlassReview = { reviewId: Id, breakGlassIdentityId: Id, action: 'suspend-identity' | 'suspend-membership' | 'appoint-owner', targetId: Id,
  tenantId: Id | null, reasonCode: ReasonCode, correlationId: CorrelationId, usedAt: Instant, state: 'open' | 'closed',
  closedBy: Id | null, closedAt: Instant | null, outcome: ReasonCode | null, version: number }
type IdentityExport = { identity: IdentityRecord, externalIds: { tenantId: Id, identityId: Id, externalId: string }[],
  memberships: MembershipRecord[], exportedAt: Instant, correlationId: CorrelationId }
type Disposal = { subjectKind: 'group' | 'tenant', subjectId: Id, tenantId: Id, state: 'deferred' | 'due', deletedAt: Instant,
  dueAt: Instant | null, confirmedBy: string[], escalatedAt: Instant | null }
```

`TenantGovernanceExport` is `tenantExportSchema` in `./contracts`: the tenant, its standard groups, memberships and decided changes, as identifiers, codes, dates and group names.

A break-glass account takes only its three actions, with phishing-resistant AAL2 within 5 minutes (15 on version 1), effective at once, each alerting and opening a review another person closes. **[v2]** an account is spent after one use until Authentication confirms passkey rotation.

### Scheduled work

`getIdentityTasks()` returns `{ name, every, run }[]`: `identity:maintenance` (`*/5 * * * *`; expiry, lapsed memberships, closure, disposal, retention) and `identity:outbox` (`* * * * *`). `every` is a five-field cron expression. The host's scheduler runs them; importing the layer schedules nothing. Both are safe to repeat. **[v2]** adds expiry and reconciliation every minute, batches of at most 100 with leases of at most 60 seconds, and retry from 5 seconds to 15 minutes with an alert after 10 failures; nothing pending is abandoned.

### Typed client

`useIdentity()` mirrors the HTTP routes. It decides nothing. Calls reject with the HTTP error body.

| Method | Returns |
|---|---|
| `me()` | `SelfView` |
| `pauseIdentity()`, `resumeIdentity()`, `requestClosure(leaveGroupsOrphaned = false)`, `cancelClosure()` | as `getIdentityLifecycle()` |
| `group(groupId)`, `createGroup(parentGroupId, name)`, `renameGroup(groupId, name)` | `GroupView`, `{ groupId }`, `{ groupId, status: 'renamed' }` |
| `members(groupId, after?)`, `changes(groupId)` | `GroupMembersPage`, `PendingChange[]` |
| `pauseMembership(id)`, `resumeMembership(id)`, `leaveGroup(id)`, `suspendMember(id, reasonCode)`, `removeMember(id, reasonCode)` | `{ membershipId, status }` |
| `invitations(groupId)`, `revokeInvitation(id)`, `decideAcceptance(id, decision)` | `InvitationRecord[]`, `InvitationRecord` |
| `acceptInvitation(token)`, `declineInvitation(token)` | `{ status: 'accepted' }` |
| `joinGroup(groupId)`, `joinRequests(groupId)`, `withdrawJoinRequest(id)`, `decideJoinRequest(id, decision)` | as `getIdentityJoining()` |
| `requestChange(change)`, `change(id)`, `decideChange(change, decision)`, `cancelChange(id)`, `objectToChange(id)` | `PendingChange` |
| `serviceIdentities(groupId)`, `serviceIdentity(id)`, `renameServiceIdentity(id, name)`, `serviceIdentityLeave(id, groupId)` | list, `ServiceIdentity` |
| `breakGlass(action, targetId, reasonCode)` | `BreakGlassReview` |

### HTTP routes

Rooted at `/api/identity` (`IDENTITY_API_PREFIX`). The subject comes only from the resolver. Bodies are strict JSON (**[v2]** at most 64 KiB). Mutations need the configured origin. `x-correlation-id` may carry a UUID. Path identifiers are UUIDv7. Success is 200, or 201 for creation.

| Method and path | Body |
|---|---|
| `GET /me` | |
| `POST /me/pause`, `POST /me/resume` | |
| `POST /me/closure`, `DELETE /me/closure` | `{ leaveGroupsOrphaned? }` |
| `POST /groups` (201) | `{ parentGroupId, name }` |
| `GET`, `PATCH /groups/:groupId` | `{ name }` |
| `GET /groups/:groupId/members?after=` | |
| `GET /groups/:groupId/changes`, `/invitations`, `/join-requests`, `/service-identities` | |
| `POST /groups/:groupId/join` | |
| `POST /memberships/:membershipId/pause`, `/resume`, `/leave` | |
| `POST /memberships/:membershipId/suspend`, `/remove` | `{ reasonCode }` |
| `POST /invitations/accept`, `/decline` | `{ token }` |
| `POST /invitations/:invitationId/revoke`, `/decision` | `{ decision: 'confirm' \| 'refuse' }` |
| `POST /join-requests/:joinRequestId/withdraw`, `/decision` | `{ decision: 'approve' \| 'refuse' }` |
| `POST /changes` (201), `GET /changes/:changeId` | `{ request }` |
| `POST /changes/:changeId/decision`, `/cancel`, `/objection` | `{ decision: 'approve' \| 'reject', changeDigest }` |
| `POST /break-glass/actions` (201) | `{ action, targetId, reasonCode }` |
| `GET`, `PATCH /service-identities/:identityId`; `POST …/leave` | `{ name }`; `{ groupId }` |

Creating an invitation is deliberately not a route on version 1: the address must never reach Identity.

```ts
type SelfView = { actor: ActorContext, groupNames: { groupId: Id, name: SafeName }[], formerGroupNames: { groupId: Id, name: SafeName }[], lastOwnerOf: Id[] }
type GroupView = { group: GroupRecord, lineage: Id[], safetyPeriods: { own: SafetyPeriods, effective: Required<SafetyPeriods>, isPlatformGroup: boolean } }
type SafetyPeriods = Partial<Record<'publishedDelayHighHours' | 'publishedDelayCriticalHours' | 'approvalExpiryDays' | 'orphanRecoveryDelayDays' | 'recoveryHoldHours' | 'closureGraceDays' | 'tenantClosingNoticeDays', number>>
type GroupMembersPage = { groupId: Id, members: { membership: MembershipRecord, effectiveStatus: EffectiveStatus }[], nextCursor: Id | null, readAt: Instant }
```

**[v2]** routes. Each takes the fields of its command; `202` for `accepted` or `held`, `503` with a status reference when the outcome is uncertain; responses are `no-store`.

| Area | Routes |
|---|---|
| Self | `POST /me/export` |
| Groups | `GET /groups`; `POST /groups/:groupId/reparent`, `/archive`, `/restore`; `DELETE /groups/:groupId`; `PUT /groups/:groupId/settings` |
| Owners, memberships | `GET`, `POST /groups/:groupId/owners`; `DELETE /groups/:groupId/owners/:ownerId`; `GET /memberships/:membershipId`; `POST /memberships/:membershipId/restore`; `PUT /memberships/:membershipId/dates`; `POST /groups/:groupId/invitations`; `GET /invitations/:invitationId/status` |
| Tenants | `GET /tenants`, `/tenants/:tenantId`, `/tenants/:tenantId/owners`; `POST /tenants/requests`; `POST /tenants/:tenantId/reparent`, `/owners/transfer`, `/restrict`, `/restore`, `/closure`, `/export` (each suffix under `/tenants/:tenantId`); `DELETE /tenants/:tenantId/closure` |
| Principals, services | `POST /principals/:principalId/suspend`, `/restore`; `POST /groups/:groupId/service-identities`; `POST /service-identities/:identityId/restrict`, `/retire`, `/custody`, `/memberships`; `DELETE /service-identities/:identityId/memberships/:groupId` |
| Changes, recovery | `POST /changes/:changeId/execute`; `POST`, `GET /recovery`; `GET /recovery/:caseId`; `POST /recovery/:caseId/resolve`; `POST /associations`; `GET /associations/:id`; `POST /associations/:id/resolve`, `/revoke` |
| Emergency, rights | `POST /emergency/actions`, `/emergency/reviews/:reviewId/close`; `POST /holds`, `/holds/:id/release`; `GET /dispositions/:id` |
| Operations | `GET /operations/:requestId`, `/exports/:requestId`, `/exports/:requestId/content`; `POST /exports/:requestId/cancel`; `GET /reports`, `/health/detail`; `POST /operations/replay`, `/retry` |

`POST /emergency/actions` is an alias of `/break-glass/actions`, which remains. `POST /groups/:groupId/invitations` needs `invitationDelivery`.

### Events

Written to Identity's outbox with the change and delivered at least once. Deduplicate by `eventId`, discard an older `aggregate.version`, and on a gap reread the source. **Ignore types you do not know.** An event is never permission, and access never depends on one arriving.

```ts
type IdentityEvent = { eventId: Id, type: string, occurredAt: Instant, correlationId: CorrelationId, actorId: Id | null,
  aggregate: { type: 'identity' | 'membership' | 'group' | 'invitation' | 'join-request' | 'tenant' | 'approval' | 'break-glass-review' | 'legal-hold' | 'retention', id: Id, version: number },
  tenantId: Id | null, data: object }
```

`m` = `{ membershipId, identityId, groupId }`; `?` = may be `null`.

| Type | `data` |
|---|---|
| `identity.provisioned` | `identityId, kind, homeTenantId, personalGroupId?` |
| `identity.provisioning-expired`, `.paused`, `.resumed`, `.renamed`, `.closure-cancelled` | `identityId` |
| `identity.suspended` | `identityId, reasonCode, changeId?, breakGlassReviewId?` |
| `identity.reinstated` | `identityId, changeId` |
| `identity.closure-requested` | `identityId, closesAt` |
| `identity.closed` | `identityId, personalGroupId?` |
| `identity.rehoming-scheduled` | `identityId, tenantId, at` |
| `identity.rehoming-cancelled` | `identityId, tenantId` |
| `identity.rehomed` | `identityId, fromTenantId, toTenantId, previousPersonalGroupId?, personalGroupId?` |
| `identity.retention-applied` | `counts` (by retention kind) |
| `membership.added` | `m, kind, owner, startsAt, endsAt?` |
| `membership.paused`, `.resumed` | `m` |
| `membership.suspended` | `m, reasonCode, changeId?, breakGlassReviewId?` |
| `membership.reinstated` | `m, changeId?` |
| `membership.dates-changed` | `m, startsAt, endsAt?` |
| `membership.ended` | `m, endReason, reasonCode?` |
| `group.created` | `groupId, lineage, foundingOwnerId` |
| `group.renamed`, `.orphaned` | `groupId` |
| `group.reparented` | `groupId, previousLineage, lineage, changeId` |
| `group.owners-changed` | `groupId, added[], removed[], changeId?, breakGlassReviewId?` |
| `group.settings-changed` | `groupId, changed[]` of `joining, pausing, guests, approvals, onArchive, departure, safetyPeriods` |
| `group.recovered` | `groupId, changeId?, breakGlassReviewId?` |
| `group.archived` | `groupId, changeId` |
| `group.deleted` | `groupId, tenantId, kind, disposal ('due' \| 'deferred'), changeId?` |
| `group.disposal-due` / `.disposal-overdue` | `groupId, tenantId` / `groupId, members[]` |
| `invitation.accepted` / `.refused` | `invitationId, groupId, invitedBy, acceptedBy, awaitingConfirmation` / `invitationId, groupId, refusedBy` |
| `join-request.created` / `.decided` | `joinRequestId, groupId, identityId` (`, outcome`) |
| `tenant.created` / `.closing` / `.closed` | `tenantId, jurisdiction, dataRegion` / `tenantId, closesAt` / `tenantId, disposal` |
| `tenant.closing-cancelled`, `.disposal-due` / `.disposal-overdue` / `.exported` | `tenantId` / `tenantId, members[]` / `tenantId, requesterId` |
| `approval.requested` / `.decided` / `.held` | `changeId, changeType, groupId?, risk, route, requiredApprovals, delayEndsAt?` / `changeId, outcome` / `changeId, groupId, heldUntil` |
| `legal-hold.placed` / `.ended` | `holdId, subjectKind, subjectId, reasonCode, endsAt, changeId` / `holdId, subjectKind, subjectId, endedHow, changeId?` |
| `break-glass.used` / `.review-closed` | `reviewId, breakGlassIdentityId, action, targetId, reasonCode` / `reviewId, closedBy, outcome` |

In evidence mode `changeId` fields carry the command's change or intent identifier. `PROFILE_CONSUMED_EVENT_TYPES` and `AUTHENTICATION_CONSUMED_EVENT_TYPES` list those consumers' events.

**[v2]** new types, same envelope (`data` carries the aggregate's identifier and new state only): `identity.reserved`, `.reservation-cancelled`, `.retired`, `.recovery-restricted`; `tenant.activated`, `.reparented`, `.restricted`, `.restored`, `.owners-changed`; `group.restored`, `.restricted`; `recovery.opened`, `.restricted`, `.disputed`, `.resolved`, `.refused`, `.closed`; `association.requested`, `.linked`, `.revoked`, `.consolidated`; `change.requested`, `.held`, `.applied`, `.rejected`, `.cancelled`, `.expired`; `disposition.export-ready`, `.disposed`, `.retained`, `.corrected`. New aggregate types `recovery`, `association`, `change` and `disposition` go with them. These are the published names for the design's `identity.<family>.<transition>` vocabulary: `principal.activated` is `identity.provisioned`, `principal.restored` is `identity.reinstated`, `membership.admitted`/`.scheduled`/`.restored`/`.expired` are `membership.added`/`.dates-changed`/`.reinstated`/`.ended`, `group.rules-changed` is `group.settings-changed`, and `owner.*` is `group.owners-changed` or `tenant.owners-changed`.

### **[v2]** audit and diagnostics

Every command writes audit source evidence `identity.<operation>.<applied|accepted|held|rejected|cancelled|uncertain>`; further codes are `identity.access.denied`, `identity.directory.disclosed`, `identity.export.disclosed`, `identity.emergency.review-overdue` and `identity.reconciliation.failed`. It names the actor or workload, action, scope, revision, assurance, correlation, outcome and reason. Where independent custody is mandatory and cannot be established, the change is refused or held; an outbox or delivery receipt is not custody.

Diagnostic codes: `identity.operation.failed`, `.validation.rejected`, `.authority.refused`, `.dependency.unavailable`, `.clock.unavailable`, `.invariant.violation`, `.reservation.conflict`, `.outbox.delayed`, `.outbox.failed`, `.reconciliation.failed`, `.recovery.overdue`, `.capacity.throttled`, `.lifecycle.ready`, `.lifecycle.restricted` and `.restore.fenced` (each prefixed `identity`). Neither carries names, secrets, tokens, raw requests or error text. A logging or audit transport failure never rolls back a committed change.

### Errors

`IdentityError(code)` on the server; over HTTP `{ code, messageKey: 'identity.error.<code>', reason? }`.

| `code` | HTTP | Meaning | Retry |
|---|---|---|---|
| `unauthenticated` | 401 | No verified caller | After sign-in |
| `forbidden` | 403 | Refused **or does not exist**; never says which | No |
| `insufficient-assurance` | 403 | Permitted after step-up | After step-up |
| `validation-failed` | 400 | Malformed input, including unsafe names | Correct input |
| `conflict` | 409 | A rule or state refused it; `reason` names it (`last-owner`, `self-grant`, `not-pending`, …) | Reread |
| `rate-limited` | 429 | Invitation or acceptance limit | Later |
| `unavailable` | 503 | A port, database or clock failed; nothing was allowed | Later |

`reason` appears only for `validation-failed` and `conflict`, to callers already entitled to see the resource. `IdentityCompositionError` means a port is missing.

**[v2]** adds `detail: 'identity.<suffix>'` to the body, and `detail` to `IdentityError`. Keep branching on `code` unless you need it.

| `detail` suffix | `code` | Note |
|---|---|---|
| `unauthenticated`, `forbidden`, `insufficient-assurance`, `rate-limited` | same | |
| `invalid-input`, `invitation-invalid` | `validation-failed` | `invitation-invalid` never on the uniform accept path |
| `invalid-evidence`, `procedure-required`, `stale-revision`, `idempotency-conflict`, `reservation-conflict`, `invalid-transition`, `membership-conflict`, `owner-floor`, `hierarchy-conflict`, `restricted` | `conflict` | |
| `clock-unavailable`, `dependency-unavailable`, `internal` | `unavailable` | |
| `outcome-uncertain` | `unavailable` | Query `operationStatus`; do not resend under a new key |
| `not-found` | `forbidden` | HTTP 404 only on **[v2]** routes to callers authorised to know |

### Contract helpers and constants

`./contracts` also exports a schema for every record above (`identitySchema`, `groupSchema`, …), the constants (`IDENTITY_KINDS`, `IDENTITY_STATES`, `GROUP_STATES`, `MEMBERSHIP_END_REASONS`, `IDENTITY_PERMISSIONS`, `IDENTITY_POLICY_BOUNDS`, `STEP_UP_REQUIREMENTS`, `GOVERNANCE_CHANGES`, `IDENTITY_EVENT_TYPES`, `INVITATION_ACKNOWLEDGEMENT`, `IDENTITY_MAX_STALENESS_SECONDS`, `DISCLOSURE_MAX_SUBJECTS`, `IDENTITY_DATA_SCHEMAS`) and pure rules a substitute should reuse: `identityTransition`, `effectiveStatus`, `signInOutcome`, `standingOf`, `checkSafeName`, `confusableSkeleton`, `wouldCreateCycle`, `lowersBelowFloor`, `refusedByGovernance`, `refuseRequest`, `refuseApproval`, `chooseRoute`, `approvalRequirement`, `meetsStepUp`, `refuseConfirmation`, `refuseJoinDecision`, `refuseBreakGlass`, `mayCloseReview`, `invitationRequiresConfirmation`, `resolveIdentityPolicy`, `effectiveSafetyPeriods`, `refuseSafetyPeriods`, `waitOutHours`, `scimActive`, `scimVersion`.

## Permissions

The host adds `IDENTITY_PERMISSIONS` to its authorisation catalogue. Risk and effect are part of the contract. Each name is prefixed `identity.`.

| Risk | view | change |
|---|---|---|
| low | `groups:view`, `memberships:view`, `tenants:view` | |
| medium | | `groups:create`, `groups:rename`, `invitations:manage`, `join-requests:decide`, `memberships:remove`, `memberships:suspend`, `memberships:schedule` |
| high | | `root-groups:create`, `groups:archive`, `group-settings:manage`, `service-identities:create`, `service-identities:manage`, `service-identities:admit`, `identities:suspend`, `tenants:export`, `break-glass-reviews:close` |
| critical | | `groups:reparent`, `groups:delete`, `group-approvals:manage` (deprecated), `group-owners:manage`, `orphaned-groups:recover`, `tenants:manage`, `tenants:close`, `legal-holds:manage` |

**[v2]** adds: low view `service-identities:view`, `changes:view`, `recovery:view`, `dispositions:view`, `reports:view`; medium change `recovery:request`, `changes:review`; high change `operations:manage`; critical change `tenant-owners:manage`, `associations:manage`. On version 1, `service-identities:manage` covers viewing; grant `service-identities:view` before upgrading.

A person's own actions (pause, resume, leave, accept, closure) need no permission and cannot be delegated. Removing or suspending an owner needs `group-owners:manage`. Membership alone grants nothing, and hierarchy grants nothing.

| Assurance | Version 1 | **[v2]** |
|---|---|---|
| low, medium | verified session | verified session |
| high | AAL2 | AAL2 (phishing resistant for privileged administration), at most 5 minutes old |
| critical | phishing-resistant AAL2 within 15 minutes | phishing-resistant AAL2 within 5 minutes |
| pausing, closure, export, recovery, association | authentication within 15 minutes | authentication within 5 minutes; pause never needs administrative assurance |

Unknown assurance, time or standing denies.

## Screens

| Screen | Default path | Shows and does |
|---|---|---|
| Account | `/account/groups` | Own standing and groups; pause, resume, leave, closure |
| Group | `/groups/:groupId` | Members, invitations, join requests, changes, safety periods, service identities; rename, create child, join |
| Invitation | `/invitations/accept` | Accept or decline; the token stays in the URL fragment |
| Change | `/changes/:changeId` | A governance change and the actions open to the viewer |

Pages send `X-Frame-Options: DENY`, `Content-Security-Policy: frame-ancestors 'none'`, `Referrer-Policy: no-referrer` and `Cache-Control: no-store` unless the host sets them. They show only server answers; a refused section shows nothing.

Components (props → events): `IdentityAccount`, `IdentityGroup` (`groupId`), `IdentityMembers` (`groupId`), `IdentityInvitations` (`groupId`), `IdentityInvitationResponse`, `IdentityJoinRequests` (`groupId`), `IdentityChanges` (`groupId`), `IdentityChange` (`changeId`), `IdentityServiceIdentities` (`groupId`), `IdentitySafetyPeriods` (`groupId`, `periods`, `active`; emits `requested`), `IdentityPersonName` (`identityId`), `IdentityAlert` (`tone: 'error' | 'success' | 'info' | 'warning'`, `title`, `focusOnMount`; default slot), `IdentitySignedOut`, `IdentityUnavailable` (`code`).

Override `IdentityPersonName` to show names under Profile's disclosure rules; the default shows a short opaque label. Composables: `useIdentityText()` (`locale`, `t(key, params)`), `useIdentityRoutes()` (`account`, `group(id)`, `change(id)`, `invitation`, `signIn`), `useIdentityAction()` (`pending`, `disabled`, `error`, `code`, `run`, `messageFor`, `t`). Change wording or add locales with `app.config` `identity.messages`; `./presentation` exports the `en-GB` catalogue and keys.

Import `@nuxt-layers/identity/tailwind.css` after Theme Manager's stylesheet. Screens use only semantic theme tokens (Semantic Presentation Theme contract 1) and are functional unstyled. WCAG 2.2 AA.

**[v2]** screens: `/admin/identity`, `/admin/identity/groups`, `/admin/identity/tenants[/:tenantId]`, `/admin/identity/service-identities`, `/admin/identity/recovery`, `/account/identity/recovery`, `/admin/identity/operations`. Contextual help identifiers `identity.self`, `.groups`, `.memberships`, `.admission`, `.invitations`, `.tenants`, `.service-identities`, `.changes`, `.recovery`, `.operations`, `.integration`, `.errors`, `.privacy`, `.emergency`, `.status`. Message families `identity.screen.*`, `identity.state.*`, `identity.permission.*`, `identity.<error-suffix>`, `identity.validation.*`, `identity.feedback.*`; existing keys remain. Screens show pending, held, uncertain, partial and unavailable states distinctly and clear one context's data on switching.

## Headless surface

With `identity.presentation: false`, every server function, route and event remains. A custom screen uses only those, keeps server-side checks, never reveals existence behind `forbidden`, keeps invitation tokens out of server URLs, logs and referrers, and serves administration non-cacheable, non-frameable and `no-referrer`.

## You will hit this

- **`forbidden` for something that does not exist** is deliberate. So is `accepted` for an invitation that could not be used.
- **A name is refused:** `checkSafeName` rejects controls, invisible characters, mixed scripts and over 100 code points; a sibling confusable is `conflict`.
- **Every mutation returns 403:** `NUXT_IDENTITY_BASE_URL` is unset or differs from the browser's origin.
- **Nothing is relayed or expires:** run `getIdentityTasks()` from a scheduler and supply `eventPublisher`.
- **Governance does nothing:** set `policy.platformGroupId`; root groups, identity suspension, shutdown and holds are decided there.
- **Pause is not leaving.** A paused person or membership confers no access and is hidden from ordinary members.
- **Never store profile data, addresses, tokens or credentials** alongside Identity identifiers in Identity; group names must not be personal data.

## Ownership and relationships

| Counterpart | It provides to Identity | Identity provides to it | Owner of the fact |
|---|---|---|---|
| Authentication | Verified subject; credential recovery; passkey rotation; guest and activation proof | Provisioning, sign-in status, service custody, break-glass identity, events | Credentials and sessions: Authentication. Principals: Identity |
| Authorisation | Access decisions; approver qualification (version 1) | Directory, governance facts, admission, events | Roles and decisions: Authorisation. Membership: Identity |
| Profile | Display names, through the host's component | Disclosure context, lifecycle events | Personal attributes: Profile |
| Composition (Policy, Workflow) | **[v2]** dispositions and completion evidence | Command intent and receipts | Rules and procedures: theirs |
| Domain capabilities, Audit, Notifications, Reporting, Search | Disposal receipts | Group and tenant references, events, export and report sources | Domain records and custody: theirs |

No Identity package imports another capability, and no source read calls back into its caller. Where a counterpart's published contract names fewer facts than listed here (Authorisation's revision, appointment and commit-guard needs; Profile's and Authentication's **[v2]** uses), version 1 behaviour applies until both contracts and the binding are accepted; a missing fact makes the affected mode unavailable, never assumed.

Identity stores only identifiers, states, codes, instants, digests and group, tenant and service names. It isolates tenants in the database as well as in code. Personal data, including these identifiers and relationships, is retained and disposed of as set out under *Policy*; legal holds defer disposal and never restore access. **[v2]** closed records are reviewed at 90 days and removed or pseudonymised within 365 unless a lawful reason applies, and a restored backup stays restricted until revocations, holds and retired identifiers are reconciled.

## Guarantees and limits

- Each change commits with its events and receipt in one transaction, or not at all. Conflicting concurrent changes: one succeeds, the other gets `conflict`.
- Restrictions take effect on commit; strong reads see them immediately. **[v2]** consumers confirm revocation within 60 seconds in healthy operation and refuse protected work when they cannot.
- **[v2]** deadlines: source reads 2 seconds, commands 5 seconds; larger work returns `accepted`. Reference workload: 100 strong reads and 20 mixed writes per second, p95 at most 150 ms and 500 ms. Recovery objectives: 15 minutes of data loss, 4 hours to restore. These are acceptance targets, not measurements.

## Test substitutes

Consumers develop against this contract without Identity's implementation:

1. Implement the functions used, returning the shapes above, validated with the `./contracts` schemas and using its pure rules.
2. Run `identityDirectoryConformance({ directory, fixture, boundedStalenessSeconds: 30 })` against a directory substitute; `fixture` provides `seed`, `endMembership`, `breakSource`, `restore` and `advanceSeconds`, and each returned `{ name, run }` is a test.
3. Reproduce: unknown as `null`; failure as rejection; `forbidden` for hidden resources; insufficient assurance; last-owner and self-grant refusals; tenant isolation; pause, suspension, closure and expiry taking effect on the next strong read; duplicate and late events; **[v2]** the same receipt for a repeated `requestId` and `uncertain` outcomes.
4. Keep substitutes in test configuration only. A substitute is never an operational provider and never proves integration.

## Acceptance

Version 1 is verified by its unit, database, browser and composition checks. Version 2 is accepted when every **[v2]** item works as described against real PostgreSQL 18; concurrent confirmation creates one personal group; isolation, owner floor, admission, revocation and evidence refusals are proven negatively; a consumer composes from this file alone within 50 lines; the reference workload and recovery are measured; and screens pass WCAG 2.2 AA. Integrated acceptance additionally needs real Authentication, Authorisation and Profile bindings.

## Versioning

Additions (a new function, route, permission, event type or optional field in new shapes) keep the contract version's major number. Removing or narrowing anything, adding a field to an existing strict record, or requiring the host to act beyond the changes in the status table needs a new major version. Deprecated items keep working for the whole of version 2.


### Message Queue standing-query binding (target v2)

The existing `getIdentityStandingQuery(context).standing(principalId, scope, {consistency:'strong'})` is the sufficient target read; no new export. For MQ tenant group ownership select `{kind:'group',tenantId,groupId:owningGroupId}`; for truly installation-owned transport select `{kind:'installation'}` on the verified installation service only. Workloads.verify binds the actual workload ID, permitted operation, exact scope and validity; match it to the authenticated service principal (kind service); person standing is queried for the actual authenticated person. Only complete strong, active result with no applicable restriction, matching principal/kind, current workload validity and source revision qualifies standing. An inactive/unknown identity or group/tenant cannot permit; for tenant context also query the relevant directory/tenant and group state when applicable. Independent authorisation checks current resource ownership and access; standing grants no role, inherited group rights, transfer of ownership or approval. Before each consequential admission re-read strong facts, compare the observed revision and reject change/uncertainty. No conversion of workload into a person or cross-installation identity. Server-only; v1 reads unchanged. This clarifies the owner-side standing facet without an MQ dependency.
