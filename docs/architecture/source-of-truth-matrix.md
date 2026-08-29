Artifact class: Architecture specification
Status: Proposed
Owner acceptance: Pending AIP-2C
Delivery horizon: MVP architecture
Assurance: Prototype only; security unreviewed; legally unreviewed; production blocked
Implementation authority: None
Last updated: 2026-08-28

# BumpBox Source-of-Truth and Responsibility Matrix

Uppercase normative terms describe the proposed AIP-2 architecture.
They become accepted architecture only after explicit owner review in
AIP-2C.

## 1. Purpose and status

This specification proposes how BumpBox names material facts, assigns
lifecycle-specific authority, separates responsibilities, and reconciles
derived observations. When accepted, it will be authoritative for:

- material-fact definitions;
- lifecycle-specific authoritative sources;
- responsibility ownership;
- derived-system rules;
- architecture-level finality and status vocabulary;
- conflict ownership and context-level reconciliation principles; and
- failure independence.

Context-level role and action authority is owned by the proposed
[authority matrix](authority-matrix.md). Protected assets, trust zones,
boundaries, privileged actors, and abuse cases are owned by the proposed
[trust model](trust-model.md). The rationale for role separation and minimum
address guards is owned by proposed
[ADR-0007](../decisions/ADR-0007-role-separation.md). These links do not change
any material-fact authority assignment or stable ID in this specification.

It is not authoritative for exact states or transitions, instruction
authorization, account layouts, PDA seeds, token-transfer mechanics,
accounting equations, exact commitment encoding, retry algorithms, database
schemas, or vendor selections. The records below are proposed matrix rows;
`accepted` identifies an already accepted input, not acceptance of this new
document.

## 2. Authoritative-source definition

> An authoritative source is the system or artifact whose accepted rules
> determine the current truth of a specifically named fact at a specifically
> named lifecycle point. Derived systems may observe, cache, display, index,
> summarize, or reconcile that fact, but may not redefine it.

The following qualifications are normative if this proposal is accepted:

1. Authority is fact-specific, not system-wide, and may differ by domain.
2. Authority does not imply immutability, universal trustworthiness, or
   authority over unrelated facts.
3. Every material fact MUST have exactly one authority at a given lifecycle
   point.
4. A lifecycle transfer of authority MUST identify the transfer event, prior
   authority, new authority, and evidence.
5. An observation source is not automatically an authority source.
6. A signer proves key authorization for signed bytes, not comprehension,
   beneficial ownership, private service truth, resolver neutrality, or
   absence of collusion.
7. Derived data MUST carry provenance, freshness, commitment or finality
   context, and reconciliation state.
8. Absence of an observation MUST NOT be treated as proof that the fact is
   absent from its authoritative system.
9. A system may be authoritative for its own emitted or computed result while
   remaining non-authoritative for the underlying service or settlement fact.
10. A fact that cannot be assigned without a later decision MUST be marked
    `unresolved` and name its later owning phase.

An authority can legitimately move only when the fact itself changes domain
or lifecycle meaning. Sanitizing a service event, signing transaction bytes,
submitting those bytes, or indexing chain state creates a new fact; none of
those acts transfers authority over the underlying private service fact or
finalized settlement fact.

## 3. Source hierarchy and evidence classifications

Authority claims use this hierarchy:

1. accepted owner decisions and product specifications;
2. accepted ADRs and realized legal artifacts;
3. repository and architecture governance;
4. proposed AIP-2B.1 specifications;
5. informative product and research evidence;
6. official primary external sources;
7. explicit architectural inference;
8. recommendation; and
9. unknown.

Only these evidence labels are used:

- `ACCEPTED_REQUIREMENT`
- `ACCEPTED_DECISION`
- `PROPOSED_ARCHITECTURE`
- `REPOSITORY_GOVERNANCE`
- `EXTERNAL_SOURCE_FACT`
- `INFERENCE`
- `RECOMMENDATION`
- `UNKNOWN`

Proposed AIP-2 documents remain proposed. Informative research does not set
current decision status, and an external platform fact does not prove that a
BumpBox control exists.

## 4. Architecture-wide authority rules

1. Private source platforms are authoritative for private agreements, terms,
   service records, delivery facts, and their revisions.
2. Finalized Package Vault-owned program state is the proposed authority for
   accepted settlement state; exact representation remains later work.
3. Finalized standard SPL Token account state is authoritative for raw token
   balance, not controlled liability.
4. Solana consensus state is authoritative for commitment and finality; an
   RPC provider only reports an observation.
5. BumpBox proposals and transaction intents are authoritative only for their
   own off-chain records and never for settlement.
6. Frontends, adapters, RPC providers, indexers, read models, application
   databases, and webhooks MUST NOT be authoritative for funds.
7. Package Vault MUST NOT be authoritative for private service content.
8. Source platforms, including any future LuKul integration, MUST NOT be
   authoritative for funds.
9. Unknown state MUST remain unknown until reconciled against the appropriate
   authority.
10. Durable downstream effects MUST require finalized settlement and explicit
    reconciliation.

## 5. Material-fact matrix

Each record contains every field in the material-fact row schema. Combined
labels keep the matrix readable without changing their meaning.

### FACT-001 — Current BumpBox product position

- **Domain / Lifecycle point:** Product governance / current accepted position.
- **Proposed authoritative source / Derived copies:** Accepted product contract / README and architecture summaries.
- **Creator / Permitted modifier / Mutability:** Project owner through product governance / owner-authorized product phase / mutable only through an accepted replacement.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Repository acceptance / compare summaries to the product contract / contract wins / retain the last accepted position if summaries are unavailable.
- **Privacy classification / Retention/deletion limitation:** `public_derived` / retained as decision traceability.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-001` / `not_applicable` / `not_applicable`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** Product contract and ADR-0000 / `accepted` / `ACCEPTED_REQUIREMENT` / product contract, ADR-0000.

### FACT-002 — Current project name

- **Domain / Lifecycle point:** Public identity / current repository identity.
- **Proposed authoritative source / Derived copies:** ADR-0022 / README, indexes, and document titles.
- **Creator / Permitted modifier / Mutability:** Project owner / owner-authorized branding decision / mutable by a superseding decision.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Accepted ADR / compare public summaries to ADR-0022 / ADR-0022 wins / retain the accepted name.
- **Privacy classification / Retention/deletion limitation:** `public_derived` / retained in repository history.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-001` / `not_applicable` / `not_applicable`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** ADR-0022 / `accepted` / `ACCEPTED_DECISION` / ADR-0022.

### FACT-003 — Current public repository license

- **Domain / Lifecycle point:** Legal artifact / current repository content.
- **Proposed authoritative source / Derived copies:** Root `LICENSE` / ADR-0023 and repository summaries.
- **Creator / Permitted modifier / Mutability:** Project owner from the official Apache source / owner-authorized legal phase / mutable only through an explicit license decision and artifact change.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Repository artifact and recorded hash / compare summaries to `LICENSE` / `LICENSE` governs the realized text and ADR-0023 preserves history / retain the artifact if summaries fail.
- **Privacy classification / Retention/deletion limitation:** `public_derived` / retained under repository history and distribution obligations.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-001` / `DATA-049` / `not_applicable`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** Root `LICENSE` and ADR-0023 / `accepted` / `ACCEPTED_DECISION` / `LICENSE`, ADR-0023.

### FACT-004 — Private service agreement

- **Domain / Lifecycle point:** Private service truth / after private agreement creation.
- **Proposed authoritative source / Derived copies:** Private source platform / minimized references and user-facing summaries.
- **Creator / Permitted modifier / Mutability:** Authorized private-source participant / private source platform under its own rules / mutable within those rules.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Latest authoritative source revision / compare only purpose-limited references / private source wins for service truth and cannot rewrite finalized settlement / private fact becomes unavailable, not fabricated.
- **Privacy classification / Retention/deletion limitation:** `private_off_chain` / governed by the private source; chain references cannot erase public history.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-003`, `RESP-016` / `DATA-019`, `DATA-028`, `DATA-033` / `CONFLICT-019`, `CONFLICT-020`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** Product contract and proposed ADR-0006 / `accepted` / `ACCEPTED_REQUIREMENT` / product contract, owner decision record.

### FACT-005 — Private agreement terms

- **Domain / Lifecycle point:** Private service truth / current private terms revision.
- **Proposed authoritative source / Derived copies:** Private source platform or its private terms store / minimized commitment or private display.
- **Creator / Permitted modifier / Mutability:** Authorized private agreement participants / private source platform under accepted private rules / mutable before later-defined binding points.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Named private revision / compare a future commitment only under AIP-5 rules / private terms stay private and settlement history is not rewritten / mark unavailable if the store fails.
- **Privacy classification / Retention/deletion limitation:** `private_off_chain` / private retention applies; a public commitment, if later used, cannot be deleted from chain history.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-003`, `RESP-016` / `DATA-014`, `DATA-033`, `DATA-034` / `CONFLICT-004`, `CONFLICT-020`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** Product contract, on-chain/off-chain boundary, and AIP-5 / `accepted` / `ACCEPTED_REQUIREMENT` / product contract, terminology.

### FACT-006 — Private service record

- **Domain / Lifecycle point:** Private service truth / current source record.
- **Proposed authoritative source / Derived copies:** Private source platform / minimized adapter and private operational views.
- **Creator / Permitted modifier / Mutability:** Authorized source workflow / private source platform / mutable with source revision history.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Named source revision / preserve provenance across minimized copies / source record wins for service truth and never for funds / unavailable remains unknown outside the source.
- **Privacy classification / Retention/deletion limitation:** `private_off_chain` / source retention applies; no raw record is copied on-chain.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-003` / `DATA-019`, `DATA-029`, `DATA-037` / `CONFLICT-001`, `CONFLICT-019`, `CONFLICT-020`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** Product contract and proposed ADR-0006 / `accepted` / `ACCEPTED_REQUIREMENT` / product contract, system context.

### FACT-007 — Authoritative private delivery event

- **Domain / Lifecycle point:** Private service truth / recorded delivery event at a named source revision.
- **Proposed authoritative source / Derived copies:** Private source platform / sanitized adapter event and claim proposal.
- **Creator / Permitted modifier / Mutability:** Authorized source workflow / source platform through revisions / mutable only as private source history permits.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Named source revision / trace sanitized output to its source event / source owns delivery truth; delivery does not release funds / preserve “source unavailable” or “no claim” distinctly.
- **Privacy classification / Retention/deletion limitation:** `private_off_chain` / source retention applies and public derivatives remain independently persistent.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-003`, `RESP-004` / `DATA-029`, `DATA-037` / `CONFLICT-001`, `CONFLICT-002`, `CONFLICT-003`, `CONFLICT-004`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** Product contract and proposed ADR-0006 / `accepted` / `ACCEPTED_REQUIREMENT` / product contract, owner decision record.

### FACT-008 — Source-event revision

- **Domain / Lifecycle point:** Private integration truth / after a source correction or revision.
- **Proposed authoritative source / Derived copies:** Private source-platform revision history / adapter provenance and proposal metadata.
- **Creator / Permitted modifier / Mutability:** Private source platform / private source platform / append or correction semantics unresolved.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Named revision context / compare monotonicity under later AIP-5 rules / never silently roll source truth backward / quarantine unknown ordering.
- **Privacy classification / Retention/deletion limitation:** `opaque_reference` / detailed retention belongs to AIP-5 and private-source policy.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-003`, `RESP-004` / `DATA-037` / `CONFLICT-002`, `CONFLICT-003`, `CONFLICT-004`, `CONFLICT-006`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** AIP-5 adapter/revision contract / `proposed` / `PROPOSED_ARCHITECTURE` / system context, AIP-2B.2A discovery.

### FACT-009 — Sanitized adapter event

- **Domain / Lifecycle point:** Integration record / when an adapter emits minimized output.
- **Proposed authoritative source / Derived copies:** Adapter record for exactly what it emitted / proposal record and sanitized diagnostics.
- **Creator / Permitted modifier / Mutability:** Adapter / adapter under a later revision contract / append or supersession unresolved.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Source provenance required, no chain finality / compare with source revision and validation policy / source remains authoritative for service truth and adapter is non-authoritative for funds / quarantine invalid output.
- **Privacy classification / Retention/deletion limitation:** `opaque_reference` / minimize retention and never retain prohibited payload values.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-004`, `RESP-005` / `DATA-028`, `DATA-036`, `DATA-037` / `CONFLICT-005`, `CONFLICT-006`, `CONFLICT-007`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** Proposed ADR-0006 and AIP-5 / `proposed` / `PROPOSED_ARCHITECTURE` / system context, on-chain/off-chain boundary.

### FACT-010 — Adapter idempotency identity

- **Domain / Lifecycle point:** Integration control / receipt and replay handling.
- **Proposed authoritative source / Derived copies:** Future adapter-contract state / adapter and proposal-processing records.
- **Creator / Permitted modifier / Mutability:** Later adapter contract / later adapter contract / exact lifecycle unresolved.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Not a settlement-finality fact / later idempotency reconciliation / duplicate control never becomes fund truth / unresolved duplicates fail closed.
- **Privacy classification / Retention/deletion limitation:** `private_off_chain` / retention and deletion belong to AIP-5.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-004`, `RESP-005` / `DATA-035` / `CONFLICT-005`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** AIP-5 / `unresolved` / `UNKNOWN` / product contract, AIP-2B.2A discovery.

### FACT-011 — Off-chain claim proposal

- **Domain / Lifecycle point:** BumpBox policy / after minimized claim intent is created.
- **Proposed authoritative source / Derived copies:** BumpBox proposal record / frontend, SDK, and adapter views.
- **Creator / Permitted modifier / Mutability:** Authorized later-defined proposer / BumpBox proposal process / mutable or cancellable only under later rules.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** No chain finality; explicitly off-chain / compare to source provenance and any later chain transition / no financial effect until Package Vault state changes / display off-chain-only or stale status.
- **Privacy classification / Retention/deletion limitation:** `private_off_chain` / purpose-limited retention; any later public transaction persists independently.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-001`, `RESP-004`, `RESP-007` / `DATA-028`, `DATA-035`, `DATA-036` / `CONFLICT-001`, `CONFLICT-002`, `CONFLICT-005`, `CONFLICT-008`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** Proposed ADR-0006, AIP-3, and AIP-5 / `proposed` / `PROPOSED_ARCHITECTURE` / product contract, system context.

### FACT-012 — Transaction intent

- **Domain / Lifecycle point:** Transaction coordination / prepared for a specific signing request.
- **Proposed authoritative source / Derived copies:** Canonical transaction intent for that request / frontend presentation and wallet request.
- **Creator / Permitted modifier / Mutability:** Later BumpBox transaction coordinator / coordinator before signing / replaced rather than silently mutated after review.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** No settlement finality / bind later signed bytes to reviewed intent under AIP-6 / intent never overrides signed or finalized facts / show intent-only status.
- **Privacy classification / Retention/deletion limitation:** `private_off_chain` with public fields / retention policy deferred; never retain secrets.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-001`, `RESP-007`, `RESP-008`, `RESP-009`, `RESP-010` / `DATA-001`, `DATA-002`, `DATA-003`, `DATA-004`, `DATA-005` / `CONFLICT-008`, `CONFLICT-018`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** AIP-3 and AIP-6 / `proposed` / `PROPOSED_ARCHITECTURE` / system context, stakeholder specification.

### FACT-013 — Signed transaction bytes

- **Domain / Lifecycle point:** Wallet authorization / after required keys sign a byte sequence.
- **Proposed authoritative source / Derived copies:** Signed transaction artifact itself / wallet, submitter, and observability records.
- **Creator / Permitted modifier / Mutability:** Required signing keys through a wallet / no modifier without invalidating signatures / immutable as signed bytes.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Signature validity only; no landing guarantee / compare submitted bytes or signature to the intended request / signed artifact governs what was authorized, not settlement / retain unknown submission status.
- **Privacy classification / Retention/deletion limitation:** `private_off_chain` before submission; public metadata after landing / retention must avoid secrets.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-007`, `RESP-008`, `RESP-013` / `DATA-001`, `DATA-016`, `DATA-038` / `CONFLICT-009`, `CONFLICT-010`, `CONFLICT-011`, `CONFLICT-018`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** AIP-3 and AIP-6 / `proposed` / `EXTERNAL_SOURCE_FACT` / EXT-002, EXT-017.

### FACT-014 — Transaction submission state

- **Domain / Lifecycle point:** RPC observation / after an RPC acknowledges a submission request.
- **Proposed authoritative source / Derived copies:** Specific RPC acknowledgement for that request / submitter, frontend, and indexer status.
- **Creator / Permitted modifier / Mutability:** RPC endpoint / later observations may supersede status but not rewrite the acknowledgement / append-only observation history.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** No landing, success, confirmation, or finalization implied / query authoritative chain state and status / disagreement remains unknown / show submitted-status unknown.
- **Privacy classification / Retention/deletion limitation:** `public_derived` / signatures and public chain history may persist.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-013`, `RESP-014` / `DATA-016`, `DATA-018`, `DATA-038` / `CONFLICT-009`, `CONFLICT-010`, `CONFLICT-011`, `CONFLICT-016`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** Source-of-truth matrix and later ADR-0016 / `proposed` / `EXTERNAL_SOURCE_FACT` / EXT-008, EXT-009, EXT-010.

### FACT-015 — Agreement settlement state

- **Domain / Lifecycle point:** Public settlement truth / current accepted agreement state.
- **Proposed authoritative source / Derived copies:** Finalized Package Vault-owned program state / RPC observations, indexer, read model, and frontend.
- **Creator / Permitted modifier / Mutability:** Later authorized Package Vault transitions / Package Vault under later accepted rules / mutable until later-defined terminality.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Finalized / compare current program account and relevant token state / finalized Package Vault state wins over derived projections / last reconciled state becomes stale, never fabricated.
- **Privacy classification / Retention/deletion limitation:** `public_on_chain` / public chain history cannot be deleted.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-002`, `RESP-011`, `RESP-013`, `RESP-014`, `RESP-015` / `DATA-003`, `DATA-005`, `DATA-006`, `DATA-007`, `DATA-008`, `DATA-009`, `DATA-010`, `DATA-011`, `DATA-012` / `CONFLICT-013`, `CONFLICT-014`, `CONFLICT-019`, `CONFLICT-020`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** Proposed ADR-0006; exact representation AIP-3/AIP-4 / `proposed` / `PROPOSED_ARCHITECTURE` / ADR-0021, product contract.

### FACT-016 — Claim settlement state

- **Domain / Lifecycle point:** Public settlement truth / current accepted claim state.
- **Proposed authoritative source / Derived copies:** Finalized Package Vault-owned program state / RPC observations, events, indexer, read model, and frontend.
- **Creator / Permitted modifier / Mutability:** Later authorized Package Vault transitions / Package Vault under later accepted rules / mutable until later-defined terminality.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Finalized / reconcile current account and relevant token state / account state wins over event or projection / expose unknown or stale state during observation failure.
- **Privacy classification / Retention/deletion limitation:** `public_on_chain` / public history cannot be deleted.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-002`, `RESP-011`, `RESP-014`, `RESP-015` / `DATA-004`, `DATA-011`, `DATA-013`, `DATA-016`, `DATA-017` / `CONFLICT-003`, `CONFLICT-004`, `CONFLICT-012`, `CONFLICT-013`, `CONFLICT-014`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** Proposed ADR-0006; exact representation AIP-3/AIP-4 / `proposed` / `PROPOSED_ARCHITECTURE` / product contract, system context.

### FACT-017 — Agreement mint binding

- **Domain / Lifecycle point:** Public settlement configuration / current agreement.
- **Proposed authoritative source / Derived copies:** Finalized Package Vault agreement state / read model and signing preview.
- **Creator / Permitted modifier / Mutability:** Later agreement-creation transition / later rules / exact mutability unresolved.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Finalized / verify relevant finalized SPL Token state / Package Vault binding governs agreement policy while SPL state governs token-account mint / refuse unsupported or contradictory presentation.
- **Privacy classification / Retention/deletion limitation:** `public_on_chain` / chain history persists.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-002`, `RESP-012`, `RESP-014` / `DATA-005` / `CONFLICT-015`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** AIP-4 / `proposed` / `PROPOSED_ARCHITECTURE` / product contract, EXT-006.

### FACT-018 — Raw vault token balance

- **Domain / Lifecycle point:** Standard token state / named token account at a named slot.
- **Proposed authoritative source / Derived copies:** Finalized standard SPL Token account state / RPC observations, indexer, read model, and reconciliation input.
- **Creator / Permitted modifier / Mutability:** Standard Token Program effects / authorized token operations under later design / mutable.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Finalized / compare token account with Package Vault-controlled liability without equating them / raw balance remains its own fact / unknown if finalized token state cannot be observed.
- **Privacy classification / Retention/deletion limitation:** `public_on_chain` / history and current public state remain observable.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-011`, `RESP-012`, `RESP-013`, `RESP-014` / `DATA-005`, `DATA-017`, `DATA-018` / `CONFLICT-015`, `CONFLICT-016`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** AIP-4 and this matrix / `proposed` / `EXTERNAL_SOURCE_FACT` / EXT-006, EXT-011.

### FACT-019 — Controlled funded principal

- **Domain / Lifecycle point:** Public settlement accounting / accepted funding state.
- **Proposed authoritative source / Derived copies:** Finalized Package Vault state / indexer, read model, and reconciliation presentation.
- **Creator / Permitted modifier / Mutability:** Later authorized funding and settlement transitions / Package Vault rules / mutable under later accounting rules.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Finalized / compare Package Vault state with relevant token state / Package Vault accounting fact is distinct from balance / do not infer from vault balance during failure.
- **Privacy classification / Retention/deletion limitation:** `public_on_chain` / cannot be deleted from public history.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-002`, `RESP-012`, `RESP-014` / `DATA-005`, `DATA-006`, `DATA-007` / `CONFLICT-014`, `CONFLICT-015`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** AIP-4 / `proposed` / `PROPOSED_ARCHITECTURE` / ADR-0021, product contract.

### FACT-020 — Remaining controlled liability

- **Domain / Lifecycle point:** Public settlement accounting / current unsettled controlled obligation.
- **Proposed authoritative source / Derived copies:** Finalized Package Vault state / reconciliation and read-model views.
- **Creator / Permitted modifier / Mutability:** Later accepted financial transitions / Package Vault rules / mutable until later terminal conditions.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Finalized / compare independently with raw token balance / MUST NOT be inferred solely from balance / mark reconciliation unknown on incomplete inputs.
- **Privacy classification / Retention/deletion limitation:** `public_on_chain` / public state and history persist.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-002`, `RESP-014` / `DATA-007`, `DATA-008`, `DATA-009` / `CONFLICT-014`, `CONFLICT-015`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** AIP-4 / `proposed` / `PROPOSED_ARCHITECTURE` / product contract, settlement conformance research.

### FACT-021 — Reserved-unit liability

- **Domain / Lifecycle point:** Public settlement accounting / unresolved reserved service quantity.
- **Proposed authoritative source / Derived copies:** Finalized Package Vault state / indexer and read model.
- **Creator / Permitted modifier / Mutability:** Later accepted claim transitions / Package Vault rules / mutable under later state rules.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Finalized / reconcile with agreement and claim state / Package Vault state wins / remain unknown if authoritative state is unavailable.
- **Privacy classification / Retention/deletion limitation:** `public_on_chain` / public history persists.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-002`, `RESP-014` / `DATA-009`, `DATA-013` / `CONFLICT-014`, `CONFLICT-015`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** AIP-3 and AIP-4 / `proposed` / `PROPOSED_ARCHITECTURE` / product contract.

### FACT-022 — Released amount

- **Domain / Lifecycle point:** Public settlement accounting / cumulative accepted release.
- **Proposed authoritative source / Derived copies:** Finalized Package Vault state / finalized token movement, indexer, and read model.
- **Creator / Permitted modifier / Mutability:** Later authorized settlement transitions / Package Vault rules / monotonically constrained only by later accounting design.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Finalized / corroborate with relevant finalized token movement / Package Vault accounting governs the semantic amount / never infer success from submission alone.
- **Privacy classification / Retention/deletion limitation:** `public_on_chain` / public amount history remains linkable.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-002`, `RESP-012`, `RESP-014` / `DATA-008`, `DATA-016`, `DATA-017` / `CONFLICT-010`, `CONFLICT-011`, `CONFLICT-015`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** AIP-3 and AIP-4 / `proposed` / `PROPOSED_ARCHITECTURE` / product contract.

### FACT-023 — Refundable amount

- **Domain / Lifecycle point:** Public settlement accounting / later-defined eligible refund point.
- **Proposed authoritative source / Derived copies:** Finalized Package Vault state under later accepted rules / read model and signing preview.
- **Creator / Permitted modifier / Mutability:** Later accepted transitions / Package Vault rules / mutable until terminality.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Finalized / reconcile state and relevant token balance / Package Vault rules govern; no frontend or source inference / show unresolved or unavailable when eligibility cannot be established.
- **Privacy classification / Retention/deletion limitation:** `public_on_chain` / public history persists.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-002`, `RESP-007`, `RESP-014` / `DATA-006`, `DATA-007`, `DATA-008`, `DATA-009` / `CONFLICT-015`, `CONFLICT-018`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** AIP-3 and AIP-4 / `proposed` / `PROPOSED_ARCHITECTURE` / product contract, open questions.

### FACT-024 — Surplus vault amount

- **Domain / Lifecycle point:** Derived reconciliation / comparison at a named finalized context.
- **Proposed authoritative source / Derived copies:** Reconciliation service for its own derived classification result / alert, read model, and frontend.
- **Creator / Permitted modifier / Mutability:** Reconciliation service / recomputation from finalized inputs / changes when inputs or reconciliation context change.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Finalized raw balance and finalized controlled-liability state / compare without reclassifying either input / retain both source facts and mark divergence / remain unknown on incomplete input.
- **Privacy classification / Retention/deletion limitation:** `public_derived` / public inputs persist; derived alerts may be superseded but provenance retained.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-014`, `RESP-015` / `DATA-043`, `DATA-044` / `CONFLICT-015`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** This matrix; recovery policy AIP-4 / `proposed` / `PROPOSED_ARCHITECTURE` / product contract, settlement conformance research.

### FACT-025 — Settlement commitment or finality state

- **Domain / Lifecycle point:** Solana consensus / observation at a named slot and commitment.
- **Proposed authoritative source / Derived copies:** Solana consensus state / RPC, indexer, read model, and frontend observations.
- **Creator / Permitted modifier / Mutability:** Solana consensus / cluster consensus evolution / processed and confirmed observations may roll back; finalized is strongest listed commitment.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Explicit named level / compare provider observations and finalized state / provider disagreement does not create authority / remain unknown until authoritative reconciliation.
- **Privacy classification / Retention/deletion limitation:** `public_derived` / public transaction and account history may remain accessible.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-011`, `RESP-013`, `RESP-014` / `DATA-016`, `DATA-017`, `DATA-018`, `DATA-038` / `CONFLICT-009`, `CONFLICT-010`, `CONFLICT-011`, `CONFLICT-016`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** This matrix and later ADR-0016 / `accepted` / `EXTERNAL_SOURCE_FACT` / EXT-008, EXT-009, EXT-010, EXT-011.

### FACT-026 — Public program-event history

- **Domain / Lifecycle point:** Public chain history / finalized transaction and log observation.
- **Proposed authoritative source / Derived copies:** Finalized transaction and log history / indexer, read model, and diagnostics.
- **Creator / Permitted modifier / Mutability:** Future Package Vault execution as recorded by Solana / not modified as historical observation / append-only history subject to observation completeness.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Finalized for durable use / compare with current finalized account and token state / current account state wins for current settlement truth / missing logs remain an observation gap.
- **Privacy classification / Retention/deletion limitation:** `public_on_chain` / cannot be treated as erasable.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-002`, `RESP-011`, `RESP-013`, `RESP-014` / `DATA-016`, `DATA-017`, `DATA-038` / `CONFLICT-012`, `CONFLICT-013`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** This matrix; detailed event contract AIP-4/AIP-5 / `proposed` / `EXTERNAL_SOURCE_FACT` / EXT-013.

### FACT-027 — Indexed projection

- **Domain / Lifecycle point:** Derived operations / current indexed projection.
- **Proposed authoritative source / Derived copies:** Indexer or read model for its own projection / frontend and operational reports.
- **Creator / Permitted modifier / Mutability:** Indexer/reconciliation service / rebuild or correction from authoritative sources / mutable and rebuildable.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Named source slot and commitment / compare with finalized account and token state / projection becomes unreconciled when contradictory / expose stale or unavailable status.
- **Privacy classification / Retention/deletion limitation:** `public_derived` / may be deleted and rebuilt, while public source history remains.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-014`, `RESP-015`, `RESP-007` / `DATA-043`, `DATA-044` / `CONFLICT-014`, `CONFLICT-017`, `CONFLICT-018`, `CONFLICT-022`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** This matrix and AIP-6 / `proposed` / `PROPOSED_ARCHITECTURE` / system context, stakeholder specification.

### FACT-028 — Reconciliation status

- **Domain / Lifecycle point:** Derived operations / result of a named comparison.
- **Proposed authoritative source / Derived copies:** Reconciliation service for its own comparison result / read model, frontend, and alerting.
- **Creator / Permitted modifier / Mutability:** Reconciliation service / recomputation / mutable as source context changes.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Finalized relevant Package Vault and SPL Token inputs / explicit comparison with provenance / never overwrite source truth; mark unreconciled / remain unknown when comparison cannot complete.
- **Privacy classification / Retention/deletion limitation:** `public_derived` with private diagnostics excluded / status may be superseded; retain sufficient provenance without private data.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-014`, `RESP-015`, `RESP-007` / `DATA-043`, `DATA-044` / `CONFLICT-012`, `CONFLICT-013`, `CONFLICT-014`, `CONFLICT-015`, `CONFLICT-016`, `CONFLICT-017`, `CONFLICT-018`, `CONFLICT-022`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** This matrix; detailed contract AIP-5 / `proposed` / `PROPOSED_ARCHITECTURE` / system context.

### FACT-029 — Human-readable identity

- **Domain / Lifecycle point:** Private identity / current private record.
- **Proposed authoritative source / Derived copies:** Private identity or source system / purpose-limited private display.
- **Creator / Permitted modifier / Mutability:** Private identity system / authorized private operator or subject under its rules / mutable.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Not a chain-finality fact / never infer from wallet addresses / private identity source wins for identity only / identity remains unavailable when source fails.
- **Privacy classification / Retention/deletion limitation:** `private_off_chain` / private retention and deletion rules apply; public wallet history remains separate.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-003`, `RESP-016` / `DATA-020`, `DATA-021`, `DATA-022`, `DATA-023`, `DATA-024` / `CONFLICT-020`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** Product contract and on-chain/off-chain boundary / `accepted` / `ACCEPTED_REQUIREMENT` / product contract, terminology.

### FACT-030 — Private resolver evidence

- **Domain / Lifecycle point:** Private dispute evidence / current authorized evidence record.
- **Proposed authoritative source / Derived copies:** Authorized private evidence store / purpose-limited resolver view and optional later commitment.
- **Creator / Permitted modifier / Mutability:** Authorized parties under later evidence rules / evidence store under later access policy / exact immutability unresolved.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Not public finality; provenance required / later AIP-5 evidence contract / raw evidence never derives automatically from chain state / evidence unavailable is not evidence absent.
- **Privacy classification / Retention/deletion limitation:** `private_off_chain` / access, retention, and deletion deferred to AIP-5; raw evidence never required on-chain.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-016`, `RESP-004` / `DATA-015`, `DATA-031`, `DATA-032`, `DATA-034` / `CONFLICT-007`, `CONFLICT-020`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** AIP-5 / `proposed` / `PROPOSED_ARCHITECTURE` / product contract, stakeholder specification.

### FACT-031 — Signing preview

- **Domain / Lifecycle point:** Wallet interaction / a specific signing interaction.
- **Proposed authoritative source / Derived copies:** Wallet presentation for that interaction / user-observed UI and diagnostics.
- **Creator / Permitted modifier / Mutability:** Wallet from supplied request / wallet presentation logic / interaction-scoped.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Not settlement finality / later compare displayed intent with signed bytes / preview never overrides transaction or settlement truth / do not sign when preview is unavailable or contradictory under later controls.
- **Privacy classification / Retention/deletion limitation:** `private_off_chain` with public transaction fields / do not retain private context or secrets.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-007`, `RESP-008`, `RESP-009`, `RESP-010` / `DATA-001`, `DATA-002`, `DATA-003`, `DATA-004`, `DATA-005`, `DATA-016` / `CONFLICT-018`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** AIP-6 signing architecture / `proposed` / `EXTERNAL_SOURCE_FACT` / EXT-017, stakeholder specification.

### FACT-032 — Current program ID

- **Domain / Lifecycle point:** Deployment identity / current approved deployment.
- **Proposed authoritative source / Derived copies:** Future owner-approved deployment registry verified against finalized chain deployment state / frontend, SDK, indexer, and documentation.
- **Creator / Permitted modifier / Mutability:** Future deployment governance / owner-authorized deployment process / changes only through later governance.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Finalized deployment evidence / registry-to-chain verification / mismatch blocks use / no program ID is invented while unimplemented.
- **Privacy classification / Retention/deletion limitation:** `public_on_chain` / deployment history persists.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-011`, `RESP-018`, `RESP-007`, `RESP-014` / `DATA-002` / `CONFLICT-022`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** AIP-6/AIP-7 / `unresolved` / `UNKNOWN` / ADR-0021, system context.

### FACT-033 — Current program version

- **Domain / Lifecycle point:** Deployment compatibility / current approved release.
- **Proposed authoritative source / Derived copies:** Future approved release/deployment registry verified against finalized deployment evidence / clients, indexer, and read model.
- **Creator / Permitted modifier / Mutability:** Future release governance / authorized release process / versioned, exact format unresolved.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Approved release plus finalized deployment evidence / verify decoder compatibility / unsupported versions fail closed / do not guess a version.
- **Privacy classification / Retention/deletion limitation:** `public_derived` / release and migration history retained.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-009`, `RESP-010`, `RESP-014`, `RESP-018` / `DATA-045` / `CONFLICT-022`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** AIP-4/AIP-6 / `unresolved` / `UNKNOWN` / ADR-0021, architecture governance.

### FACT-034 — Current upgrade-authority address

- **Domain / Lifecycle point:** Deployment authority / current applicable deployment state.
- **Proposed authoritative source / Derived copies:** Finalized applicable loader or program-data state / deployment registry and governance view.
- **Creator / Permitted modifier / Mutability:** Applicable deployment mechanism / current authorized upgrade process / may rotate or be revoked under later governance.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Finalized / compare deployment registry with chain state / chain address governs the public fact while beneficial controller remains unresolved / block assurance claims when unknown.
- **Privacy classification / Retention/deletion limitation:** `public_on_chain` / public authority history may remain observable.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-011`, `RESP-018`, `RESP-014` / `DATA-046` / `CONFLICT-022`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** Governance AIP-4/AIP-6/AIP-7 / `proposed` / `EXTERNAL_SOURCE_FACT` / EXT-014.

### FACT-035 — Current protocol-administrator address

- **Domain / Lifecycle point:** Settlement configuration / current future configuration.
- **Proposed authoritative source / Derived copies:** Future finalized Package Vault configuration / deployment registry, indexer, read model, and signing preview.
- **Creator / Permitted modifier / Mutability:** Future accepted initialization or rotation transition / later authorized rules / unresolved.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Finalized / compare current Package Vault configuration / finalized configuration wins / no address is invented while unimplemented.
- **Privacy classification / Retention/deletion limitation:** `public_on_chain` / chain history persists.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-002`, `RESP-018`, `RESP-014` / `DATA-047` / `not_applicable`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** AIP-3/AIP-4 / `unresolved` / `UNKNOWN` / stakeholder specification, owner decision record.

### FACT-036 — Current agreement resolver address

- **Domain / Lifecycle point:** Agreement authority configuration / current future agreement.
- **Proposed authoritative source / Derived copies:** Future finalized Package Vault agreement state / indexer, read model, and signing preview.
- **Creator / Permitted modifier / Mutability:** Later agreement-creation or authorized transition / later accepted rules / exact mutability unresolved.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Finalized / compare current Package Vault agreement state / finalized agreement configuration wins / no address is invented while unimplemented.
- **Privacy classification / Retention/deletion limitation:** `public_on_chain` / public relationship history may remain linkable.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-002`, `RESP-014` / `DATA-048` / `not_applicable`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** AIP-3 and ADR-0007 / `unresolved` / `UNKNOWN` / owner decision record, stakeholder specification.

### FACT-037 — Current source-platform availability

- **Domain / Lifecycle point:** Operations / named time-scoped health observation.
- **Proposed authoritative source / Derived copies:** Named source health observation / status presentation and operational alerts.
- **Creator / Permitted modifier / Mutability:** Source-platform health surface or operator / new observations supersede older observations / time-varying.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Named observation time and provenance / compare independent symptoms without claiming universal truth / no universal authority exists for availability / display unknown when observation is stale or absent.
- **Privacy classification / Retention/deletion limitation:** `public_derived` or private operational detail / retain only minimized operational history.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-003`, `RESP-007` / `DATA-043`, `DATA-044` / `CONFLICT-019`, `CONFLICT-020`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** AIP-2B.4/AIP-7 / `proposed` / `PROPOSED_ARCHITECTURE` / system context.

### FACT-038 — Current BumpBox operational availability

- **Domain / Lifecycle point:** Operations / named time-scoped health observation.
- **Proposed authoritative source / Derived copies:** Named BumpBox health observation / frontend and operational status views.
- **Creator / Permitted modifier / Mutability:** Future BumpBox operational surface / new observations supersede older observations / time-varying.
- **Required finality or commitment / Reconciliation method / Conflict rule / Failure behavior:** Named observation time and provenance / compare component health without changing service or settlement truth / no universal authority exists for availability / show degraded or unknown.
- **Privacy classification / Retention/deletion limitation:** `public_derived` / minimized operational retention; no private enrichment.
- **Related `RESP-*` IDs / Related `DATA-*` IDs / Related `CONFLICT-*` IDs:** `RESP-001`, `RESP-007`, `RESP-014`, `RESP-015` / `DATA-043`, `DATA-044` / `CONFLICT-017`, `CONFLICT-018`, `CONFLICT-019`.
- **Owning ADR or specification / Current status / Evidence classification / Source references:** AIP-2B.4/AIP-7 / `proposed` / `PROPOSED_ARCHITECTURE` / system context.

## 6. Lifecycle authority transfers

The lifecycle tables distinguish creation of a new fact from transfer of
authority over an existing fact.

### Private service lifecycle

| Step | Fact created or changed | Prior authority | New authority | Transfer event and evidence | Authority result |
| --- | --- | --- | --- | --- | --- |
| 1 | Private agreement | `not_applicable` | Private source platform | Authorized private agreement creation and source record | The source platform owns private agreement truth. |
| 2 | Private service record | `not_applicable` | Private source platform | Authorized record creation and source revision | The source platform owns private service truth. |
| 3 | Private delivery event | `not_applicable` | Private source platform | Delivery event recorded at a named revision | The source platform owns the underlying delivery fact. |
| 4 | Source revision | Earlier source revision | Latest accepted source revision | Source correction with preserved revision evidence | Authority stays in the source platform; history is not silently rewritten. |
| 5 | Sanitized adapter event | `not_applicable` | Adapter record | Adapter emits minimized output with provenance | The adapter owns only what it emitted; service authority does not transfer. |
| 6 | Off-chain claim proposal | `not_applicable` | BumpBox proposal record | Proposal creation from validated intent | Proposal authority is off-chain only; financial authority does not transfer. |

Source-platform authority over the underlying service fact never transfers to
an adapter. An adapter has authority only for its exact sanitized output.
Claim intent has no financial effect, and a source correction cannot rewrite
finalized settlement.

### Transaction and settlement lifecycle

| Step | Fact created or observed | Authority | Evidence | Required interpretation |
| --- | --- | --- | --- | --- |
| 1 | Transaction intent created | Canonical intent record | Prepared request | Intent is not settlement. |
| 2 | Signed bytes produced | Signed transaction artifact | Valid signatures over bytes | Signature is key authorization, not settlement or comprehension. |
| 3 | RPC submission acknowledged | Specific acknowledgement | RPC response | Acceptance is an observation, not landing or settlement. |
| 4 | Processed observed | Solana consensus state, observed through RPC | Named fork/commitment observation | Rollback remains possible. |
| 5 | Confirmed observed | Solana consensus state, observed through RPC | Named confirmed observation | This is not the strongest durable state. |
| 6 | Finalized observed | Solana consensus state; Package Vault state for settlement meaning | Finalized relevant state | Finalized Package Vault state establishes the proposed settlement reference. |
| 7 | Program event indexed | Indexer projection | Event provenance and finalized context | Indexed events remain derived. |
| 8 | Program account state indexed | Indexer projection | Account, slot, and commitment context | Indexed state remains derived. |
| 9 | Projection reconciled | Reconciliation result | Comparison with finalized Package Vault and SPL Token state | Reconciled state remains derived; durable downstream effects require this step plus finalized settlement. |

## 7. Responsibility-boundary inventory

Each responsibility record contains every required field.

### RESP-001 — BumpBox claim/policy layer

- **Responsibilities owned / Responsibilities explicitly not owned:** Claim-policy orchestration, minimized public vocabulary, transaction-intent coordination, justified backend-neutral concepts, and derived reconciliation presentation / private service truth, token-program truth, unilateral fund release, or settlement truth independent of Package Vault.
- **Authoritative facts / Derived facts:** Its own off-chain proposals and transaction intents / service facts, Package Vault state, token state, finality, projections, and reconciliation inputs.
- **Inputs / Outputs:** Minimized source intent, user intent, wallet and chain observations / signing intent, policy presentation, and derived status.
- **Allowed dependencies / Prohibited dependencies:** Package Vault contract, wallet, Solana/RPC observation, derived services / LuKul, private source availability for settlement correctness, or a second MVP backend.
- **Availability assumptions / Failure independence:** May fail / source workflows and finalized settlement remain independently usable.
- **Security boundary / Privacy boundary:** No unilateral financial authority / no authoritative private service repository and only minimized inputs.
- **MVP/future status / Later owning document or ADR / Current status / Evidence classification:** MVP architecture / proposed ADR-0006, ADR-0007, AIP-3 / `proposed` / `PROPOSED_ARCHITECTURE`.

### RESP-002 — Package Vault

- **Responsibilities owned / Responsibilities explicitly not owned:** Accepted settlement state and constrained financial transition enforcement / private records, identities, terms, evidence narratives, or automatic service-quality judgment.
- **Authoritative facts / Derived facts:** Finalized agreement, claim, and controlled-liability state / raw token balance observations and off-chain service facts.
- **Inputs / Outputs:** Authorized later-defined transactions and relevant token state / public settlement state and constrained token effects.
- **Allowed dependencies / Prohibited dependencies:** Solana runtime and standard SPL Token Program / LuKul, private evidence availability, frontend, indexer, or source platform as financial authority.
- **Availability assumptions / Failure independence:** Chain execution may be unavailable / private source workflows continue and finalized history is not rewritten.
- **Security boundary / Privacy boundary:** Smallest fund-authority boundary / only minimized public settlement facts.
- **MVP/future status / Later owning document or ADR / Current status / Evidence classification:** Sole MVP reference backend, unimplemented / ADR-0006, AIP-3, AIP-4 / `accepted` / `ACCEPTED_DECISION`.

### RESP-003 — Private source platform

- **Responsibilities owned / Responsibilities explicitly not owned:** Private agreements, terms, service records, delivery facts, and corrections / settlement finality, fund release, refunds, or Package Vault state.
- **Authoritative facts / Derived facts:** Private service facts / read-only public settlement status if later consumed.
- **Inputs / Outputs:** Private user and service workflows / minimized asynchronous source events under a future adapter contract.
- **Allowed dependencies / Prohibited dependencies:** Its own private systems and optional future isolated adapter / BumpBox, Solana, RPC, or indexer availability for core operation.
- **Availability assumptions / Failure independence:** Independently operable / its failure cannot rewrite finalized settlement.
- **Security boundary / Privacy boundary:** No financial authority / private data remains outside BumpBox public and repository boundaries.
- **MVP/future status / Later owning document or ADR / Current status / Evidence classification:** Synthetic source boundary in MVP; real integrations future / ADR-0006 and AIP-5 / `accepted` / `ACCEPTED_REQUIREMENT`.

### RESP-004 — Source adapter

- **Responsibilities owned / Responsibilities explicitly not owned:** Sanitize, minimize, translate, validate, and emit claim intent / create service truth, release funds, or redefine finalized settlement.
- **Authoritative facts / Derived facts:** Its exact emitted record / source service facts and settlement status.
- **Inputs / Outputs:** Purpose-limited source event / sanitized asynchronous intent and provenance.
- **Allowed dependencies / Prohibited dependencies:** Private source interface and BumpBox adapter contract / direct fund movement, private payload persistence, or financial authority.
- **Availability assumptions / Failure independence:** May be unavailable / source and settlement remain independently authoritative.
- **Security boundary / Privacy boundary:** Untrusted input boundary requiring validation / data-minimization boundary.
- **MVP/future status / Later owning document or ADR / Current status / Evidence classification:** Synthetic MVP instance; real adapters future / ADR-0006 and AIP-5 / `proposed` / `PROPOSED_ARCHITECTURE`.

### RESP-005 — Synthetic adapter

- **Responsibilities owned / Responsibilities explicitly not owned:** Exercise the adapter boundary with synthetic data / represent production integration or real service truth.
- **Authoritative facts / Derived facts:** Its synthetic emitted record / synthetic source facts and derived demo views.
- **Inputs / Outputs:** Synthetic fixtures / minimized synthetic intent.
- **Allowed dependencies / Prohibited dependencies:** Synthetic private source emulator and adapter contract / LuKul, customer data, production systems, or direct fund release.
- **Availability assumptions / Failure independence:** Demo-only and disposable / failure stops synthetic automation only.
- **Security boundary / Privacy boundary:** No production authority / synthetic data only.
- **MVP/future status / Later owning document or ADR / Current status / Evidence classification:** MVP demonstration boundary / AIP-5/AIP-6 / `proposed` / `ACCEPTED_REQUIREMENT`.

### RESP-006 — Future LuKul adapter boundary

- **Responsibilities owned / Responsibilities explicitly not owned:** Possible future sanitized asynchronous intent and read-only status consumption after separate authorization / MVP dependency, direct fund release, shared signing origin, or BumpBox authority over LuKul.
- **Authoritative facts / Derived facts:** Only its future emitted adapter record / LuKul private facts and public settlement status.
- **Inputs / Outputs:** Separately authorized minimized event / claim intent or read-only status.
- **Allowed dependencies / Prohibited dependencies:** Future sanitized contract after security review / present access, private data transfer, shared infrastructure, or financial authority.
- **Availability assumptions / Failure independence:** Disabled in MVP / LuKul and BumpBox remain independently operable.
- **Security boundary / Privacy boundary:** Separate integration and signing boundary / no LuKul private field enters this repository.
- **MVP/future status / Later owning document or ADR / Current status / Evidence classification:** Future only / future owner-authorized integration phase / `accepted` / `ACCEPTED_REQUIREMENT`.

### RESP-007 — Web frontend

- **Responsibilities owned / Responsibilities explicitly not owned:** Present intent, coordinate wallets, and display qualified derived status / sign independently, determine financial truth, or overwrite authoritative state.
- **Authoritative facts / Derived facts:** Its own presentation state only / proposals, chain observations, projections, and reconciliation status.
- **Inputs / Outputs:** User input and derived data / signing requests and qualified displays.
- **Allowed dependencies / Prohibited dependencies:** Wallet, SDK/client, read model, and direct verification surfaces / secrets, unilateral fund movement, or financial authority.
- **Availability assumptions / Failure independence:** May be unavailable or hostile / source and settlement remain independently usable through other future clients.
- **Security boundary / Privacy boundary:** Outside settlement trust boundary / must not enrich public metadata with private context.
- **MVP/future status / Later owning document or ADR / Current status / Evidence classification:** MVP candidate container / ADR-0007 and AIP-6 / `proposed` / `PROPOSED_ARCHITECTURE`.

### RESP-008 — Wallet

- **Responsibilities owned / Responsibilities explicitly not owned:** Hold signing authority and authorize transaction bytes / prove comprehension, beneficial ownership, service truth, or settlement truth.
- **Authoritative facts / Derived facts:** Signing interaction and produced signatures / transaction intent and chain status.
- **Inputs / Outputs:** Signing request / approval, rejection, or signed bytes.
- **Allowed dependencies / Prohibited dependencies:** Wallet-standard interaction and user-controlled keys / frontend custody of secrets or fee sponsorship as authorization substitution.
- **Availability assumptions / Failure independence:** May be unavailable or compromised / no new user-authorized action proceeds; existing authoritative facts remain.
- **Security boundary / Privacy boundary:** Critical signing boundary / wallet linkage is public after chain interaction.
- **MVP/future status / Later owning document or ADR / Current status / Evidence classification:** MVP external dependency / ADR-0007 and AIP-6 / `accepted` / `EXTERNAL_SOURCE_FACT`.

### RESP-009 — Generated client

- **Responsibilities owned / Responsibilities explicitly not owned:** Encode a later accepted program interface mechanically / make policy, hold authority, or act as a deployed container.
- **Authoritative facts / Derived facts:** Its generated artifact version only / program interface representation.
- **Inputs / Outputs:** Approved interface source / typed construction and decoding surface.
- **Allowed dependencies / Prohibited dependencies:** Later approved interface and toolchain / private source systems or independent financial authority.
- **Availability assumptions / Failure independence:** Replaceable code artifact / absence affects clients, not source or chain authority.
- **Security boundary / Privacy boundary:** Untrusted until version-matched and verified / no private data ownership.
- **MVP/future status / Later owning document or ADR / Current status / Evidence classification:** Future code component / AIP-4/AIP-6 / `unresolved` / `UNKNOWN`.

### RESP-010 — Handwritten SDK

- **Responsibilities owned / Responsibilities explicitly not owned:** Expose product-level concepts and safe coordination around a later interface / redefine program rules or hold funds.
- **Authoritative facts / Derived facts:** Its own release/version metadata / program, policy, and projection data.
- **Inputs / Outputs:** Generated client and accepted specifications / application-facing intent and interpretation helpers.
- **Allowed dependencies / Prohibited dependencies:** Version-matched generated client and public specifications / private service authority or hidden financial policy.
- **Availability assumptions / Failure independence:** Replaceable code component / its failure does not alter source or settlement truth.
- **Security boundary / Privacy boundary:** Must preserve signer and authority boundaries / minimize private inputs.
- **MVP/future status / Later owning document or ADR / Current status / Evidence classification:** Future code component / AIP-6 / `unresolved` / `UNKNOWN`.

### RESP-011 — Solana cluster

- **Responsibilities owned / Responsibilities explicitly not owned:** Consensus, transaction execution, account state, and commitment/finality / BumpBox product policy or private service truth.
- **Authoritative facts / Derived facts:** Consensus state, transaction history, and finality / RPC and indexer observations.
- **Inputs / Outputs:** Submitted transactions / public execution results and state.
- **Allowed dependencies / Prohibited dependencies:** Protocol-defined runtime and programs / private source semantics.
- **Availability assumptions / Failure independence:** May be unavailable or partitioned / source workflows continue; no financial result is fabricated.
- **Security boundary / Privacy boundary:** Public execution boundary / public metadata remains linkable.
- **MVP/future status / Later owning document or ADR / Current status / Evidence classification:** MVP external dependency for settlement / ADR-0006 and AIP-6 / `accepted` / `EXTERNAL_SOURCE_FACT`.

### RESP-012 — Standard SPL Token Program

- **Responsibilities owned / Responsibilities explicitly not owned:** Standard token-account mint, authority, and raw balance semantics / Package Vault controlled liability or service policy.
- **Authoritative facts / Derived facts:** Finalized token-account state / reconciliation classification and product views.
- **Inputs / Outputs:** Authorized token operations / token-account state changes.
- **Allowed dependencies / Prohibited dependencies:** Solana runtime and later validated accounts / private source data or hidden liability semantics.
- **Availability assumptions / Failure independence:** Follows Solana availability / no service fact is changed during unavailability.
- **Security boundary / Privacy boundary:** Token authority boundary / amounts and participants are public.
- **MVP/future status / Later owning document or ADR / Current status / Evidence classification:** MVP external dependency / AIP-4 / `accepted` / `EXTERNAL_SOURCE_FACT`.

### RESP-013 — RPC provider

- **Responsibilities owned / Responsibilities explicitly not owned:** Submit requests and expose observations / consensus, settlement authority, or proof of completeness.
- **Authoritative facts / Derived facts:** Its own acknowledgement and response / chain state, statuses, logs, and accounts.
- **Inputs / Outputs:** Queries, subscriptions, and signed bytes / observations and acknowledgements.
- **Allowed dependencies / Prohibited dependencies:** Solana interfaces / financial authority, private service enrichment, or vendor-specific truth.
- **Availability assumptions / Failure independence:** May be stale, malicious, or unavailable / source and finalized chain truth persist independently.
- **Security boundary / Privacy boundary:** Hostile observation boundary / credentials remain secret and queries may reveal interest.
- **MVP/future status / Later owning document or ADR / Current status / Evidence classification:** MVP external dependency category, vendor unresolved / AIP-6 / `accepted` / `EXTERNAL_SOURCE_FACT`.

### RESP-014 — Indexer/reconciliation service

- **Responsibilities owned / Responsibilities explicitly not owned:** Rebuildable indexing, finalized reconciliation, freshness, and discrepancy status / financial authority or rewriting source facts.
- **Authoritative facts / Derived facts:** Its own projection and comparison result / Package Vault, token, transaction, log, and private-reference observations.
- **Inputs / Outputs:** Named commitment/slot observations and authoritative inputs / projection, freshness, reconciliation status, and sanitized alerts.
- **Allowed dependencies / Prohibited dependencies:** RPC and later approved public interfaces / becoming sole source for funds or retaining prohibited private data.
- **Availability assumptions / Failure independence:** May restart or lag / chain and source truth remain; projection becomes stale or unavailable.
- **Security boundary / Privacy boundary:** Derived-system boundary / must not amplify public data with private context.
- **MVP/future status / Later owning document or ADR / Current status / Evidence classification:** MVP candidate container / ADR-0006, AIP-5, AIP-6 / `proposed` / `PROPOSED_ARCHITECTURE`.

### RESP-015 — Read-model database

- **Responsibilities owned / Responsibilities explicitly not owned:** Store rebuildable query projection / settlement, service, or reconciliation authority beyond its stored projection.
- **Authoritative facts / Derived facts:** Its own stored rows only / all displayed domain facts.
- **Inputs / Outputs:** Indexer projection / query results.
- **Allowed dependencies / Prohibited dependencies:** Indexer/reconciliation service / direct fund authority, secrets, or authoritative private service repository.
- **Availability assumptions / Failure independence:** May be deleted or unavailable / rebuild from authoritative public sources; never fabricate current state.
- **Security boundary / Privacy boundary:** Operational storage boundary / no private enrichment and no prohibited fields.
- **MVP/future status / Later owning document or ADR / Current status / Evidence classification:** MVP candidate container / AIP-6 / `proposed` / `PROPOSED_ARCHITECTURE`.

### RESP-016 — Private terms/evidence store

- **Responsibilities owned / Responsibilities explicitly not owned:** Retain authorized private terms and evidence / financial state, automatic service judgment, or on-chain publication.
- **Authoritative facts / Derived facts:** Its stored private artifacts under private policy / optional future commitments and purpose-limited views.
- **Inputs / Outputs:** Authorized private documents / authorized private retrieval or minimized commitment input.
- **Allowed dependencies / Prohibited dependencies:** Private source platform and later access control / public payloads, repository fixtures, logs, or financial authority.
- **Availability assumptions / Failure independence:** May be unavailable / settlement history remains queryable, while evidence remains unavailable rather than inferred.
- **Security boundary / Privacy boundary:** Sensitive private-store boundary / raw evidence and identity remain off-chain.
- **MVP/future status / Later owning document or ADR / Current status / Evidence classification:** Private source-owned; synthetic demo boundary conditional / AIP-5 / `proposed` / `PROPOSED_ARCHITECTURE`.

### RESP-017 — Future transaction-fee sponsor

- **Responsibilities owned / Responsibilities explicitly not owned:** Optionally pay network fees under later policy / replace token-owner, role, wallet, or transaction authorization.
- **Authoritative facts / Derived facts:** Its own sponsorship decision and payment record / transaction intent and settlement status.
- **Inputs / Outputs:** Eligible signed or signable transaction request / fee-payer contribution or refusal.
- **Allowed dependencies / Prohibited dependencies:** Later abuse policy and Solana transaction model / custody of user secrets or financial policy authority.
- **Availability assumptions / Failure independence:** Optional and may fail / users may require another fee path; existing truth remains.
- **Security boundary / Privacy boundary:** Abuse and availability boundary / must not collect unnecessary private context.
- **MVP/future status / Later owning document or ADR / Current status / Evidence classification:** Future / AIP-6/AIP-7 / `unresolved` / `EXTERNAL_SOURCE_FACT`.

### RESP-018 — Future upgrade/deployment operator

- **Responsibilities owned / Responsibilities explicitly not owned:** Execute later owner-approved deployment or upgrade procedure / gain implied protocol-administrator, resolver, or agreement-principal authority.
- **Authoritative facts / Derived facts:** Its own operational record; finalized loader state owns public authority address / release registry and operational observations.
- **Inputs / Outputs:** Approved release and governance authorization / deployment evidence and registry update.
- **Allowed dependencies / Prohibited dependencies:** Later governance, deployment registry, and Solana / unilateral unreviewed replacement or private source access.
- **Availability assumptions / Failure independence:** Future critical operator / unavailability blocks upgrades, not current source workflows or finalized state.
- **Security boundary / Privacy boundary:** Critical unresolved superuser boundary / key material is secret and never enters documentation.
- **MVP/future status / Later owning document or ADR / Current status / Evidence classification:** Future / AIP-4/AIP-6/AIP-7 / `unresolved` / `EXTERNAL_SOURCE_FACT`.

## 8. Derived-system and reconciliation rules

1. An indexer and read model MUST be rebuildable.
2. Derived systems MUST expose source commitment or finality, source slot or
   equivalent context, freshness, and reconciliation status.
3. Program events MAY accelerate indexing but MUST NOT replace current
   authoritative account reconciliation.
4. RPC data is an observation. Webhooks and subscriptions are hints.
5. An absent RPC observation remains unknown until authoritative
   reconciliation.
6. A projection conflict MUST NOT be resolved by overwriting Package Vault or
   private source truth.
7. Adapter or application idempotency state MUST NOT become financial truth.
8. Raw vault balance MUST NOT be treated as controlled liability.
9. Reconciliation status is authoritative only for the reconciler's own
   comparison result.
10. Reconciliation MUST retain provenance for every input and MUST fail closed
    when a required decoder or authoritative input is unsupported.

Detailed identity, ordering, replay, cursor, retry, and persistence mechanisms
remain deferred.

## 9. Finality and status semantics

The architecture-level vocabulary is:

- **`transaction_intent_created`:** An off-chain transaction representation
  was prepared for review. It is not signed, submitted, or authoritative for
  settlement.
- **`transaction_submitted`:** An RPC node accepted signed bytes for
  forwarding. Landing is not proven.
- **`transaction_processed_observed`:** A node observed execution on its
  current fork. Rollback remains possible.
- **`transaction_confirmed_observed`:** The transaction is observed on a
  cluster-confirmed fork. It is not the strongest durable state.
- **`transaction_finalized_observed`:** The transaction or relevant state is
  observed at finalized commitment.
- **`program_event_indexed`:** A derived system stored an observed program
  event or log.
- **`program_account_state_indexed`:** A derived system stored observed
  current program-account state at a named slot and commitment.
- **`projection_reconciled`:** The derived projection was compared
  successfully against finalized relevant Package Vault and SPL Token state.
- **`product_claim_submitted`:** A later-defined on-chain business transition
  was submitted. The term MUST always be qualified by transaction status.
- **`offchain_claim_proposal`:** Claim intent exists off-chain and has no
  settlement effect.
- **`settlement_completed`:** This term MAY be used only with an explicit
  authoritative state plus finalized and reconciliation qualification.
- **`agreement_completed`:** A product/business lifecycle status whose exact
  terminal definition remains owned by AIP-3.

`submitted` alone is insufficient. A claim proposal must be qualified as
off-chain or on-chain. `completed` must name product, program, finality,
indexing, and reconciliation context. Indexed does not mean reconciled, and
finalized does not mean the application projection is reconciled. Durable
downstream effects require finalized settlement and explicit reconciliation.
A later ADR-0016 may own implementation-level confirmation, replay, and
indexing semantics; this specification owns the context-level vocabulary.

## 10. Conflict and reconciliation catalogue

### CONFLICT-001 — Delivery exists without a chain claim

- **Conflicting facts / Authoritative source for each fact:** Private delivery exists / private source platform; no observed claim / finalized Package Vault state plus observation context.
- **Required response / Prohibited response:** Preserve both and show that no claim exists / fabricate a claim or settlement.
- **Alert/reconciliation owner / User-visible status:** BumpBox proposal/reconciliation surface / delivered privately; no on-chain claim.
- **Privacy implications:** Do not expose private delivery content to explain the absence.
- **Later owning ADR or specification / Current status / Whether the case blocks AIP-2C:** AIP-3/AIP-5 / `proposed` / yes until the separation rule is accepted.

### CONFLICT-002 — Source correction before transaction submission

- **Conflicting facts / Authoritative source for each fact:** New source revision / source platform; stale proposal / BumpBox proposal record.
- **Required response / Prohibited response:** Invalidate or rebuild stale proposal / knowingly submit stale intent.
- **Alert/reconciliation owner / User-visible status:** Adapter/BumpBox proposal boundary / proposal stale or withdrawn.
- **Privacy implications:** Preserve revision provenance without logging source content.
- **Later owning ADR or specification / Current status / Whether the case blocks AIP-2C:** AIP-5 / `proposed` / no after the principle is accepted.

### CONFLICT-003 — Source correction after submission and before settlement

- **Conflicting facts / Authoritative source for each fact:** Corrected service fact / source platform; submitted transaction observation / RPC; current settlement / Package Vault.
- **Required response / Prohibited response:** Expose pending divergence / silently rewrite chain state or invent cancellation.
- **Alert/reconciliation owner / User-visible status:** BumpBox reconciliation surface / submitted with source divergence.
- **Privacy implications:** Do not reveal correction content publicly.
- **Later owning ADR or specification / Current status / Whether the case blocks AIP-2C:** AIP-3/AIP-5 / `proposed` / no; exact transition handling is deferred.

### CONFLICT-004 — Source correction after finalized settlement

- **Conflicting facts / Authoritative source for each fact:** Corrected private service fact / source platform; finalized settlement / Package Vault.
- **Required response / Prohibited response:** Preserve both domain truths and alert / automatically rewrite finalized settlement or private source records.
- **Alert/reconciliation owner / User-visible status:** Reconciliation service / finalized settlement with later source correction.
- **Privacy implications:** Alert must not disclose private correction content.
- **Later owning ADR or specification / Current status / Whether the case blocks AIP-2C:** ADR-0006 and AIP-5 / `proposed` / yes until cross-domain independence is accepted.

### CONFLICT-005 — Duplicate adapter intent

- **Conflicting facts / Authoritative source for each fact:** Duplicate emitted intents / adapter records; financial state / Package Vault.
- **Required response / Prohibited response:** Prevent duplicate logical or financial effect / treat idempotency state as fund truth.
- **Alert/reconciliation owner / User-visible status:** Adapter/BumpBox boundary / duplicate quarantined or unresolved.
- **Privacy implications:** Duplicate diagnostics omit private payloads and keys.
- **Later owning ADR or specification / Current status / Whether the case blocks AIP-2C:** AIP-5 / `proposed` / no; algorithm deferred.

### CONFLICT-006 — Older source revision arrives after a newer revision

- **Conflicting facts / Authoritative source for each fact:** Revision ordering / source platform; adapter arrival order / adapter record.
- **Required response / Prohibited response:** Quarantine or reject under later revision rules / silently roll source truth backward.
- **Alert/reconciliation owner / User-visible status:** Adapter operator / source revision ordering unresolved.
- **Privacy implications:** Store only minimized revision references.
- **Later owning ADR or specification / Current status / Whether the case blocks AIP-2C:** AIP-5 / `proposed` / no; ordering contract deferred.

### CONFLICT-007 — Adapter emits a prohibited field

- **Conflicting facts / Authoritative source for each fact:** Adapter payload / adapter record; allowed boundary / on-chain/off-chain specification.
- **Required response / Prohibited response:** Reject or quarantine without logging the prohibited value / forward it publicly.
- **Alert/reconciliation owner / User-visible status:** Adapter operator and privacy review / rejected for boundary violation.
- **Privacy implications:** The prohibited value must not appear in logs, telemetry, alerts, or fixtures.
- **Later owning ADR or specification / Current status / Whether the case blocks AIP-2C:** On-chain/off-chain boundary and AIP-5 / `proposed` / yes until field policy is accepted.

### CONFLICT-008 — Proposal exists but transaction was never submitted

- **Conflicting facts / Authoritative source for each fact:** Off-chain proposal / BumpBox proposal record; no chain submission / no authoritative chain effect.
- **Required response / Prohibited response:** Show off-chain-only status / claim chain activity.
- **Alert/reconciliation owner / User-visible status:** BumpBox/frontend / off-chain claim proposal.
- **Privacy implications:** Do not publish the private proposal merely to prove it exists.
- **Later owning ADR or specification / Current status / Whether the case blocks AIP-2C:** AIP-3/AIP-6 / `proposed` / no.

### CONFLICT-009 — Submission acknowledged but landing unknown

- **Conflicting facts / Authoritative source for each fact:** RPC acknowledgement / RPC; chain landing / Solana consensus state.
- **Required response / Prohibited response:** Keep unknown and reconcile / claim success or failure.
- **Alert/reconciliation owner / User-visible status:** Submitter and reconciliation service / submitted; landing unknown.
- **Privacy implications:** Only public signature/status data may be exposed.
- **Later owning ADR or specification / Current status / Whether the case blocks AIP-2C:** Later ADR-0016 / `proposed` / no.

### CONFLICT-010 — Processed transaction rolls back

- **Conflicting facts / Authoritative source for each fact:** Earlier processed observation / RPC; later consensus state / Solana.
- **Required response / Prohibited response:** Remove provisional derived effect / permit any durable downstream effect.
- **Alert/reconciliation owner / User-visible status:** Reconciliation service / rolled back or not finalized.
- **Privacy implications:** No private enrichment in rollback diagnostics.
- **Later owning ADR or specification / Current status / Whether the case blocks AIP-2C:** Later ADR-0016 and AIP-2B.4 / `proposed` / no.

### CONFLICT-011 — Confirmed but not finalized

- **Conflicting facts / Authoritative source for each fact:** Confirmed observation / Solana via RPC; finalized status absent / Solana consensus.
- **Required response / Prohibited response:** Show confirmed and pending finality / durable downstream effect.
- **Alert/reconciliation owner / User-visible status:** Reconciliation service / confirmed; not finalized.
- **Privacy implications:** Public status only.
- **Later owning ADR or specification / Current status / Whether the case blocks AIP-2C:** Later ADR-0016 / `proposed` / no.

### CONFLICT-012 — Event observed but expected account state missing

- **Conflicting facts / Authoritative source for each fact:** Event observation / finalized log history; current settlement state / finalized Package Vault account.
- **Required response / Prohibited response:** Treat event as a hint and verify / fabricate current state from the event.
- **Alert/reconciliation owner / User-visible status:** Indexer/reconciler / event observed; state unverified.
- **Privacy implications:** Public diagnostics must not add private context.
- **Later owning ADR or specification / Current status / Whether the case blocks AIP-2C:** AIP-5/AIP-6 / `proposed` / no.

### CONFLICT-013 — Account changed but expected event is missing

- **Conflicting facts / Authoritative source for each fact:** Current account state / finalized Package Vault state; event absence / incomplete observation.
- **Required response / Prohibited response:** Account state wins for current settlement truth / treat event absence as proof no change occurred.
- **Alert/reconciliation owner / User-visible status:** Indexer/reconciler / current state verified; event history incomplete.
- **Privacy implications:** Public state remains public; no private inference.
- **Later owning ADR or specification / Current status / Whether the case blocks AIP-2C:** AIP-5/AIP-6 / `proposed` / no.

### CONFLICT-014 — Projection disagrees with finalized Package Vault state

- **Conflicting facts / Authoritative source for each fact:** Projection / indexer or read model; settlement / finalized Package Vault state.
- **Required response / Prohibited response:** Mark unreconciled and rebuild or correct projection / leave projection marked reconciled.
- **Alert/reconciliation owner / User-visible status:** Indexer/reconciliation operator / stale or unreconciled.
- **Privacy implications:** Alerts contain only sanitized public context.
- **Later owning ADR or specification / Current status / Whether the case blocks AIP-2C:** This matrix and AIP-6 / `proposed` / yes until non-authority is accepted.

### CONFLICT-015 — Raw token balance differs from controlled liability

- **Conflicting facts / Authoritative source for each fact:** Raw balance / finalized SPL Token account; controlled liability / finalized Package Vault state.
- **Required response / Prohibited response:** Preserve both and raise deficit or surplus divergence / automatically reclassify principal, liability, refund, or surplus.
- **Alert/reconciliation owner / User-visible status:** Reconciliation service / financial divergence; action unavailable pending later policy.
- **Privacy implications:** Values are public and linkable; do not add service context.
- **Later owning ADR or specification / Current status / Whether the case blocks AIP-2C:** This matrix; accounting AIP-4 / `proposed` / yes until fact separation is accepted.

### CONFLICT-016 — RPC providers disagree

- **Conflicting facts / Authoritative source for each fact:** Provider observations / each RPC provider; consensus state / Solana.
- **Required response / Prohibited response:** Compare commitment and cluster context and remain unknown until reconciled / select a convenient answer as authoritative.
- **Alert/reconciliation owner / User-visible status:** RPC/reconciliation operator / observations disagree.
- **Privacy implications:** Do not disclose credentials or private query context.
- **Later owning ADR or specification / Current status / Whether the case blocks AIP-2C:** AIP-6/AIP-7 / `proposed` / no.

### CONFLICT-017 — Read model is stale

- **Conflicting facts / Authoritative source for each fact:** Cached projection / read model; current settlement / finalized Package Vault state.
- **Required response / Prohibited response:** Expose staleness and last reconciled context / present it as current authoritative settlement.
- **Alert/reconciliation owner / User-visible status:** Read-model/indexer operator / stale as of named context.
- **Privacy implications:** Freshness telemetry must not enrich public data with private facts.
- **Later owning ADR or specification / Current status / Whether the case blocks AIP-2C:** AIP-2B.4/AIP-6 / `proposed` / no.

### CONFLICT-018 — Frontend contradicts authoritative state

- **Conflicting facts / Authoritative source for each fact:** Display or action state / frontend; authoritative domain fact / relevant source.
- **Required response / Prohibited response:** Correct or disable affected action or display / let display state overwrite settlement state.
- **Alert/reconciliation owner / User-visible status:** Frontend operator / contradictory or unavailable; verify authoritative source.
- **Privacy implications:** Error reporting must not expose private context.
- **Later owning ADR or specification / Current status / Whether the case blocks AIP-2C:** ADR-0007, AIP-2B.4, AIP-6 / `proposed` / no.

### CONFLICT-019 — Settlement unavailable while source workflows continue

- **Conflicting facts / Authoritative source for each fact:** Source workflows / private source platform; settlement availability / named operational observation.
- **Required response / Prohibited response:** Continue source workflows and show settlement unavailable or unknown / fabricate financial effects.
- **Alert/reconciliation owner / User-visible status:** BumpBox operator / private workflow available; settlement unavailable.
- **Privacy implications:** Status must not expose private service activity.
- **Later owning ADR or specification / Current status / Whether the case blocks AIP-2C:** ADR-0006 and AIP-2B.4 / `accepted` / yes until failure independence is accepted in AIP-2C.

### CONFLICT-020 — Source unavailable while settlement remains queryable

- **Conflicting facts / Authoritative source for each fact:** Private service facts unavailable / source health observation; finalized settlement / Package Vault and Solana.
- **Required response / Prohibited response:** Keep settlement queryable and private facts unavailable / infer missing private facts from chain state.
- **Alert/reconciliation owner / User-visible status:** Source and BumpBox operators / settlement available; private service details unavailable.
- **Privacy implications:** Chain data cannot be used to reconstruct or claim private truth.
- **Later owning ADR or specification / Current status / Whether the case blocks AIP-2C:** ADR-0006 and AIP-2B.4 / `accepted` / yes until failure independence is accepted in AIP-2C.

### CONFLICT-021 — Future LuKul status copy disagrees with chain

- **Conflicting facts / Authoritative source for each fact:** Private service record / LuKul in a future authorized phase; funds / finalized Package Vault state.
- **Required response / Prohibited response:** Chain governs funds, LuKul governs its private record, and a read-only discrepancy is exposed / either domain rewrites the other.
- **Alert/reconciliation owner / User-visible status:** Future isolated integration operator / read-only cross-domain discrepancy.
- **Privacy implications:** No LuKul private content enters public status or this repository.
- **Later owning ADR or specification / Current status / Whether the case blocks AIP-2C:** Future integration authorization / `accepted` / no; integration is outside MVP.

### CONFLICT-022 — Program version changes before indexer support

- **Conflicting facts / Authoritative source for each fact:** Deployed version evidence / deployment registry and finalized state; decoder support / indexer release.
- **Required response / Prohibited response:** Mark unsupported or unreconciled and fail closed / speculative decoding.
- **Alert/reconciliation owner / User-visible status:** Upgrade/deployment and indexer operators / unsupported program version.
- **Privacy implications:** Version alerts use public technical metadata only.
- **Later owning ADR or specification / Current status / Whether the case blocks AIP-2C:** AIP-4/AIP-6 / `proposed` / no; detailed version handling deferred.

## 11. Failure-independence matrix

| Failure | What continues | What stops | Read-only or unknown state | MUST NOT be fabricated | Authoritative recovery source | User-visible status | Later quality scenario |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BumpBox unavailable | Private source workflows and existing chain settlement | BumpBox coordination and derived presentation | Source and chain may remain independently readable | Claim, settlement, or reconciliation success | Private source platform and finalized chain state | BumpBox unavailable; independent systems may continue | AIP-2B.4 reliability |
| Solana unavailable | Private source workflows and off-chain records | New settlement execution and authoritative chain reads | Last reconciled projection is stale; current settlement unknown | Financial transition or finality | Restored Solana consensus plus reconciliation | Settlement network unavailable | AIP-2B.4 reliability |
| RPC unavailable | Private source workflows and chain consensus | Submission and observation through that RPC | Cached views are stale or read-only | Current chain status | Restored independent RPC observation reconciled to finalized state | Chain observation unavailable | AIP-2B.4 reliability |
| Private source platform unavailable | Finalized settlement remains queryable | Private service workflow and source fact access | Private facts unknown | Service delivery, identity, or evidence | Restored private source platform | Private service details unavailable; settlement may remain available | AIP-2B.4 reliability/privacy |
| Wallet unavailable | Source workflows and existing state observation | New user-authorized signing | Read-only views may continue | User authorization | Restored or replaced wallet under later recovery policy | Signing unavailable | AIP-2B.4 usability/reliability |
| Frontend unavailable | Source systems, wallet, chain, and backend can remain independent | That presentation and coordination path | Other future verified clients may be read-only or usable | Intent, settlement, or reconciliation | Authoritative source plus replacement verified client | Frontend unavailable | AIP-2B.4 usability/reliability |
| Indexer unavailable | Chain and source authorities continue | Search, projection updates, and reconciliation service | Read model becomes stale | Current indexed or reconciled status | Rebuild from finalized Package Vault, token, and history inputs | Indexed view unavailable or stale | AIP-2B.4 recoverability |
| Read model unavailable | Chain, source, and indexer may continue | Query projection delivery | Direct authoritative observations may be read-only | Current display state | Rebuild from indexer/reconciler and authoritative sources | Read model unavailable | AIP-2B.4 recoverability |
| Adapter unavailable | Source workflows and existing settlement continue | Automated sanitized claim intent | Existing proposals retain qualified status | Delivery, proposal, or settlement | Restored adapter plus source revision reconciliation | Automated proposal unavailable | AIP-2B.4 reliability |
| Private evidence store unavailable | Source workflows not requiring evidence and finalized settlement query | Evidence access and evidence-dependent later resolution | Evidence status unknown | Evidence absence or dispute outcome | Restored authorized private evidence store | Private evidence unavailable | AIP-2B.4 reliability/privacy |
| Future fee sponsor unavailable | Source, wallet, and settlement truth continue | Sponsored fee path | Unsponsored eligible path may remain possible under later policy | Role or token-owner authorization | Sponsor recovery or another later-approved fee path | Sponsorship unavailable | AIP-2B.4 usability/reliability |
| Future LuKul integration disabled | LuKul and BumpBox remain independently operable | Future adapter intent and read-only status synchronization | Cross-system copy becomes stale or unavailable | Funds or private service facts | Each system's own authority after separate reconciliation | Integration disabled; core systems remain independent | Future integration quality review |

Conceptual queuing, where later permitted, preserves provenance and never
creates an authoritative or financial effect by itself. Queue technology,
retry intervals, backoff, and failover vendors are not selected here.

## 12. Cross-domain invariants

1. Private service truth and public settlement truth MUST remain separate.
2. A source correction MUST NOT rewrite finalized settlement.
3. Finalized settlement MUST NOT rewrite private source records automatically.
4. A delivery event MAY propose claim intent and MUST NOT release funds.
5. An adapter MAY propose claim intent and MUST NOT release funds.
6. Package Vault MUST NOT become authoritative for private service content.
7. A source platform MUST NOT become authoritative for funds.
8. A frontend, RPC provider, indexer, read model, application database, or
   webhook MUST NOT become authoritative for funds.
9. Raw token balance MUST NOT become controlled-liability truth.
10. Durable downstream effects MUST require finalized settlement and explicit
    reconciliation.
11. LuKul MUST remain independently operable and any future integration MUST
    remain non-authoritative for funds.
12. Unknown status MUST remain unknown until reconciled.
13. No architecture statement in this document implies program implementation.

## 13. Explicit non-responsibilities

Neither BumpBox nor Package Vault automatically judges service quality, proves
human identity, provides confidentiality for public-chain metadata, provides
legal escrow status, guarantees availability or resolver neutrality, or
eliminates wallet authorization. Package Vault does not store human-readable
private terms, identity, health data, evidence, or dispute narrative on-chain.
BumpBox does not implement a second settlement backend in the MVP and does not
make LuKul dependent on Solana or BumpBox.

## 14. Later-phase deferrals

- **AIP-2B.3 and ADR-0007:** detailed actor powers, trust controls, privilege
  overlap, escalation, address limitations, frontend/wallet controls, and the
  full authority matrix.
- **AIP-2B.4:** measurable security, privacy, correctness, reliability,
  usability, compatibility, and governance scenarios.
- **AIP-3:** exact agreement and claim states, transitions, instruction
  authority, signer requirements, deadlines, resolver timeout and liveness,
  cancellation, permissionless eligibility, and terminality.
- **AIP-4:** mint policy, token validation realization, vault and account
  structure, layouts and sizes, accounting equations, surplus recovery, rent,
  closure, financial pause mechanics, upgrade governance, and account/event
  versioning.
- **AIP-5:** commitment format and canonicalization, hash and nonce policy,
  adapter schemas, source/event identity, revision and idempotency contracts,
  detailed reconciliation, and privacy threat modeling.
- **AIP-6:** framework and toolchain, workspace topology, generated clients,
  database/indexer technology, RPC selection, signing architecture, and
  deployment architecture.
- **AIP-7:** operations, incident response, production/mainnet gates, final
  traceability, and implementation authorization.

### Quality traceability routing

The [quality-attribute scenario specification](quality-attribute-scenarios.md)
owns response measures and verification traceability for this inventory:

- authoritative-source consistency routes to `COR-QS-001` through
  `COR-QS-006` and `FIT-004` through `FIT-006`;
- financial-fact separation routes to `COR-QS-007` through `COR-QS-010`,
  `FIT-011`, and `FIT-032`;
- finality and reconciliation route to `COR-QS-003` through `COR-QS-005`,
  `REL-QS-002`, `REL-QS-004`, `REL-QS-008`, `FIT-028`, and `FIT-038`; and
- failure independence routes to `BUS-QS-001`, `REL-QS-001` through
  `REL-QS-010`, `FIT-015`, `FIT-017`, `FIT-021`, and `FIT-038`.

These links do not alter any `FACT-*`, `RESP-*`, or `CONFLICT-*` record,
authority assignment, lifecycle transfer, or status term.

## 15. AIP-2C review and acceptance criteria

AIP-2C may accept or amend this proposal only after confirming that:

- every material fact has exactly one lifecycle-specific authority;
- private service and public settlement truth remain independent;
- Package Vault is the sole proposed MVP settlement authority and no second
  backend implementation is implied;
- raw token balance, controlled liability, projection, and reconciliation
  status remain distinct facts;
- every derived system is non-authoritative for funds, rebuildable where
  applicable, and exposes freshness and reconciliation context;
- all required conflict and failure cases preserve unknown states rather than
  fabricate facts;
- durable downstream effects require finalized settlement plus explicit
  reconciliation;
- later-phase implementation questions remain unresolved; and
- ADR-0006 receives an explicit owner response rather than inferred acceptance.

## 16. Source basis and references

Accepted and proposed repository sources:

- [Product contract](../product/product-contract.md)
- [MVP and non-goals](../product/mvp-and-non-goals.md)
- [Terminology](../product/terminology.md)
- [Owner decision record](../product/owner-decision-record-2026-08-27.md)
- [ADR-0000](../decisions/ADR-0000-project-identity-and-positioning.md)
- [ADR-0021](../decisions/ADR-0021-reference-kernel-strategy.md)
- [ADR-0022](../decisions/ADR-0022-public-branding.md)
- [ADR-0023](../decisions/ADR-0023-public-license.md)
- [System context](system-context.md)
- [Stakeholders and concerns](stakeholders-and-concerns.md)
- [AIP-2 entry gate](aip-2-entry-gate.md)
- [Proposed on-chain/off-chain boundary](onchain-offchain-boundary.md)
- [Proposed trust model](trust-model.md)
- [Proposed authority matrix](authority-matrix.md)
- [Proposed ADR-0006](../decisions/ADR-0006-protocol-and-backend-boundary.md)
- [Proposed ADR-0007](../decisions/ADR-0007-role-separation.md)

Official source facts use the bounded source registry from AIP-2B.2A:

- EXT-002, [Transactions](https://solana.com/docs/core/transactions), Solana Foundation.
- EXT-006, [Token accounts](https://solana.com/docs/tokens/basics/create-token-account), Solana Foundation.
- EXT-008, [RPC and commitment](https://solana.com/docs/rpc), Solana Foundation.
- EXT-009, [sendTransaction](https://solana.com/docs/rpc/http/sendtransaction), Solana Foundation.
- EXT-010, [getSignatureStatuses](https://solana.com/docs/rpc/http/getsignaturestatuses), Solana Foundation.
- EXT-011, [getAccountInfo](https://solana.com/docs/rpc/http/getaccountinfo), Solana Foundation.
- EXT-013, [logsSubscribe](https://solana.com/docs/rpc/websocket/logssubscribe), Solana Foundation.
- EXT-014, [Programs](https://solana.com/docs/core/programs), Solana Foundation.
- EXT-017, [Wallet Standard at `4b6a165dc8fdedc28a59af05a72a0f91cefffc0d`](https://github.com/anza-xyz/wallet-standard/tree/4b6a165dc8fdedc28a59af05a72a0f91cefffc0d), Anza.

These platform sources support only their stated external facts. They do not
establish an implemented BumpBox control. No external source was re-accessed
during AIP-2B.2B.
