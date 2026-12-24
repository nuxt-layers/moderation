# Moderation — UUID Generator dependency facet

**Status:** Target dependency facet only; not a complete artefact public contract, implementation or release. The respective approved conceptual design remains authoritative (architecture repository, `docs/capabilities/moderation/capability-record.md`). Other public interfaces are outside this scoped reconciliation.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for native mode. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

## Comments Engine case, decision and appeal binding (target version 1)

Compatibility 1, target server-only projection for Comments Engine. This is additive to existing public interfaces and is not implementation or acceptance evidence. It is a reusable owner-supplied binding of the named conceptual operations, not a new browser endpoint, host business adapter or reverse dependency. No private imports.
 
```ts
type Id = string
type Token = string
type Instant = string
type Scope = { installationId: Id; ownership: 'installation' } |
  { installationId: Id; ownership: 'group'; tenantId: Id; groupId: Id }
type Resolution<T> = {status:'qualified';value:T;validUntil:Instant} |
  {status:'absent'|'denied'|'unknown'}
```

UUIDs canonical RFC 9562; tokens non-empty and at most 256 UTF-8 bytes; times UTC ISO 8601. Closed version-1 objects; reject malformed, unknown fields and mismatched scope. Caller/workload, permissions, current standing and assurance come from verified server context bound at composition, never a supplied ID or token. A qualified response expires at the earliest source, policy, evidence or authority expiry. Absent/denied/unknown never grants permission; conceal inaccessible existence. Bounded requests and deadlines; unknown commitment requires lookup/reconciliation of the original operation, never new-key retry. Independent test doubles reproduce permission, scope, expiry, invalidation, failure and uncertain outcomes; no production substitute.

Derived from approved Moderation record §3 and source cooperation (§5). Case intake, determination and appeals belong to Moderation; actual restriction/release and author notices belong to Comments Engine. Use the registered source `case-intake`, `moderation-decision`, `appeal` and enforcement-reconciliation surfaces; the server-side projection of submitReferral is:

```ts
type ReportReason = 'spam'|'abuse'|'safety'|'privacy'|'other'
type Referral = {reportId:Id;revisionId:Id;scope:Scope;reason:ReportReason;operationId:Id}
type CaseReference = {caseRef:Token;appealRef?:Token}
type Restriction = {kind:'hold'|'hide'|'remove'|'release'|'preserve';reason:Token;
 reviewDue?:Instant;expiry?:Instant;authorityRef?:Token;restrictionId?:Id}
type CaseInstruction = {caseRef:Token;actionId:Token;commentId:Id;revisionId:Id;
 expectedVersion:number;authorityRef:Token;restriction:Restriction}
type ResourceRef = { scope: Scope; kind: 'discussion'|'comment'|'revision'|'report'|
  'operation'|'disposition'|'export'|'work'|'target'; id: Id; revision?: Token }
type State = 'pending'|'visible'|'rejected'|'held'|'hidden'|'removed'|'withdrawn'|'erased'
type Outcome = 'committed'|'pending'|'rejected'|'conflict'|'cancelled'|'unavailable'|'uncertain'
type WorkState = 'queued'|'running'|'retry'|'completed'|'failed'|'cancelled'|'unknown'
type DispositionState = 'pending'|'completed'|'exception'|'unknown'|'not-applicable'
type CommandReceipt = { operationId: Id; outcome: Outcome; resourceRef?: ResourceRef;
  version?: number; state?: State|WorkState; downstreamStatus?: DispositionState;
  revisionId?: Id; dispositionId?: Id }
type CodeSuffix = 'invalid-input'|'invalid-content'|'invalid-parent'|'limit-exceeded'|
  'unsupported'|'unauthenticated'|'forbidden'|'assurance-required'|'procedure-required'|
  'not-found'|'locked'|'stale-version'|'idempotency-conflict'|'invalid-transition'|
  'preservation-required'|'cursor-expired'|'throttled'|'capacity'|'dependency-unavailable'|
  'time-untrusted'|'policy-unavailable'|'assessment-unavailable'|'evidence-unavailable'|
  'storage-unavailable'|'outcome-unknown'|'internal'
type Failure = { code: `comments-engine.${CodeSuffix}`;
  messageKey: `comments-engine.error.${CodeSuffix}`; outcome: 'rejected'|'conflict'|
  'unavailable'|'uncertain'; operationId?: Id; retryAfterSeconds?: number;
  parameters?: { field?: Token; limit?: number } }
type Result<T> = { ok: true; value: T } | { ok: false; error: Failure }
interface CommentModerationBinding {
 refer(input:Referral):Promise<Resolution<CaseReference>>
}
interface RegisteredCommentEnforcement {
 applyCaseInstruction(input:CaseInstruction & {idempotencyKey:Token}):Promise<Result<CommandReceipt>>
}
```

Register exact source identity and scoped evidence/request resolver before use; referral references source report and revision, not raw report narrative or protected reporter identity. Moderate only authorised source references. Resolve report/revision to case within the qualified scope; durable accepted referral may return qualified caseRef when the record exists; pending uncertain returns unknown and requery same operationId before retry. Deduplicate same scoped operation and intent; changed intent denied. CaseRef is not a finding or decision. Moderation issues authenticated exact revision/version instruction with immutable action ID and qualified authority. Comments Engine binds service.enforce, verifies authority and applies or refuses based on current revision, preservation, visibility and procedure. Consume its Result wrapper; on failure map conflict/rejected/unavailable/uncertain, not success. A local protective hold can persist during outage; report closure, decision or appeal never implicitly changes source state. Use independent receipt custody in Moderation's recordEnforcementReceipt; pending/unknown remains open for reconciliation by action ID. No private source query or reverse package import.

AppealRef is an opaque current authority-bound link or reference from Moderation's appeal surface, supplied only when the particular affected caller is entitled; a referral never discloses another person's identity or unrestricted case. Appeal is submitted/read/decided in Moderation using its approved appeal operations; Comments Engine offers a qualified referral, not a competing appeal workflow. Any enforcement change from the appeal is a fresh versioned instruction and separate receipt. In native mode without a case provider, local report review remains available only where qualified policy permits it. Case outage does not establish permission to skip required review.

## Content Security qualified evidence binding (compatibility 1)

Target optional evidence/reassessment cooperation (not implementation): consume Content Security's getAssessment and getTechnicalEvidence under the registered source scope and exact case/resource/revision/purpose, evidence.read and the required stronger of both authorities' assurance, including the applicable Audit prerequisite. Only minimised qualified named check outcomes, validity, coverage, provenance and independently authorised restricted pointer are received. A stale, unknown or unqualified assessment is inconclusive; no technical pass or source disposition inferred. Moderation requests fresh reassessment through authenticated source notice moderation-reassessment-requested (source provides current material/grant); no rewrite of findings, raw preview, public disclosure or cyclic call. This preserves native case handling and owner enforcement.
