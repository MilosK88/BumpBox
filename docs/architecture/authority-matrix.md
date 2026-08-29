Artifact class: Architecture specification
Status: Proposed
Owner acceptance: Pending AIP-2C
Delivery horizon: MVP architecture
Assurance: Prototype only; security unreviewed; legally unreviewed; production blocked
Implementation authority: None
Last updated: 2026-08-29

> Uppercase normative terms describe the proposed AIP-2 architecture.
> They become accepted architecture only after explicit owner review in
> AIP-2C.

# BumpBox Authority Matrix

## 1. Purpose and status

This proposed specification defines context-level logical roles, protected
actions, allowed and prohibited capabilities, unresolved ownership, financial
discretion, role overlap, and authority lifecycle. If accepted in AIP-2C, it
will be authoritative for those subjects. It does not accept ADR-0006 or
ADR-0007 and grants no implementation authority.

It is not authoritative for exact instruction signers or accounts, account
constraints, state guards, PDA authorities, deadlines, resolver-timeout
outcome, token CPI mechanics, accounting formulas, pause implementation,
upgrade custody, or a multisig/timelock product. Those mechanisms remain later
decisions.

## 2. Authority vocabulary and matrix rules

The trust terms in the [trust model](trust-model.md) apply. A matrix cell
classifies capability **by virtue of the named logical role**. One actor may
hold multiple roles only where the overlap analysis permits it; combining roles
does not erase either role's prohibitions. A role is not automatically one
address, key, wallet, controller, human, custodian, multisig, or beneficial
owner.

The matrix uses only:

- `allowed` — accepted requirement or accepted owner decision already supports
  the context-level capability;
- `prohibited` — architecture expressly denies the capability to the role;
- `future` — expressly outside the MVP and owned by a later authorized phase;
- `not_applicable` — no meaningful relationship, and no security-relevant
  denial is hidden;
- `unresolved_for_AIP_3` — depends on exact state, signer, account, timing,
  eligibility, cancellation, timeout, or terminality;
- `unresolved_for_AIP_4` — depends on custody, accounting, lifecycle, pause,
  administrator, surplus, or upgrade governance; and
- `unresolved_for_later_governance` — depends on AIP-5/6/7, private access,
  deployment, operational custody, or production governance.

Every cell is complete. `allowed` does not mean implemented. `future` and
unresolved values do not authorize work. Exact program enforcement remains
AIP-3, and exact upgrade governance remains ADR-0017/AIP-4 or later.

## 3. Logical-role inventory

The record heading supplies Role ID and Role name.

### ROLE-001 — Client

- **Purpose:** Review and fund an agreement and exercise accepted client rights.
- **Assets controlled:** Client signing key; supplied controlled principal; client-bound refund destination.
- **Accepted capabilities:** Fund an accepted proposal; approve, reject, or challenge under the accepted product modes.
- **Proposed capabilities:** Request eligible refund/expiry and other later state-bounded client actions.
- **Explicitly prohibited capabilities:** Provider role at the same address; arbitrary payout/refund redirection; resolver, administrator, or upgrade power by implication.
- **Unresolved capabilities:** Exact cancellation, timeout, closing, signer, state, and recovery rules.
- **May overlap with:** Claim submitter remains unresolved; permissionless caller or fee payer may be an additional role.
- **Must not overlap with:** Provider and resolver at address level.
- **Address or public-key representation:** Agreement client address under later state design.
- **Key-controller limitation:** A valid client signature does not prove a particular human or comprehension.
- **Beneficial-owner limitation:** Address inequality does not prove independence from other roles.
- **Custodial-control limitation:** A custodian may sign or censor for multiple nominal addresses.
- **Compromise impact:** Can exercise client-permitted actions; cannot gain other role powers.
- **Availability impact:** Key/wallet loss may block client-specific responses or exits.
- **Privacy impact:** Address, amounts, timing, and relationships are linkable.
- **Establishment status:** Accepted logical role; exact on-chain establishment deferred.
- **Rotation and revocation status:** Unresolved.
- **Later owning phase or ADR:** ADR-0007, AIP-3, AIP-4, AIP-6, and AIP-7.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ROLE-002 — Provider

- **Purpose:** Create a proposal and become eligible for bounded payout after valid settlement.
- **Assets controlled:** Provider signing key; proposed agreement terms; fixed provider payout destination under later rules.
- **Accepted capabilities:** Create an agreement proposal and optionally also hold the claim-submitter role.
- **Proposed capabilities:** Exercise later-defined provider actions that do not self-approve or self-resolve.
- **Explicitly prohibited capabilities:** Client role at the same address; self-approval of bilateral claim; challenged-claim resolution; unearned principal withdrawal.
- **Unresolved capabilities:** Cancellation, closing, claim submission when separately configured, and rotation.
- **May overlap with:** Claim submitter is accepted; permissionless caller or fee payer may be additional roles.
- **Must not overlap with:** Client and resolver at address level.
- **Address or public-key representation:** Agreement provider address.
- **Key-controller limitation:** Signature proves key authorization only.
- **Beneficial-owner limitation:** Distinct client/provider addresses do not prove distinct real-world owners.
- **Custodial-control limitation:** One custodian may control both otherwise distinct addresses.
- **Compromise impact:** False proposals or provider-permitted actions; no self-approval or resolution.
- **Availability impact:** Loss may block proposals and provider-specific actions.
- **Privacy impact:** Payout, timing, and repeat-service relationships are public/linkable.
- **Establishment status:** Accepted logical role; exact state deferred.
- **Rotation and revocation status:** Unresolved.
- **Later owning phase or ADR:** ADR-0007, AIP-3, AIP-4, and AIP-7.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ROLE-003 — Claim submitter

- **Purpose:** Propose or cancel eligible sanitized claim intent.
- **Assets controlled:** Claim-submitter signing key and sanitized intent; no principal entitlement by virtue of the role.
- **Accepted capabilities:** If distinct, propose and cancel eligible claims only.
- **Proposed capabilities:** None beyond later exact eligibility and cancellation enforcement.
- **Explicitly prohibited capabilities:** Approve, reject, challenge, finalize early, resolve, release, redirect, administer, or receive authority solely from submitter status.
- **Unresolved capabilities:** Exact eligibility, cancellation state, establishment, and rotation.
- **May overlap with:** Provider is accepted; client remains unresolved.
- **Must not overlap with:** Resolver at address level.
- **Address or public-key representation:** Agreement-configured claim-submitter address if distinct.
- **Key-controller limitation:** Signature does not prove source-event truth.
- **Beneficial-owner limitation:** Provider/submitter overlap may also exist through common control when addresses differ.
- **Custodial-control limitation:** Custodian control can combine submitter with other roles.
- **Compromise impact:** False/canceled intent and denial; cannot release or redirect funds.
- **Availability impact:** Loss may stop new intent; rotation is unresolved.
- **Privacy impact:** Claim timing/address is public and can link to source activity.
- **Establishment status:** Accepted role premise; exact configuration deferred.
- **Rotation and revocation status:** Unresolved.
- **Later owning phase or ADR:** ADR-0007, AIP-3, AIP-5, and AIP-7.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ROLE-004 — Resolver

- **Purpose:** Decide a challenged claim within a later-defined bounded outcome.
- **Assets controlled:** Resolver signing key and bounded decision; possible private evidence access under later policy.
- **Accepted capabilities:** Only later-specified challenged-claim authority.
- **Proposed capabilities:** Select one binary claim-bounded result with no amount/destination discretion.
- **Explicitly prohibited capabilities:** Party, submitter, or administrator overlap at address level; arbitrary amount, destination, terms, or ordinary administration.
- **Unresolved capabilities:** Exact result, evidence access, selection, replacement, timeout, loss, and recovery.
- **May overlap with:** No accepted protected-role overlap.
- **Must not overlap with:** Client, provider, claim submitter, and protocol administrator at address level.
- **Address or public-key representation:** Agreement-specific resolver address.
- **Key-controller limitation:** A signature does not prove neutral or correct judgment.
- **Beneficial-owner limitation:** Address separation cannot prove independence or non-collusion.
- **Custodial-control limitation:** One custodian may control resolver and party addresses despite inequality.
- **Compromise impact:** Wrong bounded outcome, evidence misuse, or liveness denial; no arbitrary value choice.
- **Availability impact:** Disappearance can trap claims until timeout behavior is accepted.
- **Privacy impact:** Resolution activity and possible evidence access are sensitive/linkable.
- **Establishment status:** Accepted dedicated role; exact lifecycle deferred.
- **Rotation and revocation status:** Agreement-specific replacement is not assumed.
- **Later owning phase or ADR:** ADR-0005, ADR-0007, ADR-0010, AIP-3, AIP-5, and AIP-7.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ROLE-005 — Protocol administrator

- **Purpose:** Potential future bounded configuration and safety administration.
- **Assets controlled:** Future configuration/administrative authority; no principal entitlement.
- **Accepted capabilities:** No substantive operational power is accepted yet beyond a distinct modelled role.
- **Proposed capabilities:** Least-privilege future defaults, safety controls, and two-step rotation initiation.
- **Explicitly prohibited capabilities:** Principal withdrawal, payout/refund redirection, resolver power, or upgrade power by implication.
- **Unresolved capabilities:** Existence, pause/default scope, rotation, recovery, and effect on existing agreements.
- **May overlap with:** Upgrade authority and other operational roles remain unresolved.
- **Must not overlap with:** Resolver at address level.
- **Address or public-key representation:** Future public administrator address.
- **Key-controller limitation:** Signature proves control of the configured key only.
- **Beneficial-owner limitation:** Different resolver/admin addresses do not prove independent owners.
- **Custodial-control limitation:** Shared custodian may defeat practical separation.
- **Compromise impact:** Denial or future-policy abuse within later powers; never direct principal seizure.
- **Availability impact:** Lost key may block administration/recovery.
- **Privacy impact:** Public authority/changes can reveal governance relations.
- **Establishment status:** Proposed logical role; no active powers.
- **Rotation and revocation status:** Two-step recommendation only; exact mechanism deferred.
- **Later owning phase or ADR:** ADR-0007, ADR-0011, AIP-4, and AIP-7.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ROLE-006 — Pending protocol administrator

- **Purpose:** Candidate recipient in a recommended two-step administrator rotation.
- **Assets controlled:** Pending designation only.
- **Accepted capabilities:** None.
- **Proposed capabilities:** Accept a later-defined rotation after independent proof of control.
- **Explicitly prohibited capabilities:** Any active administrator, financial, resolver, or upgrade power before activation.
- **Unresolved capabilities:** Establishment, expiry/cancellation, acceptance, and failure recovery.
- **May overlap with:** Controller overlap remains unresolved; no active-role inference.
- **Must not overlap with:** No new mandatory inequality is proposed.
- **Address or public-key representation:** Future pending-administrator address.
- **Key-controller limitation:** Pending address proof does not prove intended real-world recipient.
- **Beneficial-owner limitation:** Beneficial ownership remains unknown.
- **Custodial-control limitation:** Same custodian may control current and pending keys.
- **Compromise impact:** Can at most affect later acceptance if rules permit; no current power.
- **Availability impact:** Loss may stall rotation.
- **Privacy impact:** Public pending designation exposes governance intent.
- **Establishment status:** Recommended concept only.
- **Rotation and revocation status:** Exact lifecycle deferred to AIP-4.
- **Later owning phase or ADR:** AIP-4 and AIP-7.
- **Evidence classification:** RECOMMENDATION.

### ROLE-007 — Upgrade authority

- **Purpose:** Potentially replace executable program logic if authority is retained.
- **Assets controlled:** Upgrade control, executable logic, and therefore indirect control over all financial rules.
- **Accepted capabilities:** None; retention itself is undecided.
- **Proposed capabilities:** Represent separately as potential total logic-replacement authority.
- **Explicitly prohibited capabilities:** Ordinary agreement action or principal permission by virtue of this role; no implication from administrator status.
- **Unresolved capabilities:** Retain/revoke, controller arrangement, rotation, recovery, multisig/timelock, and immutability.
- **May overlap with:** Administrator, resolver, parties, project owner, and deployment operator all remain unresolved.
- **Must not overlap with:** No additional address inequality is accepted here.
- **Address or public-key representation:** Loader-recognized public authority if retained.
- **Key-controller limitation:** Public authority does not reveal controller/quorum.
- **Beneficial-owner limitation:** Separate address does not prove separate owner.
- **Custodial-control limitation:** Custodian or shared multisig signers can combine roles.
- **Compromise impact:** Potential replacement of every financial and authorization rule.
- **Availability impact:** Loss may prevent fixes; recovery MUST NOT be assumed.
- **Privacy impact:** Authority address is public; operational custody may be sensitive.
- **Establishment status:** Future critical role; governance undecided.
- **Rotation and revocation status:** ADR-0017/AIP-4.
- **Later owning phase or ADR:** ADR-0007, ADR-0017, AIP-4, AIP-6, and AIP-7.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ROLE-008 — Deployment operator

- **Purpose:** Publish and verify future executable artifacts under separate authorization.
- **Assets controlled:** Deployment workflow and program/version evidence; no ordinary principal authority.
- **Accepted capabilities:** None; no deployment is authorized.
- **Proposed capabilities:** Deploy reviewed initial logic or execute an authorized upgrade path.
- **Explicitly prohibited capabilities:** Ordinary agreement, settlement, resolver, or administrative action by virtue of deployment role.
- **Unresolved capabilities:** Release approvals, identity, loader procedure, provenance, rollback, and custody.
- **May overlap with:** Frontend and upgrade roles remain unresolved.
- **Must not overlap with:** No mandatory address inequality selected.
- **Address or public-key representation:** Operational identity/address later.
- **Key-controller limitation:** Deployment ability may depend on separate upgrade authority.
- **Beneficial-owner limitation:** Operator identity does not prove release independence.
- **Custodial-control limitation:** Shared infrastructure may combine deployment and upgrade control.
- **Compromise impact:** Denial or artifact substitution; logic replacement only with authorization path.
- **Availability impact:** Outage blocks release, not existing settlement.
- **Privacy impact:** Release metadata public; secrets operationally sensitive.
- **Establishment status:** Future operational role.
- **Rotation and revocation status:** AIP-6/AIP-7.
- **Later owning phase or ADR:** AIP-6 and AIP-7.
- **Evidence classification:** INFERENCE.

### ROLE-009 — Permissionless finalizer

- **Purpose:** Submit an already eligible deterministic optimistic finalization.
- **Assets controlled:** Fee/submission capability only.
- **Accepted capabilities:** Submit eligible finalization as any caller.
- **Proposed capabilities:** None beyond deterministic submission.
- **Explicitly prohibited capabilities:** Choose result, amount, destination, policy, or eligibility.
- **Unresolved capabilities:** Exact eligibility/state/timing and transaction accounts.
- **May overlap with:** Any actor may additionally act as this caller role.
- **Must not overlap with:** No address separation required.
- **Address or public-key representation:** Transaction caller/fee payer; no persistent authority implied.
- **Key-controller limitation:** Caller signature supplies submission, not outcome discretion.
- **Beneficial-owner limitation:** Identity is irrelevant to deterministic eligibility.
- **Custodial-control limitation:** Custody affects submission availability only.
- **Compromise impact:** Spam/censorship cost; no outcome discretion.
- **Availability impact:** Any eligible caller may improve liveness, but execution is not automatic.
- **Privacy impact:** Caller/timing add public metadata.
- **Establishment status:** Accepted product-level capability; exact implementation deferred.
- **Rotation and revocation status:** Not applicable to a permissionless role.
- **Later owning phase or ADR:** AIP-3, AIP-6, and AIP-7.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ROLE-010 — Permissionless timeout caller

- **Purpose:** Potentially submit a later-defined eligible resolver-timeout action.
- **Assets controlled:** Submission/fee only.
- **Accepted capabilities:** None because timeout result and eligibility are unresolved.
- **Proposed capabilities:** Deterministic timeout submission with no outcome discretion.
- **Explicitly prohibited capabilities:** Choose timeout result, amount, destination, policy, or eligibility.
- **Unresolved capabilities:** Exact deadline, eligible action, result, accounts, and signers.
- **May overlap with:** Any actor may later be a caller if rules permit.
- **Must not overlap with:** No address separation required.
- **Address or public-key representation:** Transaction caller only.
- **Key-controller limitation:** Signature proves submission, not eligibility.
- **Beneficial-owner limitation:** Caller identity should not change deterministic result.
- **Custodial-control limitation:** Custody can censor a caller but not grant outcome authority.
- **Compromise impact:** Spam only if program guards are correct.
- **Availability impact:** May improve liveness after later rule acceptance.
- **Privacy impact:** Caller and timeout timing are public.
- **Establishment status:** Proposed role; behavior unresolved.
- **Rotation and revocation status:** Not applicable.
- **Later owning phase or ADR:** ADR-0010 and AIP-3.
- **Evidence classification:** UNKNOWN.

### ROLE-011 — Permissionless close caller

- **Purpose:** Potentially submit deterministic terminal closure.
- **Assets controlled:** Submission/fee only.
- **Accepted capabilities:** None; closure rules are deferred.
- **Proposed capabilities:** Submit only a later-defined eligible close.
- **Explicitly prohibited capabilities:** Create terminality, redirect balances/rent, or choose financial result.
- **Unresolved capabilities:** Terminal states, closure eligibility, destinations, and accounts.
- **May overlap with:** Any actor may later be a caller.
- **Must not overlap with:** No address separation required.
- **Address or public-key representation:** Transaction caller only.
- **Key-controller limitation:** Caller signature does not establish terminality.
- **Beneficial-owner limitation:** Identity should not affect deterministic eligibility.
- **Custodial-control limitation:** Custody affects liveness only.
- **Compromise impact:** Spam or premature attempts; no success if guards are correct.
- **Availability impact:** May improve cleanup liveness.
- **Privacy impact:** Public close timing/caller metadata.
- **Establishment status:** Proposed role; exact closure deferred.
- **Rotation and revocation status:** Not applicable.
- **Later owning phase or ADR:** AIP-3 and AIP-4.
- **Evidence classification:** UNKNOWN.

### ROLE-012 — Source-platform operator

- **Purpose:** Create/correct private service facts and keep source workflow independent.
- **Assets controlled:** Private records, terms, delivery events, identities, evidence, and source credentials.
- **Accepted capabilities:** Create and correct private source facts.
- **Proposed capabilities:** Emit sanitized future source intent under a separate phase.
- **Explicitly prohibited capabilities:** Direct fund release, settlement authority, public private-data dump, or required MVP/LuKul dependency.
- **Unresolved capabilities:** Future access, event, revision, retention, and adapter policy.
- **May overlap with:** Adapter operator is proposed allowed; common-control risk remains visible.
- **Must not overlap with:** No address-level rule; financial authority remains prohibited.
- **Address or public-key representation:** Usually off-chain operational identity; no chain role implied.
- **Key-controller limitation:** Source credentials are not product signers.
- **Beneficial-owner limitation:** Source ownership does not confer party/financial authority.
- **Custodial-control limitation:** Shared operator may weaken source/adapter checks.
- **Compromise impact:** Falsify/leak service truth or availability; cannot directly mutate settlement.
- **Availability impact:** Source outage blocks source facts but not finalized settlement.
- **Privacy impact:** Critical private-domain authority.
- **Establishment status:** Accepted external role.
- **Rotation and revocation status:** Source policy/AIP-5.
- **Later owning phase or ADR:** AIP-5 and AIP-7.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ROLE-013 — Adapter operator

- **Purpose:** Operate a synthetic or future sanitized intent boundary.
- **Assets controlled:** Adapter processing, credentials, revision/idempotency state, and sanitized payloads.
- **Accepted capabilities:** Synthetic adapter may emit generated sanitized intent.
- **Proposed capabilities:** Authenticate/minimize/reconcile a future source interface.
- **Explicitly prohibited capabilities:** Fund release, settlement authority, source-truth authority, private dump, or LuKul access now.
- **Unresolved capabilities:** Schema, IDs, revisions, idempotency, retries, and submission policy.
- **May overlap with:** Source operator is proposed allowed; operational risk remains.
- **Must not overlap with:** No financial role by implication.
- **Address or public-key representation:** Off-chain operator/service identity later.
- **Key-controller limitation:** Adapter credentials do not authorize settlement.
- **Beneficial-owner limitation:** Common operator control must not be described as independence.
- **Custodial-control limitation:** Shared infrastructure can combine source/adapter availability.
- **Compromise impact:** Drop/reorder/duplicate/alter intent or leak data; no direct release.
- **Availability impact:** Affects intent only; source/settlement remain independent.
- **Privacy impact:** High at minimization boundary.
- **Establishment status:** Synthetic role conceptual; real integration future.
- **Rotation and revocation status:** AIP-5.
- **Later owning phase or ADR:** AIP-5, ADR-0015, and AIP-7.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ROLE-014 — Frontend operator

- **Purpose:** Present intent/status and coordinate wallet requests.
- **Assets controlled:** Web origin, presentation, dependencies, and telemetry.
- **Accepted capabilities:** Present/coordinate only; no implementation exists.
- **Proposed capabilities:** Display qualified status and reviewable transactions.
- **Explicitly prohibited capabilities:** Independent signing, fund authority, settlement truth, private source truth, or wallet-secret storage.
- **Unresolved capabilities:** Origin, preview, dependencies, hosting, and incident controls.
- **May overlap with:** Deployment operator remains unresolved.
- **Must not overlap with:** No address inequality selected; financial authority prohibited.
- **Address or public-key representation:** Operational origin identity, not a settlement role.
- **Key-controller limitation:** Operator cannot sign without controlled user/deployment keys.
- **Beneficial-owner limitation:** Operator ownership does not confer party authority.
- **Custodial-control limitation:** Embedded/custodial wallet coupling remains future risk.
- **Compromise impact:** Mislead users, censor, or leak public/sanitized data.
- **Availability impact:** Outage removes one interface, not authoritative state.
- **Privacy impact:** Can aggregate public linkability and telemetry.
- **Establishment status:** Candidate MVP container; not implemented.
- **Rotation and revocation status:** AIP-6/AIP-7.
- **Later owning phase or ADR:** ADR-0018, AIP-6, and AIP-7.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ROLE-015 — Wallet provider or custodian

- **Purpose:** Present signing and control/custody keys under its own model.
- **Assets controlled:** Potential party/admin/resolver/upgrade keys, wallet software, and signing UX.
- **Accepted capabilities:** Produce/refuse signatures for keys it controls.
- **Proposed capabilities:** Support transparent, role-bounded signing and recovery disclosures.
- **Explicitly prohibited capabilities:** Settlement-policy authority, private service authority, or product permission solely from custody.
- **Unresolved capabilities:** Wallet model, custody, recovery, preview, origin, and support.
- **May overlap with:** Practical control of multiple addresses is possible and risky.
- **Must not overlap with:** No enforceable real-world inequality is claimed.
- **Address or public-key representation:** Controller behind one or more public addresses.
- **Key-controller limitation:** This role is itself the control boundary; signature still does not prove user identity/comprehension.
- **Beneficial-owner limitation:** Custodian may act for a different beneficial owner.
- **Custodial-control limitation:** Can combine nominally separated roles and censor/recover them.
- **Compromise impact:** All permitted actions of controlled keys, possibly including upgrade.
- **Availability impact:** Outage/loss can block every controlled role.
- **Privacy impact:** High correlation across addresses and transactions.
- **Establishment status:** External conceptual role; provider unselected.
- **Rotation and revocation status:** AIP-6/AIP-7.
- **Later owning phase or ADR:** ADR-0018, AIP-6, and AIP-7.
- **Evidence classification:** EXTERNAL_SOURCE_FACT.

### ROLE-016 — Transaction fee payer or sponsor

- **Purpose:** Pay transaction fees without replacing product/token authorization.
- **Assets controlled:** Fee balance and sponsorship availability/policy.
- **Accepted capabilities:** A fee payer funds the network fee; no sponsor is selected.
- **Proposed capabilities:** Future sponsorship as a separable fee boundary.
- **Explicitly prohibited capabilities:** Replace required signatures, token authority, amount, destination, eligibility, or policy.
- **Unresolved capabilities:** Sponsor policy, abuse controls, alternate payer, and operations.
- **May overlap with:** Transaction submitter is proposed allowed.
- **Must not overlap with:** No address inequality required.
- **Address or public-key representation:** Transaction fee-payer address.
- **Key-controller limitation:** Fee signature/authorization grants only the fee role.
- **Beneficial-owner limitation:** Sponsor identity need not equal product party.
- **Custodial-control limitation:** Sponsor/custodian can censor or correlate users.
- **Compromise impact:** Fee loss/censorship; no token/product authority.
- **Availability impact:** May delay submission; alternate payer remains later.
- **Privacy impact:** Public linkage between sponsor and transaction.
- **Establishment status:** Fee payer conceptual; sponsorship stretch/future.
- **Rotation and revocation status:** Operational and transaction-specific.
- **Later owning phase or ADR:** ADR-0019, AIP-6, and AIP-7.
- **Evidence classification:** EXTERNAL_SOURCE_FACT.

### ROLE-017 — RPC provider

- **Purpose:** Submit transactions and expose public observations.
- **Assets controlled:** Endpoint availability, acknowledgements, responses, credentials, and logs.
- **Accepted capabilities:** Observe/relay only.
- **Proposed capabilities:** Support qualified observation consumed by reconciliation.
- **Explicitly prohibited capabilities:** Fund authority, settlement truth, finality invention, or application success from acknowledgement.
- **Unresolved capabilities:** Provider selection, diversity, retention, monitoring, and incident response.
- **May overlap with:** Infrastructure roles remain operationally unresolved.
- **Must not overlap with:** No address inequality; financial authority prohibited.
- **Address or public-key representation:** Service endpoint/identity, not product role.
- **Key-controller limitation:** Provider credentials are not product signers.
- **Beneficial-owner limitation:** Provider ownership may create correlated infrastructure control.
- **Custodial-control limitation:** Provider may also operate wallet/indexer services; overlap must be disclosed later.
- **Compromise impact:** Mislead, censor, lag, or expose query metadata; no finalized-state rewrite.
- **Availability impact:** Submission/observation through provider stops.
- **Privacy impact:** Query/transaction correlation and logs.
- **Establishment status:** External dependency; provider unselected.
- **Rotation and revocation status:** AIP-6/AIP-7.
- **Later owning phase or ADR:** ADR-0016, AIP-6, and AIP-7.
- **Evidence classification:** EXTERNAL_SOURCE_FACT.

### ROLE-018 — Indexer operator

- **Purpose:** Ingest public chain state into a rebuildable projection.
- **Assets controlled:** Indexed projection, cursors, ingestion credentials, and freshness metadata.
- **Accepted capabilities:** None as implemented; proposed AIP-2 context permits indexing its own projection.
- **Proposed capabilities:** Index supported finalized public state and expose provenance/freshness.
- **Explicitly prohibited capabilities:** Fund movement, settlement override, private truth, or fabricated missing state.
- **Unresolved capabilities:** Technology, replay, provider inputs, retention, and rebuild.
- **May overlap with:** Reconciliation operator remains unresolved.
- **Must not overlap with:** No address inequality; financial authority prohibited.
- **Address or public-key representation:** Off-chain operational identity.
- **Key-controller limitation:** Service credentials grant projection operations only.
- **Beneficial-owner limitation:** Operator ownership may overlap with RPC/frontend.
- **Custodial-control limitation:** Shared infrastructure can suppress independent detection.
- **Compromise impact:** Misleading/stale projection and censorship; no settlement mutation.
- **Availability impact:** Search/status lags; chain settlement continues.
- **Privacy impact:** Public-data aggregation increases linkability.
- **Establishment status:** Proposed container; not implemented.
- **Rotation and revocation status:** AIP-6/AIP-7.
- **Later owning phase or ADR:** ADR-0016, AIP-6, and AIP-7.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ROLE-019 — Reconciliation operator

- **Purpose:** Compare derived projection with finalized authoritative state.
- **Assets controlled:** Reconciliation result, alerts, and comparison process.
- **Accepted capabilities:** None as implemented.
- **Proposed capabilities:** Mark only its own projection reconciled/unreconciled.
- **Explicitly prohibited capabilities:** Mutate settlement, fabricate missing state, override source truth, or move funds.
- **Unresolved capabilities:** Algorithm, independence, inputs, retention, and operations.
- **May overlap with:** Indexer operator remains unresolved.
- **Must not overlap with:** No address inequality; financial authority prohibited.
- **Address or public-key representation:** Off-chain operational identity.
- **Key-controller limitation:** Reconciliation credentials cannot sign settlement.
- **Beneficial-owner limitation:** Same owner as indexer may weaken detective independence.
- **Custodial-control limitation:** Common infrastructure can suppress divergence.
- **Compromise impact:** False reconciled status or alert suppression; no chain mutation.
- **Availability impact:** Durable off-chain effects must wait or remain unreconciled.
- **Privacy impact:** Sanitized public-derived alerts only.
- **Establishment status:** Proposed function; not implemented.
- **Rotation and revocation status:** AIP-6/AIP-7.
- **Later owning phase or ADR:** ADR-0016, AIP-6, and AIP-7.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ROLE-020 — Private evidence-store operator

- **Purpose:** Hold and disclose private evidence under later scoped policy.
- **Assets controlled:** Private terms, evidence, nonces, access records, and store credentials.
- **Accepted capabilities:** Manage private records within source policy; no settlement power.
- **Proposed capabilities:** Claim/party/purpose-bounded reads/writes and access audit.
- **Explicitly prohibited capabilities:** Fund release, public private-data publication, or financial/source truth by implication.
- **Unresolved capabilities:** Access, retention, deletion, encryption, incident response, and resolver disclosure.
- **May overlap with:** Source operator may overlap operationally; exact policy unresolved.
- **Must not overlap with:** No address inequality; financial authority prohibited.
- **Address or public-key representation:** Private operational identity; no public settlement role.
- **Key-controller limitation:** Store credentials grant data access only.
- **Beneficial-owner limitation:** Operator ownership does not make evidence correct.
- **Custodial-control limitation:** Shared operator may combine source/evidence access.
- **Compromise impact:** Critical disclosure/tampering/withholding; no chain mutation.
- **Availability impact:** Evidence unavailable; settlement must preserve later-defined behavior without fabrication.
- **Privacy impact:** Critical.
- **Establishment status:** Conceptual private role; policy unresolved.
- **Rotation and revocation status:** AIP-5/AIP-7.
- **Later owning phase or ADR:** AIP-5 and AIP-7.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ROLE-021 — Project owner

- **Purpose:** Accept/reject/amend/defer repository architecture decisions and authorize bounded phases.
- **Assets controlled:** Decision status, repository direction, phase authorization, and risk acceptance.
- **Accepted capabilities:** Approve governed AIP/ADR decisions explicitly.
- **Proposed capabilities:** Review AIP-2C gates; no response is recorded here.
- **Explicitly prohibited capabilities:** Chain fund movement or operational role power by documentation approval alone.
- **Unresolved capabilities:** Production/release governance and any separate operational role assignment.
- **May overlap with:** Upgrade authority remains unresolved and must be explicit if proposed.
- **Must not overlap with:** No address inequality; domains must remain distinct.
- **Address or public-key representation:** Repository/GitHub identity, not a settlement address by virtue of role.
- **Key-controller limitation:** Repository credentials do not prove chain-key control and vice versa.
- **Beneficial-owner limitation:** Project ownership does not imply party/resolver neutrality.
- **Custodial-control limitation:** Repository and operational custody may share a human; this must not be hidden.
- **Compromise impact:** Silent decision/status drift or unauthorized release governance; no direct chain authority.
- **Availability impact:** Pending gate remains pending.
- **Privacy impact:** Risk of accidental private-data publication.
- **Establishment status:** Accepted governance role.
- **Rotation and revocation status:** Repository governance; outside this architecture decision.
- **Later owning phase or ADR:** AIP-2C, repository governance, and AIP-7.
- **Evidence classification:** ACCEPTED_DECISION.

### ROLE-022 — Security reviewer

- **Purpose:** Review threats, controls, evidence, and residual security risk.
- **Assets controlled:** Review scope/findings only.
- **Accepted capabilities:** Review and recommend.
- **Proposed capabilities:** Validate later threat scenarios and implementation evidence.
- **Explicitly prohibited capabilities:** Decision acceptance, financial authority, deployment authority, or audit claim by virtue of review.
- **Unresolved capabilities:** Reviewer independence/qualification and production gate.
- **May overlap with:** Other roles only with disclosed conflict; no automatic authority.
- **Must not overlap with:** No mandatory address rule.
- **Address or public-key representation:** Human/social review identity.
- **Key-controller limitation:** Reviewer signature/approval is evidence only under later process.
- **Beneficial-owner limitation:** Independence must be assessed, not inferred.
- **Custodial-control limitation:** Not applicable to review authority unless operational keys are separately held.
- **Compromise impact:** Misleading review or omitted findings; no direct fund action.
- **Availability impact:** Security assurance/production remains blocked.
- **Privacy impact:** Review access must exclude unnecessary private data.
- **Establishment status:** Stakeholder role; no security review completed.
- **Rotation and revocation status:** Later review governance.
- **Later owning phase or ADR:** AIP-2B.4 and AIP-7.
- **Evidence classification:** REPOSITORY_GOVERNANCE.

### ROLE-023 — Privacy reviewer

- **Purpose:** Review data classifications, disclosure surfaces, linkability, and privacy controls.
- **Assets controlled:** Privacy findings and review evidence only.
- **Accepted capabilities:** Review and recommend.
- **Proposed capabilities:** Validate later privacy scenarios and AIP-5 controls.
- **Explicitly prohibited capabilities:** Decision acceptance, financial authority, data access beyond scope, or confidentiality claim by virtue of review.
- **Unresolved capabilities:** Independence/qualification and production gate.
- **May overlap with:** Other roles only with disclosed conflict.
- **Must not overlap with:** No mandatory address rule.
- **Address or public-key representation:** Human/social review identity.
- **Key-controller limitation:** Review identity is not a product signer.
- **Beneficial-owner limitation:** Independence is not inferred.
- **Custodial-control limitation:** Not applicable unless another operational role is separately held.
- **Compromise impact:** Misclassification or suppressed privacy risk; no chain mutation.
- **Availability impact:** Privacy assurance/production remains blocked.
- **Privacy impact:** Review itself must minimize sensitive evidence.
- **Establishment status:** Stakeholder role; no privacy review completed.
- **Rotation and revocation status:** Later review governance.
- **Later owning phase or ADR:** AIP-2B.4, AIP-5, and AIP-7.
- **Evidence classification:** REPOSITORY_GOVERNANCE.

### ROLE-024 — Future settlement-backend integrator

- **Purpose:** Evaluate and migrate to a future conforming backend under explicit owner authorization.
- **Assets controlled:** Integration/migration evidence and tooling; no current settlement authority.
- **Accepted capabilities:** None in the MVP.
- **Proposed capabilities:** Future conformance evaluation and explicit authority transfer/migration.
- **Explicitly prohibited capabilities:** Second MVP backend, silent switch, copied implementation, dual authority, or off-chain financial enforcement.
- **Unresolved capabilities:** Backend selection, interface, conformance, migration, licensing, deployment, and operations.
- **May overlap with:** Deployment/operator roles remain future governance.
- **Must not overlap with:** No mandatory address rule; financial authority absent until explicit migration.
- **Address or public-key representation:** Future operational/backend identities.
- **Key-controller limitation:** Integration credentials do not grant current Package Vault authority.
- **Beneficial-owner limitation:** Backend/controller independence must be evidenced later.
- **Custodial-control limitation:** Shared custody may create migration concentration.
- **Compromise impact:** Semantic distortion, migration error, or denial; no current authority.
- **Availability impact:** Future migration/service availability risk.
- **Privacy impact:** Must exclude private source/evidence data.
- **Establishment status:** Future only.
- **Rotation and revocation status:** Future migration/deployment governance.
- **Later owning phase or ADR:** ADR-0021 reassessment, AIP-4, AIP-6, and AIP-7.
- **Evidence classification:** RECOMMENDATION.

## 4. Protected-action inventory

The record heading supplies Action ID and Action name. “Allowed” below is
context-level evidence only; exact executable permission remains deferred where
stated.

### ACTION-001 — Create agreement proposal

- **Domain:** Product policy and prospective settlement setup.
- **Financial effect:** none.
- **Policy effect:** Proposes fixed-unit agreement terms; no accepted state yet.
- **Private-data effect:** Must exclude private service content.
- **Logic-replacement effect:** none.
- **Candidate actors:** Provider.
- **Accepted permission:** Provider may create the proposal.
- **Proposed permission:** Later validation binds accepted fixed-unit terms.
- **Explicit prohibition:** Client, submitter-only role, administrator, resolver, and operational systems do not create it by virtue of those roles.
- **Unresolved permission:** Exact accounts, signer, cancellation, and acceptance/funding linkage.
- **Amount chooser:** Provider proposes accepted product economics; no transfer occurs.
- **Destination chooser:** Provider payout/client refund destinations are role-bound later, not arbitrary caller choices.
- **Eligibility chooser:** Provider role plus later validation.
- **Caller discretion:** Proposal only; client separately reviews/funds.
- **Authoritative constraints:** Accepted fixed, equal-price unit contract and role inequalities.
- **Required role separation:** Client differs from provider.
- **Compromise impact:** False proposal or phishing; no principal movement before funding.
- **Later enforcement owner:** AIP-3 and AIP-4.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ACTION-002 — Fund agreement

- **Domain:** Settlement funding.
- **Financial effect:** Transfers exact accepted principal into later-defined controlled custody.
- **Policy effect:** Activates a funded obligation under later rules.
- **Private-data effect:** Public amount/mint/addresses; no service content.
- **Logic-replacement effect:** none.
- **Candidate actors:** Client; fee payer may be separate.
- **Accepted permission:** Client funds the accepted proposal.
- **Proposed permission:** Exact funding is state- and agreement-bound.
- **Explicit prohibition:** Provider, submitter, resolver, administrator, operational systems, and project owner cannot fund as client by virtue of those roles.
- **Unresolved permission:** Instruction, accounts, exact token authority, and state guard.
- **Amount chooser:** Accepted agreement total; not arbitrary at execution.
- **Destination chooser:** Later-defined agreement vault only.
- **Eligibility chooser:** Configured client and unfunded eligible agreement.
- **Caller discretion:** Authorize/refuse the exact funding transaction only.
- **Authoritative constraints:** Accepted agreement, mint binding, and later token/account rules.
- **Required role separation:** Client differs from provider.
- **Compromise impact:** Client key compromise may fund malicious accepted intent within bounds.
- **Later enforcement owner:** AIP-3 and AIP-4.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ACTION-003 — Cancel unfunded agreement

- **Domain:** Agreement lifecycle.
- **Financial effect:** none.
- **Policy effect:** Ends a proposal before controlled principal exists.
- **Private-data effect:** Public lifecycle metadata later.
- **Logic-replacement effect:** none.
- **Candidate actors:** Client and/or provider; unresolved.
- **Accepted permission:** None at instruction level.
- **Proposed permission:** Only an eligible unfunded agreement can be canceled.
- **Explicit prohibition:** Cancellation cannot withdraw funded principal or rewrite private terms.
- **Unresolved permission:** Actor, state guard, race with funding, and terminality.
- **Amount chooser:** not_applicable.
- **Destination chooser:** not_applicable.
- **Eligibility chooser:** Later state machine.
- **Caller discretion:** Submit only if eligible.
- **Authoritative constraints:** Finalized agreement state.
- **Required role separation:** Existing client/provider inequality remains.
- **Compromise impact:** Premature cancellation/denial if authorization is wrong.
- **Later enforcement owner:** AIP-3.
- **Evidence classification:** UNKNOWN.

### ACTION-004 — Propose claim

- **Domain:** Claim policy.
- **Financial effect:** Establishes intent for a derived controlled amount but cannot release it.
- **Policy effect:** Creates one eligible unresolved claim under later rules.
- **Private-data effect:** Sanitized quantity/commitment only; no service narrative.
- **Logic-replacement effect:** none.
- **Candidate actors:** Provider or configured claim submitter.
- **Accepted permission:** Provider or distinct submitter may propose an eligible claim.
- **Proposed permission:** Quantity is bounded by remaining units and agreement rules.
- **Explicit prohibition:** Submitter cannot approve, reject, challenge, resolve, release, redirect, or administer.
- **Unresolved permission:** Exact eligibility, state, signer, quantity checks, and one-claim enforcement.
- **Amount chooser:** Proposer supplies unit quantity; controlled amount derives from accepted unit price.
- **Destination chooser:** Fixed provider destination; caller cannot redirect.
- **Eligibility chooser:** Later program state/guards, not caller discretion.
- **Caller discretion:** Proposal quantity only within bounds; no release decision.
- **Authoritative constraints:** Agreement units/price, remaining liability, and one unresolved claim.
- **Required role separation:** Resolver differs from submitter; provider may equal submitter.
- **Compromise impact:** False intent/dispute cost; no direct release.
- **Later enforcement owner:** AIP-3 and AIP-4.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ACTION-005 — Cancel eligible claim

- **Domain:** Claim lifecycle.
- **Financial effect:** Removes eligible unresolved intent without moving principal.
- **Policy effect:** Cancels only under later state rules.
- **Private-data effect:** Public cancellation metadata only.
- **Logic-replacement effect:** none.
- **Candidate actors:** Configured claim submitter; provider only when separately holding that role.
- **Accepted permission:** Distinct submitter may cancel eligible claim intent.
- **Proposed permission:** State-bound cancellation before protected terminal/response boundaries.
- **Explicit prohibition:** Cancellation cannot release, redirect, or redefine principal.
- **Unresolved permission:** Exact eligible states, timing, signer, and races.
- **Amount chooser:** none; existing claim intent is affected.
- **Destination chooser:** none.
- **Eligibility chooser:** Later claim state/guards.
- **Caller discretion:** Choose whether to submit cancellation only when eligible.
- **Authoritative constraints:** Finalized claim/agreement state.
- **Required role separation:** Submitter differs from resolver; provider overlap is role-explicit.
- **Compromise impact:** Denial/retry cost; no fund movement.
- **Later enforcement owner:** AIP-3.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ACTION-006 — Approve bilateral claim

- **Domain:** Claim confirmation.
- **Financial effect:** May authorize exact state-derived provider release under later rules.
- **Policy effect:** Selects approval in bilateral mode.
- **Private-data effect:** Public response/timing; private reason excluded.
- **Logic-replacement effect:** none.
- **Candidate actors:** Client.
- **Accepted permission:** Client may approve bilateral claim.
- **Proposed permission:** Binary approve only; amount/destination are immutable constraints.
- **Explicit prohibition:** Provider cannot self-approve; submitter/resolver/admin/operational actors cannot approve by role.
- **Unresolved permission:** Exact transition, signer, accounts, amount release timing, and finality.
- **Amount chooser:** No caller choice; claim amount derives from units/price.
- **Destination chooser:** No caller choice; provider destination is agreement-bound.
- **Eligibility chooser:** Later bilateral claim state and client role.
- **Caller discretion:** Approve or refuse/reject only.
- **Authoritative constraints:** Agreement/claim state, controlled liability, and confirmation mode.
- **Required role separation:** Client differs from provider; provider cannot self-approve.
- **Compromise impact:** Client compromise may approve within bounds.
- **Later enforcement owner:** AIP-3 and AIP-4.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ACTION-007 — Reject bilateral claim

- **Domain:** Claim confirmation.
- **Financial effect:** Prevents the proposed payout under the claim; exact next state unresolved.
- **Policy effect:** Selects rejection in bilateral mode.
- **Private-data effect:** Public response/timing; narrative stays private.
- **Logic-replacement effect:** none.
- **Candidate actors:** Client.
- **Accepted permission:** Client may reject bilateral claim.
- **Proposed permission:** Binary rejection with no amount/destination change.
- **Explicit prohibition:** Provider/submitter/resolver/admin and operational actors cannot reject by role.
- **Unresolved permission:** Exact transition, cancellation/terminality, and later retry.
- **Amount chooser:** none.
- **Destination chooser:** none.
- **Eligibility chooser:** Later bilateral claim state and client role.
- **Caller discretion:** Reject only.
- **Authoritative constraints:** Finalized claim/agreement state.
- **Required role separation:** Client differs from provider.
- **Compromise impact:** Client compromise can deny/delay payout within client rights.
- **Later enforcement owner:** AIP-3.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ACTION-008 — Challenge optimistic claim

- **Domain:** Claim confirmation.
- **Financial effect:** Prevents uncontested finalization pending bounded resolution.
- **Policy effect:** Converts eligible optimistic claim to challenged path.
- **Private-data effect:** Public challenge/timing; evidence remains private.
- **Logic-replacement effect:** none.
- **Candidate actors:** Client.
- **Accepted permission:** Client may challenge optimistic claim.
- **Proposed permission:** Binary challenge within later deadline/state.
- **Explicit prohibition:** Submitter/provider/resolver/admin and operational actors cannot challenge by role.
- **Unresolved permission:** Exact window, transition, signer, and evidence workflow.
- **Amount chooser:** none.
- **Destination chooser:** none.
- **Eligibility chooser:** Later optimistic state/deadline and client role.
- **Caller discretion:** Challenge or refrain only.
- **Authoritative constraints:** Confirmation mode and finalized claim state.
- **Required role separation:** Client differs from provider/resolver.
- **Compromise impact:** Client compromise can create dispute/liveness cost.
- **Later enforcement owner:** AIP-3 and AIP-5.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ACTION-009 — Submit eligible optimistic finalization

- **Domain:** Claim finalization.
- **Financial effect:** Triggers exact state-derived release when later eligibility is satisfied.
- **Policy effect:** Advances deterministic uncontested claim.
- **Private-data effect:** Public caller/timing; no private content.
- **Logic-replacement effect:** none.
- **Candidate actors:** Permissionless finalizer.
- **Accepted permission:** Any caller may submit an already eligible finalization.
- **Proposed permission:** Caller supplies liveness only.
- **Explicit prohibition:** Caller cannot choose result, amount, destination, policy, or eligibility.
- **Unresolved permission:** Exact deadline/state guard, accounts, and transition.
- **Amount chooser:** Program state only.
- **Destination chooser:** Agreement-bound provider destination only.
- **Eligibility chooser:** Later state/deadline logic only.
- **Caller discretion:** Whether/when to submit after eligibility; no outcome discretion.
- **Authoritative constraints:** Finalized claim/agreement state and controlled liability.
- **Required role separation:** No caller identity requirement; caller role is separate from outcome authority.
- **Compromise impact:** Spam/delay only if guards are correct.
- **Later enforcement owner:** AIP-3 and AIP-4.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ACTION-010 — Resolve challenged claim

- **Domain:** Dispute resolution.
- **Financial effect:** Selects one later-defined bounded payout/refund outcome.
- **Policy effect:** Ends or advances a challenged claim under later rules.
- **Private-data effect:** May rely on private evidence; only result becomes public.
- **Logic-replacement effect:** none.
- **Candidate actors:** Agreement resolver.
- **Accepted permission:** Resolver has later-specified challenged-claim authority only.
- **Proposed permission:** Binary claim-bounded outcome.
- **Explicit prohibition:** Arbitrary amount/destination/terms; parties, submitter, admin, and operational systems cannot resolve by role.
- **Unresolved permission:** Exact outcomes, state, deadline, evidence, signer, and timeout interaction.
- **Amount chooser:** No arbitrary choice; later accepted claim/state result determines amount.
- **Destination chooser:** No caller choice; provider/client destinations are bound.
- **Eligibility chooser:** Later challenged-claim state and configured resolver.
- **Caller discretion:** Select only a later accepted binary result.
- **Authoritative constraints:** Agreement/claim state, controlled liability, and ADR-0005/0010 decisions.
- **Required role separation:** Resolver differs from client, provider, submitter, and administrator.
- **Compromise impact:** Wrong bounded outcome or denial; cannot redefine economics.
- **Later enforcement owner:** ADR-0005, ADR-0010, AIP-3, and AIP-4.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ACTION-011 — Submit eligible resolver timeout

- **Domain:** Liveness/exit.
- **Financial effect:** Could enable a later-defined bounded financial exit.
- **Policy effect:** Applies unresolved timeout behavior.
- **Private-data effect:** Public timing; no private narrative.
- **Logic-replacement effect:** none.
- **Candidate actors:** Permissionless timeout caller and/or parties; unresolved.
- **Accepted permission:** Product scope requires a bounded timeout exit, not a specific actor/outcome.
- **Proposed permission:** Deterministic eligible submission with no outcome discretion.
- **Explicit prohibition:** Caller cannot choose timeout result, amount, destination, or eligibility.
- **Unresolved permission:** Deadline, actor, state guard, result, accounts, and terminality.
- **Amount chooser:** Later state only.
- **Destination chooser:** Later accepted bound destinations only.
- **Eligibility chooser:** Later timeout/state rules.
- **Caller discretion:** Submission only after eligibility.
- **Authoritative constraints:** Finalized claim/agreement state and later ADR-0010.
- **Required role separation:** Timeout caller has no resolver/administrator authority.
- **Compromise impact:** Spam/denial if guards fail; exact fund effect unresolved.
- **Later enforcement owner:** ADR-0010 and AIP-3.
- **Evidence classification:** UNKNOWN.

### ACTION-012 — Request or submit agreement expiry and refund

- **Domain:** Financial exit.
- **Financial effect:** Returns later-eligible unused controlled liability to client-bound destination.
- **Policy effect:** Applies later agreement expiry/refund rules.
- **Private-data effect:** Public amount/timing; private reason excluded.
- **Logic-replacement effect:** none.
- **Candidate actors:** Client and/or permissionless caller; unresolved.
- **Accepted permission:** Unused controlled liability is refundable under owner-accepted rules.
- **Proposed permission:** Caller submits state-derived exit without amount/destination discretion.
- **Explicit prohibition:** Provider/admin/submitter/operational roles cannot redirect refund.
- **Unresolved permission:** Deadline, state, actor, pause interaction, amount, and terminality.
- **Amount chooser:** Controlled-liability accounting only.
- **Destination chooser:** Agreement-bound client refund destination.
- **Eligibility chooser:** Later state/deadline rules.
- **Caller discretion:** Request/submit only when eligible.
- **Authoritative constraints:** Finalized Package Vault state and controlled liability.
- **Required role separation:** No administrator or caller redirection.
- **Compromise impact:** Incorrect exit guard could steal/deny funds.
- **Later enforcement owner:** AIP-3, AIP-4, ADR-0010, and ADR-0011.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ACTION-013 — Recover surplus

- **Domain:** Custody/accounting.
- **Financial effect:** Transfers only proven same-mint balance beyond controlled liability.
- **Policy effect:** Must not redefine principal as surplus.
- **Private-data effect:** Public transfer metadata.
- **Logic-replacement effect:** none.
- **Candidate actors:** Unresolved; client/provider/administrator possibilities require AIP-4.
- **Accepted permission:** None.
- **Proposed permission:** Recovery is constrained by independent surplus calculation and never changes liability.
- **Explicit prohibition:** Raw balance alone cannot establish surplus; caller cannot choose principal as surplus.
- **Unresolved permission:** Authority, amount, destination, account rules, and timing.
- **Amount chooser:** Finalized raw balance minus recorded controlled liability under later accounting.
- **Destination chooser:** Later accepted recovery destination; never arbitrary at call time.
- **Eligibility chooser:** AIP-4 accounting/state rule.
- **Caller discretion:** No amount/destination discretion.
- **Authoritative constraints:** SPL raw balance plus Package Vault liability kept as separate facts.
- **Required role separation:** Recovery authority cannot become generic principal withdrawal.
- **Compromise impact:** Misclassification can steal principal.
- **Later enforcement owner:** AIP-4 and ADR-0012.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ACTION-014 — Close terminal claim

- **Domain:** Account lifecycle.
- **Financial effect:** none at context level; rent/account effects remain AIP-4.
- **Policy effect:** Cleanup only after later-proven terminality.
- **Private-data effect:** Public closure metadata.
- **Logic-replacement effect:** none.
- **Candidate actors:** Permissionless close caller and/or parties; unresolved.
- **Accepted permission:** None.
- **Proposed permission:** Deterministic terminal close with no settlement-result discretion.
- **Explicit prohibition:** Caller cannot manufacture terminality or redirect financial outputs.
- **Unresolved permission:** Terminal state, actor, destination, accounts, and race behavior.
- **Amount chooser:** not_applicable at this level.
- **Destination chooser:** Any rent destination remains AIP-4.
- **Eligibility chooser:** Later terminal claim state.
- **Caller discretion:** Submission only.
- **Authoritative constraints:** Finalized claim/agreement state.
- **Required role separation:** Close caller has no settlement authority.
- **Compromise impact:** Premature close if guards fail.
- **Later enforcement owner:** AIP-3 and AIP-4.
- **Evidence classification:** UNKNOWN.

### ACTION-015 — Close terminal agreement

- **Domain:** Account lifecycle.
- **Financial effect:** none at context level; all liabilities must already be resolved.
- **Policy effect:** Cleanup after later-proven terminality.
- **Private-data effect:** Public closure metadata.
- **Logic-replacement effect:** none.
- **Candidate actors:** Permissionless close caller and/or parties; unresolved.
- **Accepted permission:** None.
- **Proposed permission:** Deterministic close only after no controlled liability remains.
- **Explicit prohibition:** Caller cannot close a funded/nonterminal agreement or redirect value.
- **Unresolved permission:** Terminal state, actor, destination, accounts, and rent.
- **Amount chooser:** none.
- **Destination chooser:** Rent destination deferred to AIP-4.
- **Eligibility chooser:** Later terminal agreement state.
- **Caller discretion:** Submission only.
- **Authoritative constraints:** Finalized agreement state and controlled-liability accounting.
- **Required role separation:** Close caller has no financial discretion.
- **Compromise impact:** Premature close could destroy availability if guards fail.
- **Later enforcement owner:** AIP-3 and AIP-4.
- **Evidence classification:** UNKNOWN.

### ACTION-016 — Pause new obligations

- **Domain:** Administrative safety.
- **Financial effect:** Indirect denial of future obligations; existing principal exits MUST remain separately protected.
- **Policy effect:** Potentially stops creation/funding or other later-defined operations.
- **Private-data effect:** Public pause/configuration metadata.
- **Logic-replacement effect:** none.
- **Candidate actors:** Protocol administrator; unresolved.
- **Accepted permission:** None.
- **Proposed permission:** Least-privilege safety control that cannot seize principal.
- **Explicit prohibition:** Pause cannot become withdrawal, redirection, resolution, or indefinite denial of bounded exits.
- **Unresolved permission:** Existence, scope, actor, fields, existing-agreement effect, and exit exceptions.
- **Amount chooser:** none.
- **Destination chooser:** none.
- **Eligibility chooser:** Later pause/configuration rules.
- **Caller discretion:** Only bounded enablement if accepted.
- **Authoritative constraints:** ADR-0011, controlled liabilities, and bounded exits.
- **Required role separation:** Administrator differs from resolver; no implied upgrade authority.
- **Compromise impact:** Denial of service/future policy abuse, not direct theft.
- **Later enforcement owner:** AIP-4 and ADR-0011.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ACTION-017 — Unpause

- **Domain:** Administrative safety.
- **Financial effect:** Indirect restoration of later-defined operations.
- **Policy effect:** Removes a future pause under bounded rules.
- **Private-data effect:** Public configuration metadata.
- **Logic-replacement effect:** none.
- **Candidate actors:** Protocol administrator; unresolved.
- **Accepted permission:** None.
- **Proposed permission:** Same bounded authority governing pause.
- **Explicit prohibition:** Unpause cannot alter agreement economics or settle claims.
- **Unresolved permission:** Scope, actor, state, and configuration mechanics.
- **Amount chooser:** none.
- **Destination chooser:** none.
- **Eligibility chooser:** Later pause state/configuration.
- **Caller discretion:** Bounded toggle only if accepted.
- **Authoritative constraints:** ADR-0011/AIP-4.
- **Required role separation:** No resolver or upgrade implication.
- **Compromise impact:** Re-enables operations contrary to safety intent.
- **Later enforcement owner:** AIP-4 and ADR-0011.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ACTION-018 — Change future protocol defaults

- **Domain:** Policy/administration.
- **Financial effect:** Indirectly changes only future agreement proposals/obligations.
- **Policy effect:** Alters later-defined defaults, never existing accepted terms by implication.
- **Private-data effect:** Public configuration.
- **Logic-replacement effect:** none.
- **Candidate actors:** Protocol administrator; unresolved.
- **Accepted permission:** None.
- **Proposed permission:** Bounded future-only defaults under least privilege.
- **Explicit prohibition:** Existing agreement financial terms cannot change.
- **Unresolved permission:** Fields, bounds, activation, actor, and versioning.
- **Amount chooser:** Future proposal defaults only under later constraints.
- **Destination chooser:** No existing destination change.
- **Eligibility chooser:** Future agreement creation only.
- **Caller discretion:** Bounded configuration if accepted.
- **Authoritative constraints:** Accepted product contract and later AIP-4 fields.
- **Required role separation:** Administrator is not resolver or upgrade authority.
- **Compromise impact:** Harmful future defaults/denial; existing principal protected.
- **Later enforcement owner:** AIP-4.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ACTION-019 — Begin administrator rotation

- **Domain:** Authority lifecycle.
- **Financial effect:** none directly.
- **Policy effect:** Proposes a pending administrator.
- **Private-data effect:** Public role address/linkage.
- **Logic-replacement effect:** none.
- **Candidate actors:** Active protocol administrator; unresolved.
- **Accepted permission:** None.
- **Proposed permission:** Two-step rotation initiation.
- **Explicit prohibition:** Pending administrator gains no active power.
- **Unresolved permission:** Initiator, cancellation, pending lifetime, and state.
- **Amount chooser:** not_applicable.
- **Destination chooser:** not_applicable.
- **Eligibility chooser:** Later active-administrator configuration.
- **Caller discretion:** Name candidate only within later rule.
- **Authoritative constraints:** AIP-4 authority lifecycle.
- **Required role separation:** Administrator remains distinct from resolver.
- **Compromise impact:** Malicious pending designation or denial.
- **Later enforcement owner:** AIP-4.
- **Evidence classification:** RECOMMENDATION.

### ACTION-020 — Accept administrator rotation

- **Domain:** Authority lifecycle.
- **Financial effect:** none directly.
- **Policy effect:** Activates pending administrator under later rule.
- **Private-data effect:** Public role/control linkage.
- **Logic-replacement effect:** none.
- **Candidate actors:** Pending protocol administrator; unresolved.
- **Accepted permission:** None.
- **Proposed permission:** Candidate proves control and accepts in a two-step process.
- **Explicit prohibition:** No active power before acceptance; no financial/upgrade implication.
- **Unresolved permission:** Proof, state, timing, cancellation, and recovery.
- **Amount chooser:** not_applicable.
- **Destination chooser:** not_applicable.
- **Eligibility chooser:** Later pending designation.
- **Caller discretion:** Accept/refuse only.
- **Authoritative constraints:** AIP-4 authority lifecycle.
- **Required role separation:** New admin remains distinct from resolver.
- **Compromise impact:** Wrong candidate can gain later admin powers if checks fail.
- **Later enforcement owner:** AIP-4.
- **Evidence classification:** RECOMMENDATION.

### ACTION-021 — Change an existing agreement’s financial terms

- **Domain:** Financial integrity.
- **Financial effect:** Would redefine protected economics; prohibited.
- **Policy effect:** Would violate accepted immutable agreement constraints.
- **Private-data effect:** Could falsely align public/private terms.
- **Logic-replacement effect:** none as ordinary action.
- **Candidate actors:** None.
- **Accepted permission:** None.
- **Proposed permission:** None.
- **Explicit prohibition:** Every role is prohibited from changing existing parties, mint, unit price, units, or destinations through an ordinary action.
- **Unresolved permission:** none; only a later explicit migration decision could define a distinct process.
- **Amount chooser:** none.
- **Destination chooser:** none.
- **Eligibility chooser:** none.
- **Caller discretion:** none.
- **Authoritative constraints:** Accepted agreement and finalized Package Vault state.
- **Required role separation:** Upgrade role does not gain this ordinary permission.
- **Compromise impact:** Would enable theft or denial if enforcement failed.
- **Later enforcement owner:** AIP-3/AIP-4 negative-authority tests.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ACTION-022 — Redirect provider payout

- **Domain:** Financial integrity.
- **Financial effect:** Direct theft/misdirection; prohibited.
- **Policy effect:** Violates agreement-bound destination.
- **Private-data effect:** Public malicious destination.
- **Logic-replacement effect:** none as ordinary action.
- **Candidate actors:** None.
- **Accepted permission:** None.
- **Proposed permission:** None.
- **Explicit prohibition:** All roles, including administrator, submitter, resolver, permissionless caller, fee payer, and upgrade role as an ordinary action.
- **Unresolved permission:** none.
- **Amount chooser:** none.
- **Destination chooser:** Fixed provider destination only.
- **Eligibility chooser:** Finalized settlement state only.
- **Caller discretion:** none.
- **Authoritative constraints:** Agreement state and controlled liability.
- **Required role separation:** Operational/supporting roles have no fund authority.
- **Compromise impact:** Theft if any caller-selected destination exists.
- **Later enforcement owner:** AIP-3 and AIP-4 negative-authority tests.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ACTION-023 — Redirect client refund

- **Domain:** Financial integrity.
- **Financial effect:** Direct theft/misdirection; prohibited.
- **Policy effect:** Violates client-bound destination.
- **Private-data effect:** Public malicious destination.
- **Logic-replacement effect:** none as ordinary action.
- **Candidate actors:** None.
- **Accepted permission:** None.
- **Proposed permission:** None.
- **Explicit prohibition:** All roles, including administrator, submitter, resolver, permissionless caller, fee payer, and upgrade role as an ordinary action.
- **Unresolved permission:** none.
- **Amount chooser:** none.
- **Destination chooser:** Fixed client destination only.
- **Eligibility chooser:** Finalized exit state only.
- **Caller discretion:** none.
- **Authoritative constraints:** Agreement state and refundable controlled liability.
- **Required role separation:** Operational/supporting roles have no fund authority.
- **Compromise impact:** Theft if any caller-selected destination exists.
- **Later enforcement owner:** AIP-3 and AIP-4 negative-authority tests.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ACTION-024 — Withdraw agreement principal

- **Domain:** Financial integrity.
- **Financial effect:** Generic principal seizure; prohibited.
- **Policy effect:** Bypasses settlement/exit rules.
- **Private-data effect:** Public transfer.
- **Logic-replacement effect:** none as ordinary action.
- **Candidate actors:** None.
- **Accepted permission:** None.
- **Proposed permission:** None; allowed payouts/refunds/surplus are separate bounded actions.
- **Explicit prohibition:** Administrator and every other role have no generic principal-withdrawal authority.
- **Unresolved permission:** none.
- **Amount chooser:** none.
- **Destination chooser:** none.
- **Eligibility chooser:** none.
- **Caller discretion:** none.
- **Authoritative constraints:** Conservation and controlled-liability invariant.
- **Required role separation:** No superuser backdoor; upgrade risk is represented separately.
- **Compromise impact:** Total theft if present.
- **Later enforcement owner:** AIP-3 and AIP-4 negative-authority tests.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ACTION-025 — Deploy initial program logic

- **Domain:** Deployment.
- **Financial effect:** none before any later deployment/funding; establishes future enforcement identity.
- **Policy effect:** Binds initial executable artifact.
- **Private-data effect:** Public program/deployment metadata; secrets excluded.
- **Logic-replacement effect:** Establishes logic.
- **Candidate actors:** Deployment operator under future release authorization.
- **Accepted permission:** None; implementation/deployment unauthorized.
- **Proposed permission:** Provenance-bound deployment after later gates.
- **Explicit prohibition:** Party/admin/resolver/project-owner roles do not deploy by implication.
- **Unresolved permission:** Loader, identity, procedure, approvals, artifact, and verification.
- **Amount chooser:** not_applicable.
- **Destination chooser:** not_applicable.
- **Eligibility chooser:** Later release/deployment governance.
- **Caller discretion:** Operational only within authorized artifact.
- **Authoritative constraints:** AIP-6 provenance and AIP-7 release gate.
- **Required role separation:** Deployment authority distinct as a logical role.
- **Compromise impact:** Wrong initial logic can invalidate every later guarantee.
- **Later enforcement owner:** AIP-6 and AIP-7.
- **Evidence classification:** INFERENCE.

### ACTION-026 — Upgrade program logic

- **Domain:** Upgrade governance.
- **Financial effect:** Indirect potential replacement of every financial rule.
- **Policy effect:** Replaces executable policy/enforcement.
- **Private-data effect:** May alter public behavior; private source remains separate.
- **Logic-replacement effect:** Total if authority retained.
- **Candidate actors:** Upgrade authority with deployment operator/release path.
- **Accepted permission:** None; retention and governance undecided.
- **Proposed permission:** Separate critical role with explicit provenance/governance.
- **Explicit prohibition:** Administrator, resolver, parties, submitter, and project owner have no upgrade power by implication; upgrade role has no ordinary agreement action.
- **Unresolved permission:** Retain/revoke, controller, rotation, quorum/delay, loader, and release process.
- **Amount chooser:** Upgrade can indirectly change amount rules; this risk is critical.
- **Destination chooser:** Upgrade can indirectly change destinations; no ordinary permission exists.
- **Eligibility chooser:** Later loader/governance rules.
- **Caller discretion:** Potential total replacement within retained authority.
- **Authoritative constraints:** ADR-0017/AIP-4 governance and AIP-6/AIP-7 release controls.
- **Required role separation:** Upgrade authority represented separately; real-world independence unproven.
- **Compromise impact:** Theft, denial, logic replacement, and falsified settlement.
- **Later enforcement owner:** ADR-0017, AIP-4, AIP-6, and AIP-7.
- **Evidence classification:** EXTERNAL_SOURCE_FACT.

### ACTION-027 — Change or revoke upgrade authority

- **Domain:** Upgrade-governance lifecycle.
- **Financial effect:** Indirectly changes future logic-replacement risk and recovery.
- **Policy effect:** Retains, rotates, revokes, or makes immutable under later decision.
- **Private-data effect:** Public authority/governance metadata.
- **Logic-replacement effect:** Controls future replacement capability.
- **Candidate actors:** Current upgrade authority under later governance.
- **Accepted permission:** None.
- **Proposed permission:** Explicit lifecycle separate from ordinary administrator powers.
- **Explicit prohibition:** Project owner/admin/resolver/party roles cannot change it by implication.
- **Unresolved permission:** Controller/address arrangement, rotation, revocation, recovery, multisig/timelock, and immutability.
- **Amount chooser:** none directly.
- **Destination chooser:** New authority address under later governance; not an agreement payout.
- **Eligibility chooser:** Loader/governance state later.
- **Caller discretion:** Governance-specific only if retained.
- **Authoritative constraints:** ADR-0017/AIP-4.
- **Required role separation:** Upgrade role distinct; controller overlap explicit.
- **Compromise impact:** Malicious rotation preserves/takes total replacement power; mistaken revocation may be irreversible.
- **Later enforcement owner:** ADR-0017, AIP-4, AIP-6, and AIP-7.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ACTION-028 — Read private service records

- **Domain:** Private data.
- **Financial effect:** none.
- **Policy effect:** No settlement authority follows from reading.
- **Private-data effect:** Critical disclosure.
- **Logic-replacement effect:** none.
- **Candidate actors:** Source operator and later authorized parties; exact access unresolved.
- **Accepted permission:** Source platform manages its private records.
- **Proposed permission:** Least-privilege claim/party/purpose-scoped access later.
- **Explicit prohibition:** Public operational/financial roles receive no access by implication.
- **Unresolved permission:** Identity, scope, retention, audit, and resolver access.
- **Amount chooser:** not_applicable.
- **Destination chooser:** not_applicable.
- **Eligibility chooser:** Future private access policy.
- **Caller discretion:** Read only authorized subset.
- **Authoritative constraints:** Source/private-evidence authority and data classification.
- **Required role separation:** Private-data authority remains distinct from financial authority.
- **Compromise impact:** Confidentiality breach and social harm.
- **Later enforcement owner:** AIP-5 and AIP-7.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ACTION-029 — Write or correct private service records

- **Domain:** Private data/source truth.
- **Financial effect:** none directly.
- **Policy effect:** Updates source truth only; cannot rewrite settlement.
- **Private-data effect:** Creates/corrects critical private records.
- **Logic-replacement effect:** none.
- **Candidate actors:** Source-platform operator under source policy.
- **Accepted permission:** Source platform creates/corrects private service facts.
- **Proposed permission:** Preserve revision/provenance and minimize later egress.
- **Explicit prohibition:** Chain, adapter, frontend, resolver, and financial roles cannot override source truth by implication.
- **Unresolved permission:** Source access/revision/retention implementation.
- **Amount chooser:** not_applicable.
- **Destination chooser:** not_applicable.
- **Eligibility chooser:** Private source policy.
- **Caller discretion:** Source-domain only.
- **Authoritative constraints:** Private source revision history.
- **Required role separation:** Source truth stays separate from settlement truth.
- **Compromise impact:** Falsified service truth/intent; no direct release.
- **Later enforcement owner:** AIP-5.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ACTION-030 — Read private evidence

- **Domain:** Private evidence.
- **Financial effect:** none directly; may inform bounded resolver judgment.
- **Policy effect:** No automatic settlement proof.
- **Private-data effect:** Critical disclosure.
- **Logic-replacement effect:** none.
- **Candidate actors:** Parties, resolver, source/evidence operators under later policy.
- **Accepted permission:** None at detailed access level.
- **Proposed permission:** Claim/party/purpose-bounded authenticated access.
- **Explicit prohibition:** Public operational roles and unauthorized actors have no access; evidence access grants no fund authority.
- **Unresolved permission:** Access matrix, authentication, retention, audit, and disclosure.
- **Amount chooser:** not_applicable.
- **Destination chooser:** not_applicable.
- **Eligibility chooser:** Future private access policy.
- **Caller discretion:** Read only authorized evidence.
- **Authoritative constraints:** Private evidence store/source policy.
- **Required role separation:** Resolver evidence access stays separate from arbitrary financial authority.
- **Compromise impact:** Irreversible private-data leakage or biased resolution.
- **Later enforcement owner:** AIP-5 and AIP-7.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ACTION-031 — Write private evidence

- **Domain:** Private evidence.
- **Financial effect:** none directly.
- **Policy effect:** Does not automatically establish truth or settlement eligibility.
- **Private-data effect:** Creates/tampers with critical private evidence.
- **Logic-replacement effect:** none.
- **Candidate actors:** Source/evidence operator and later authorized parties; unresolved.
- **Accepted permission:** None at detailed access level.
- **Proposed permission:** Authenticated provenance-preserving write under later policy.
- **Explicit prohibition:** Adapter/chain/public observers cannot become evidence authority.
- **Unresolved permission:** Writers, immutability/correction, provenance, retention, and disclosure.
- **Amount chooser:** not_applicable.
- **Destination chooser:** not_applicable.
- **Eligibility chooser:** Future private access policy.
- **Caller discretion:** Submit evidence only within policy.
- **Authoritative constraints:** Source/evidence provenance; evidence does not prove outcome.
- **Required role separation:** Evidence custody and settlement authority remain distinct.
- **Compromise impact:** False/tampered evidence and privacy harm.
- **Later enforcement owner:** AIP-5 and AIP-7.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ACTION-032 — Emit sanitized adapter intent

- **Domain:** Integration intent.
- **Financial effect:** none.
- **Policy effect:** Proposes later claim intent only.
- **Private-data effect:** Minimized output; prohibited fields excluded.
- **Logic-replacement effect:** none.
- **Candidate actors:** Adapter operator.
- **Accepted permission:** Synthetic adapter may produce generated sanitized intent.
- **Proposed permission:** Future authenticated/minimized source adapter.
- **Explicit prohibition:** Direct release, settlement/source authority, or private-data dump.
- **Unresolved permission:** Schema, IDs, revision, idempotency, replay, and authentication.
- **Amount chooser:** Adapter may carry source quantity intent but cannot authorize release.
- **Destination chooser:** none; provider/client destinations remain agreement-bound.
- **Eligibility chooser:** Later BumpBox/Package Vault rules, not adapter.
- **Caller discretion:** Emit/retry intent only.
- **Authoritative constraints:** Source revision/provenance and data boundary.
- **Required role separation:** Adapter has no financial authority.
- **Compromise impact:** False/duplicate/dropped intent and privacy leakage.
- **Later enforcement owner:** AIP-5 and ADR-0015.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ACTION-033 — Submit an adapter-originated transaction

- **Domain:** Integration and transaction submission.
- **Financial effect:** Potential only if separately authorized signer/program rules accept it.
- **Policy effect:** Adapter origin alone confers no eligibility.
- **Private-data effect:** Public transaction fields; private source content prohibited.
- **Logic-replacement effect:** none.
- **Candidate actors:** Future adapter/front-end submitter plus required product-role signers; unresolved.
- **Accepted permission:** None for a real adapter.
- **Proposed permission:** Adapter may construct/relay reviewable intent; required role authorization remains independent.
- **Explicit prohibition:** Adapter cannot sign as a party by implication, release funds, choose destination, or replace signatures.
- **Unresolved permission:** Whether submission exists, signer origin, accounts, transport, retries, and sponsorship.
- **Amount chooser:** Required product role/program state only.
- **Destination chooser:** Agreement-bound only.
- **Eligibility chooser:** Package Vault later rules, never adapter.
- **Caller discretion:** Relay/submit only; no financial discretion.
- **Authoritative constraints:** Signed bytes, role checks, and finalized Package Vault state.
- **Required role separation:** Adapter, signer, fee payer, and settlement authority remain distinct.
- **Compromise impact:** Malicious intent/phishing/denial; no direct release if controls hold.
- **Later enforcement owner:** AIP-3, AIP-5, and AIP-6.
- **Evidence classification:** RECOMMENDATION.

### ACTION-034 — Index public chain state

- **Domain:** Observation.
- **Financial effect:** none.
- **Policy effect:** Produces derived projection only.
- **Private-data effect:** Public aggregation/linkability.
- **Logic-replacement effect:** none.
- **Candidate actors:** Indexer operator.
- **Accepted permission:** None as implemented.
- **Proposed permission:** Ingest supported finalized public state with provenance/freshness.
- **Explicit prohibition:** Move funds, fabricate missing state, override chain, or enrich with private data.
- **Unresolved permission:** Provider, technology, replay, version, cursor, and retention.
- **Amount chooser:** not_applicable.
- **Destination chooser:** not_applicable.
- **Eligibility chooser:** Supported network/program/version/finality later.
- **Caller discretion:** Projection only.
- **Authoritative constraints:** Finalized chain/Package Vault state.
- **Required role separation:** Observation is not financial authority.
- **Compromise impact:** Misleading/censored projection.
- **Later enforcement owner:** ADR-0016, AIP-6, and AIP-7.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ACTION-035 — Mark projection reconciled

- **Domain:** Reconciliation.
- **Financial effect:** none.
- **Policy effect:** Qualifies derived status only.
- **Private-data effect:** Sanitized operational status.
- **Logic-replacement effect:** none.
- **Candidate actors:** Reconciliation operator/process.
- **Accepted permission:** None as implemented.
- **Proposed permission:** Record whether projection matches finalized authoritative state.
- **Explicit prohibition:** Mutate settlement/source truth, hide unsupported versions, or fabricate reconciliation.
- **Unresolved permission:** Algorithm, evidence, independence, version, replay, and alert handling.
- **Amount chooser:** not_applicable.
- **Destination chooser:** not_applicable.
- **Eligibility chooser:** Later reconciliation rule.
- **Caller discretion:** Comparison result only.
- **Authoritative constraints:** Finalized current state and supported decoder/version.
- **Required role separation:** Reconciler may not become settlement authority; indexer overlap unresolved.
- **Compromise impact:** False status and suppressed divergence.
- **Later enforcement owner:** ADR-0016, AIP-6, and AIP-7.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ACTION-036 — Override authoritative chain state from read model

- **Domain:** Financial integrity.
- **Financial effect:** Would falsify settlement truth; prohibited.
- **Policy effect:** Violates one-authority rule.
- **Private-data effect:** none beyond misleading public status.
- **Logic-replacement effect:** none.
- **Candidate actors:** None.
- **Accepted permission:** None.
- **Proposed permission:** None.
- **Explicit prohibition:** Every role; read model/indexer/reconciler/frontends cannot mutate or redefine finalized state.
- **Unresolved permission:** none.
- **Amount chooser:** none.
- **Destination chooser:** none.
- **Eligibility chooser:** none.
- **Caller discretion:** none.
- **Authoritative constraints:** Finalized Package Vault/SPL state.
- **Required role separation:** Derived-system negative authority.
- **Compromise impact:** Financial deception/theft if consumers honor false override.
- **Later enforcement owner:** Architecture invariant plus ADR-0016 tests.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ACTION-037 — Override private source truth from chain state

- **Domain:** Private-domain integrity.
- **Financial effect:** none.
- **Policy effect:** Violates private/financial authority separation.
- **Private-data effect:** Would falsify/corrupt private records; prohibited.
- **Logic-replacement effect:** none.
- **Candidate actors:** None.
- **Accepted permission:** None.
- **Proposed permission:** None.
- **Explicit prohibition:** Every role; chain/indexer/read model cannot automatically rewrite private source truth.
- **Unresolved permission:** none.
- **Amount chooser:** not_applicable.
- **Destination chooser:** not_applicable.
- **Eligibility chooser:** not_applicable.
- **Caller discretion:** none.
- **Authoritative constraints:** Private source revisions.
- **Required role separation:** Source/private authority separate from settlement.
- **Compromise impact:** False service history/privacy harm.
- **Later enforcement owner:** AIP-5 and architecture invariant tests.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ACTION-038 — Pay a transaction fee

- **Domain:** Network fee.
- **Financial effect:** Fee-balance expenditure only; not controlled principal.
- **Policy effect:** None; sponsorship does not authorize product action.
- **Private-data effect:** Public fee payer/transaction linkage.
- **Logic-replacement effect:** none.
- **Candidate actors:** Client/provider or future fee payer/sponsor under later wallet design.
- **Accepted permission:** A transaction requires a fee payer at platform level; no sponsor selected.
- **Proposed permission:** Future sponsor may pay fee only.
- **Explicit prohibition:** Fee payer cannot replace required signatures or choose product amount/destination/eligibility.
- **Unresolved permission:** Who pays in each flow, sponsorship policy, abuse controls, and fallback.
- **Amount chooser:** Network fee mechanics, not BumpBox settlement amount.
- **Destination chooser:** Network fee destination under platform rules, not agreement destination.
- **Eligibility chooser:** Transaction/runtime rules and later sponsor policy.
- **Caller discretion:** Decide whether to fund/submit fee only.
- **Authoritative constraints:** Signed transaction and required product-role authorization.
- **Required role separation:** Fee and token/product authority are distinct.
- **Compromise impact:** Fee loss, censorship, correlation; no principal theft by role.
- **Later enforcement owner:** ADR-0019, AIP-6, and AIP-7.
- **Evidence classification:** EXTERNAL_SOURCE_FACT.

### ACTION-039 — Sign token movement

- **Domain:** Token authorization.
- **Financial effect:** Direct token effect under standard token rules.
- **Policy effect:** Token signature/delegation does not grant unrelated BumpBox permission.
- **Private-data effect:** Public signer/transaction linkage.
- **Logic-replacement effect:** none.
- **Candidate actors:** Later token owner/delegate/program authority as separately designed; client funding role is relevant.
- **Accepted permission:** Client authorizes exact funding at product level.
- **Proposed permission:** Token authority and Package Vault program constraints jointly limit effects.
- **Explicit prohibition:** Submitter, resolver, administrator, fee sponsor, frontend, RPC, indexer, source, adapter, project owner, and upgrade role have no token movement by role.
- **Unresolved permission:** Exact token accounts, owner/delegate/program authority, CPI, signers, and custody.
- **Amount chooser:** Accepted agreement/state-derived amount.
- **Destination chooser:** Later-defined vault or bound payout/refund destinations only.
- **Eligibility chooser:** Token program plus Package Vault state/authorization.
- **Caller discretion:** Only the separately authorized token/product action.
- **Authoritative constraints:** SPL raw state, agreement state, controlled liability, and exact later account rules.
- **Required role separation:** Fee payment, signing, and product authorization remain distinct.
- **Compromise impact:** Token theft if authority/accounts are wrong.
- **Later enforcement owner:** AIP-3 and AIP-4.
- **Evidence classification:** EXTERNAL_SOURCE_FACT.

### ACTION-040 — Approve AIP or ADR architecture decisions

- **Domain:** Repository governance.
- **Financial effect:** none; documentation approval cannot move funds.
- **Policy effect:** Changes accepted repository architecture only through explicit gate.
- **Private-data effect:** Public decision record; private data prohibited.
- **Logic-replacement effect:** none directly; later implementation remains separately gated.
- **Candidate actors:** Project owner.
- **Accepted permission:** Project owner may explicitly accept/reject/amend/defer governed decisions.
- **Proposed permission:** Review GATE-ADR0006-001 and GATE-ADR0007-001 in AIP-2C.
- **Explicit prohibition:** Reviewers, implementers, operators, parties, silence, recommendations, or implementation cannot accept by implication.
- **Unresolved permission:** Production/release approvals remain AIP-7.
- **Amount chooser:** not_applicable.
- **Destination chooser:** not_applicable.
- **Eligibility chooser:** Repository governance and exact gate syntax.
- **Caller discretion:** Owner decision within bounded question.
- **Authoritative constraints:** ADR governance and owner decision record.
- **Required role separation:** Documentation authority is not financial/deployment authority.
- **Compromise impact:** Silent status drift or unauthorized phase transition.
- **Later enforcement owner:** AIP-2C, repository governance, and AIP-7.
- **Evidence classification:** ACCEPTED_DECISION.

## 5. Complete role/action authority matrix

The four tables contain 40 action rows, 24 role columns in fixed order, and
exactly 960 permission cells. Cells classify authority by virtue of the column
role; role overlap is evaluated separately in section 8.

### ACTION-001 through ACTION-010

| Action | ROLE-001 | ROLE-002 | ROLE-003 | ROLE-004 | ROLE-005 | ROLE-006 | ROLE-007 | ROLE-008 | ROLE-009 | ROLE-010 | ROLE-011 | ROLE-012 | ROLE-013 | ROLE-014 | ROLE-015 | ROLE-016 | ROLE-017 | ROLE-018 | ROLE-019 | ROLE-020 | ROLE-021 | ROLE-022 | ROLE-023 | ROLE-024 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACTION-001 | prohibited | allowed | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-002 | allowed | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-003 | unresolved_for_AIP_3 | unresolved_for_AIP_3 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-004 | prohibited | allowed | allowed | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-005 | prohibited | unresolved_for_AIP_3 | allowed | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-006 | allowed | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-007 | allowed | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-008 | allowed | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-009 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | allowed | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-010 | prohibited | prohibited | prohibited | unresolved_for_AIP_3 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |

### ACTION-011 through ACTION-020

| Action | ROLE-001 | ROLE-002 | ROLE-003 | ROLE-004 | ROLE-005 | ROLE-006 | ROLE-007 | ROLE-008 | ROLE-009 | ROLE-010 | ROLE-011 | ROLE-012 | ROLE-013 | ROLE-014 | ROLE-015 | ROLE-016 | ROLE-017 | ROLE-018 | ROLE-019 | ROLE-020 | ROLE-021 | ROLE-022 | ROLE-023 | ROLE-024 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACTION-011 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | unresolved_for_AIP_3 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-012 | unresolved_for_AIP_3 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | unresolved_for_AIP_3 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-013 | unresolved_for_AIP_4 | unresolved_for_AIP_4 | prohibited | prohibited | unresolved_for_AIP_4 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-014 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | unresolved_for_AIP_3 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-015 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | unresolved_for_AIP_3 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-016 | prohibited | prohibited | prohibited | prohibited | unresolved_for_AIP_4 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-017 | prohibited | prohibited | prohibited | prohibited | unresolved_for_AIP_4 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-018 | prohibited | prohibited | prohibited | prohibited | unresolved_for_AIP_4 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-019 | prohibited | prohibited | prohibited | prohibited | unresolved_for_AIP_4 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-020 | prohibited | prohibited | prohibited | prohibited | prohibited | unresolved_for_AIP_4 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |

### ACTION-021 through ACTION-030

| Action | ROLE-001 | ROLE-002 | ROLE-003 | ROLE-004 | ROLE-005 | ROLE-006 | ROLE-007 | ROLE-008 | ROLE-009 | ROLE-010 | ROLE-011 | ROLE-012 | ROLE-013 | ROLE-014 | ROLE-015 | ROLE-016 | ROLE-017 | ROLE-018 | ROLE-019 | ROLE-020 | ROLE-021 | ROLE-022 | ROLE-023 | ROLE-024 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACTION-021 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-022 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-023 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-024 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-025 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | unresolved_for_later_governance | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-026 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | unresolved_for_AIP_4 | unresolved_for_later_governance | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-027 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | unresolved_for_AIP_4 | unresolved_for_later_governance | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-028 | unresolved_for_later_governance | unresolved_for_later_governance | prohibited | unresolved_for_later_governance | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | allowed | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | unresolved_for_later_governance | prohibited | prohibited | prohibited | prohibited |
| ACTION-029 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | allowed | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | unresolved_for_later_governance | prohibited | prohibited | prohibited | prohibited |
| ACTION-030 | unresolved_for_later_governance | unresolved_for_later_governance | prohibited | unresolved_for_later_governance | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | unresolved_for_later_governance | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | unresolved_for_later_governance | prohibited | unresolved_for_later_governance | unresolved_for_later_governance | prohibited |

### ACTION-031 through ACTION-040

| Action | ROLE-001 | ROLE-002 | ROLE-003 | ROLE-004 | ROLE-005 | ROLE-006 | ROLE-007 | ROLE-008 | ROLE-009 | ROLE-010 | ROLE-011 | ROLE-012 | ROLE-013 | ROLE-014 | ROLE-015 | ROLE-016 | ROLE-017 | ROLE-018 | ROLE-019 | ROLE-020 | ROLE-021 | ROLE-022 | ROLE-023 | ROLE-024 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACTION-031 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | unresolved_for_later_governance | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | unresolved_for_later_governance | prohibited | prohibited | prohibited | prohibited |
| ACTION-032 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | unresolved_for_later_governance | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-033 | prohibited | prohibited | unresolved_for_AIP_3 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | unresolved_for_later_governance | unresolved_for_later_governance | prohibited | future | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-034 | not_applicable | not_applicable | not_applicable | not_applicable | not_applicable | not_applicable | prohibited | not_applicable | not_applicable | not_applicable | not_applicable | not_applicable | not_applicable | not_applicable | not_applicable | not_applicable | unresolved_for_later_governance | unresolved_for_later_governance | prohibited | not_applicable | not_applicable | prohibited | prohibited | not_applicable |
| ACTION-035 | not_applicable | not_applicable | not_applicable | not_applicable | not_applicable | not_applicable | prohibited | not_applicable | not_applicable | not_applicable | not_applicable | not_applicable | not_applicable | not_applicable | not_applicable | not_applicable | prohibited | unresolved_for_later_governance | unresolved_for_later_governance | not_applicable | not_applicable | prohibited | prohibited | not_applicable |
| ACTION-036 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-037 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-038 | unresolved_for_later_governance | unresolved_for_later_governance | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | not_applicable | not_applicable | not_applicable | prohibited | prohibited | prohibited | unresolved_for_later_governance | future | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-039 | unresolved_for_AIP_3 | unresolved_for_AIP_3 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited |
| ACTION-040 | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | prohibited | allowed | prohibited | prohibited | prohibited |

### Allowed-cell accepted-evidence trace

`allowed` is architecture-level permission, not implementation evidence. Each
allowed cell traces to an accepted repository input:

| Allowed cell | Accepted evidence |
| --- | --- |
| ACTION-001 / ROLE-002 | The accepted [product contract](../product/product-contract.md) assigns agreement proposal to the provider. |
| ACTION-002 / ROLE-001 | The accepted product contract assigns controlled-principal funding to the client. |
| ACTION-004 / ROLE-002 | The accepted product contract permits the provider to propose a claim and permits provider/submitter overlap. |
| ACTION-004 / ROLE-003 | The accepted product contract and [owner decision record](../product/owner-decision-record-2026-08-27.md) permit an authorized claim submitter to propose eligible claims. |
| ACTION-005 / ROLE-003 | The accepted owner decision record permits an authorized claim submitter to cancel eligible claims. |
| ACTION-006 / ROLE-001 | The accepted product contract assigns bilateral approval to the client. |
| ACTION-007 / ROLE-001 | The accepted product contract assigns bilateral rejection to the client. |
| ACTION-008 / ROLE-001 | The accepted product contract assigns optimistic challenge to the client. |
| ACTION-009 / ROLE-009 | The accepted product contract makes an eligible uncontested claim permissionlessly finalizable without caller discretion. |
| ACTION-028 / ROLE-012 | The accepted product contract makes the private source authoritative for private service records under later access rules. |
| ACTION-029 / ROLE-012 | The accepted product contract makes the private source authoritative for private service-record creation and correction. |
| ACTION-040 / ROLE-021 | Repository [ADR governance](../decisions/README.md) and accepted owner gates assign explicit architecture-decision authority to the project owner. |

The two `future` cells route fee sponsorship and adapter-originated fee payment
to ADR-0019 and AIP-6/AIP-7 through their action and role records. Every
unresolved cell likewise names its later owner in the corresponding records.

## 6. Financial-discretion records

Every action whose inventory field “Financial effect” is not `none` has one
record below, including prohibited and indirect actions.

| Action ID | Financial effect | Eligibility chooser | Amount chooser | Destination chooser | Caller discretion | Authoritative constraint | Theft | Denial | Logic replacement | Required negative-authority tests | Later owner | Current status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACTION-002 | Exact funding | Later agreement state/client role | Accepted agreement total | Later agreement vault | Authorize/refuse exact funding | Agreement, mint, token/account rules | yes if checks fail | yes | no | wrong client, amount, mint, destination, duplicate funding | AIP-3/4 | Accepted product permission; enforcement deferred |
| ACTION-004 | Claim amount intent only | Later claim eligibility | Submitter proposes units; amount derives from unit price | Fixed provider destination; no release | Quantity within bounds only | Agreement units, price, liability, one-claim rule | no direct | yes | no | submitter release/redirection/admin/resolution denied | AIP-3/4 | Accepted narrow permission |
| ACTION-005 | Cancels intent only | Later claim state | none | none | Eligible cancellation only | Finalized claim/agreement state | no | yes | no | ineligible/late/wrong-role cancellation denied | AIP-3 | Accepted narrow permission; exact rule deferred |
| ACTION-006 | State-derived provider release | Later bilateral claim state/client | Claim amount only | Fixed provider destination | Binary approve/refuse | Agreement/claim state and liability | yes if amount/destination mutable | yes | no | provider self-approval and all alternate roles denied | AIP-3/4 | Accepted product right; enforcement deferred |
| ACTION-007 | Prevents payout | Later bilateral claim state/client | none | none | Binary reject | Finalized claim state | no | yes | no | wrong-role rejection denied | AIP-3 | Accepted product right; next state deferred |
| ACTION-008 | Prevents optimistic payout pending resolution | Later optimistic state/deadline/client | none | none | Binary challenge | Confirmation mode and claim state | no | yes | no | wrong-role/out-of-window challenge denied | AIP-3 | Accepted product right; timing deferred |
| ACTION-009 | State-derived provider release | Later state/deadline only | Program state | Fixed provider destination | Submit only | Claim/agreement state and liability | no caller theft | spam/delay | no | caller amount/destination/result/eligibility inputs denied | AIP-3/4 | Accepted permissionless property; enforcement deferred |
| ACTION-010 | Bounded payout/refund outcome | Challenged state/configured resolver | Later binary result derives amount | Fixed provider/client destinations | Binary bounded result only | Agreement/claim state and controlled liability | bounded wrong outcome | yes | no | arbitrary amount/destination/terms and wrong resolver denied | ADR-0005/0010, AIP-3/4 | Proposed; exact outcome unresolved |
| ACTION-011 | Later timeout exit | Later timeout/state rule | Program state | Later bound destination | Submit only | Finalized state and ADR-0010 | unknown until outcome selected | yes | no | caller-selected result/amount/destination/eligibility denied | ADR-0010, AIP-3 | Unknown critical liveness decision |
| ACTION-012 | Refund of eligible liability | Later expiry/refund state | Controlled refundable liability | Fixed client destination | Submit only | Package Vault state/liability | yes if amount/destination mutable | yes | no | admin/provider/caller redirection and raw-balance refund denied | AIP-3/4 | Accepted outcome; exact exit deferred |
| ACTION-013 | Proven surplus only | Later accounting/state | Raw balance minus controlled liability under accepted formula | Later fixed recovery destination | No amount/destination choice | Separate SPL balance and Package Vault liability | critical if principal misclassified | yes | no | generic withdrawal, raw-balance-as-surplus, arbitrary destination denied | AIP-4, ADR-0012 | Unresolved |
| ACTION-014 | Terminal claim closure and any later account/rent disposition | Later terminal claim state only | Later state-derived close amount, if any | Later authority-bound destination | Submit eligible close only | Finalized terminal claim state and AIP-4 account rules | yes if premature closure or destination substitution were possible | yes | no | nonterminal, wrong-role, amount, and destination choices denied | AIP-3/4 | Closure and rent effects unresolved |
| ACTION-015 | Terminal agreement closure and any later account/rent disposition | Later terminal agreement state with all liabilities resolved | Later state-derived close amount, if any | Later authority-bound destination | Submit eligible close only | Finalized terminal agreement state, zero controlled liability, and AIP-4 account rules | yes if liabilities could be bypassed or destination substituted | yes | no | nonterminal, remaining-liability, wrong-role, amount, and destination choices denied | AIP-3/4 | Closure and rent effects unresolved |
| ACTION-016 | Denies future obligations | Later pause configuration | none | none | Bounded toggle if accepted | Existing liabilities/bounded exits remain protected | no direct | yes | no | principal withdrawal, exit pause, resolution, redirection denied | AIP-4, ADR-0011 | Proposed; mechanics unresolved |
| ACTION-017 | Restores future operations | Later pause state | none | none | Bounded toggle if accepted | Later pause policy | no direct | yes | no | economics/settlement mutation denied | AIP-4, ADR-0011 | Proposed; mechanics unresolved |
| ACTION-018 | Alters future defaults only | Future agreement creation | Later bounded default fields | No existing destination change | Bounded config if accepted | Accepted product constraints and AIP-4 fields | indirect future risk | yes | no | existing agreement changes and principal powers denied | AIP-4 | Proposed; fields unresolved |
| ACTION-019 | Changes the pending future administrator identity only | Later active-administrator/configuration eligibility | none | Pending-administrator address, not a financial destination | Bounded nomination only | Finalized administrator configuration and two-step recommendation | no direct | yes | no | wrong initiator, immediate activation, and implied financial powers denied | AIP-4 | Two-step rotation recommendation; mechanics unresolved |
| ACTION-020 | Changes the active future administrator identity only | Later pending-administrator acceptance eligibility | none | Active-administrator configuration, not a financial destination | Bounded acceptance only | Finalized pending configuration and proof of control under later rules | no direct | yes | no | wrong acceptor, absent pending state, and implied financial powers denied | AIP-4 | Two-step rotation recommendation; mechanics unresolved |
| ACTION-021 | Would redefine existing economics | none | none | none | none | Existing accepted agreement | critical | critical | no | every role denied; immutability tests | AIP-3/4 | Prohibited |
| ACTION-022 | Would redirect payout | none | State-bound only | Fixed provider | none | Agreement/claim state | critical | critical | no | every caller-selected payout destination denied | AIP-3/4 | Prohibited |
| ACTION-023 | Would redirect refund | none | State-bound only | Fixed client | none | Agreement/refund state | critical | critical | no | every caller-selected refund destination denied | AIP-3/4 | Prohibited |
| ACTION-024 | Generic principal seizure | none | none | none | none | Conservation/liability invariant | critical | critical | no | administrator and every role generic withdrawal denied | AIP-3/4 | Prohibited |
| ACTION-025 | Establishes logic that may later govern controlled value | Later deployment authorization before any accepted use | Indirectly encoded by the authorized artifact | Indirectly encoded by the authorized artifact | Publish only an independently authorized artifact | Program identity, artifact provenance, owner gates, and deployment authorization | critical if substituted logic is later trusted with value | yes | establishes logic | unauthorized deployer, program identity, artifact hash/provenance, and byte-substitution tests | AIP-6/7 | Deployment authority unresolved; no current funds |
| ACTION-026 | Replaces all financial rules | Later upgrade governance/loader | Indirect total discretion through code | Indirect total discretion through code | Potential total logic replacement | ADR-0017/AIP-4/6/7 controls | critical | critical | yes | non-upgrade roles denied; provenance/authority/byte tests | ADR-0017, AIP-4/6/7 | Critical unresolved superuser |
| ACTION-027 | Changes future replacement authority | Later loader/governance | none direct | New upgrade-authority address only | Governance-specific | ADR-0017/AIP-4 | indirect critical | yes | controls logic replacement | admin/project-owner/party implication denied | ADR-0017, AIP-4/6/7 | Unresolved |
| ACTION-029 | No direct financial effect; private corrections may influence later intent | Private-source authority and access policy | none | none | Private-domain correction only | Source truth remains separate from Package Vault eligibility and authorization | no direct | yes through false/unavailable intent | no | source correction as direct payment eligibility or chain override denied | AIP-5 | Accepted private authority; access and intent controls unresolved |
| ACTION-030 | No direct financial effect; evidence may inform a bounded later decision | Later claim/party access eligibility | none | none | Read authorized evidence only | Private access policy; evidence does not set amount, destination, or eligibility | no direct | yes through evidence unavailability | no | reader financial authority and public disclosure denied | AIP-5 | Private access unresolved |
| ACTION-031 | No direct financial effect; false evidence may influence a bounded later decision | Later evidence-write policy | none | none | Write private evidence only | Evidence provenance/access rules and independently bounded settlement authority | no direct | yes through false/unavailable evidence | no | evidence write as release, redirection, or arbitrary outcome authority denied | AIP-5 | Private access and provenance unresolved |
| ACTION-033 | Potential transaction effect only with independent authorization | Program/signers, never adapter | Required role/state only | Agreement-bound only | Relay/submit only | Signed bytes and Package Vault rules | no direct if controls hold | yes | no | adapter signing/release/redirection/eligibility denied | AIP-3/5/6 | Future/unresolved |
| ACTION-036 | Would falsify settlement truth | none | none | none | none | Finalized Package Vault/SPL state | indirect via deception | yes | no | indexer/reconciler/read model/frontend override denied | ADR-0016 | Prohibited |
| ACTION-038 | Fee only | Runtime/sponsor policy | Network fee only | Platform fee destination | Pay/refuse fee | Required product signatures remain separate | no principal theft | yes | no | sponsor token/product authority denied | ADR-0019, AIP-6/7 | Fee payer fact accepted; sponsor future |
| ACTION-039 | Direct token movement | Token program plus Package Vault state | Agreement/state-derived | Vault/provider/client bound destination | Separately authorized signing only | SPL authority and later account rules | critical | yes | no | submitter/resolver/admin/sponsor/operational/project-owner/upgrade-role token authority denied | AIP-3/4 | Exact mechanics unresolved |
| ACTION-040 | No direct financial effect; documentation can govern later architecture authorization only | Project-owner repository decision gate | none | none | Accept, reject, defer, or amend documentation only | Repository governance; separate later implementation and chain authority | no direct | yes through governance delay or drift | no direct; cannot deploy or upgrade | documentation approval as chain, deployment, or fund authority denied | AIP-2C and later phase gates | Accepted social-governance authority; no chain authority |

## 7. Explicit negative authorities

| Role or surface | Explicit negative authority |
| --- | --- |
| Provider | Cannot approve its own bilateral claim or resolve a challenged claim. |
| Claim submitter | Cannot approve, reject, challenge, resolve, release, redirect, administer, or receive authority solely from submitter status. |
| Resolver | Cannot alter parties, amount, mint, unit price, total units, or destinations. |
| Protocol administrator | Cannot withdraw principal or redirect provider payout/client refund; is not resolver or upgrade authority by implication. |
| Frontend | Cannot authorize funds. |
| RPC | Cannot authorize funds. |
| Indexer | Cannot authorize funds or override finalized state. |
| Reconciler | Cannot authorize funds or mutate the state it compares. |
| Read model | Cannot authorize funds or override finalized state. |
| Source platform | Cannot authorize funds. |
| Adapter | Cannot authorize or release funds. |
| Webhook | Cannot authorize funds. |
| Fee sponsor | Cannot replace required signatures or token/product authority. |
| Project owner | Cannot move funds by approving documentation. |
| Upgrade authority | Has no ordinary agreement permission by virtue of the role. |
| Permissionless caller | Cannot select result, amount, destination, policy, or eligibility. |

## 8. Role-overlap and separation analysis

Address checks can enforce same-address inequality only. They cannot prove
controller/beneficial-owner independence, neutrality, absence of collusion, or
non-custodial control. Distinct multisig addresses may share signers, and
distinct custodial addresses may share one custodian.

| Pair or group | Status | Reason | Financial risk | Liveness risk | Privacy and linkability effect | What address checks can enforce | What address checks cannot enforce | Common-controller risk | Custodial-control risk | Later owner | Owner decision required |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Client / Provider | accepted_prohibited | Accepted `client != provider`. | Prevents one address from holding both ordinary party powers. | Separate keys can add loss/friction. | Two public role addresses increase linkage. | Different public keys. | Separate humans/owners/controllers or non-collusion. | High residual. | High residual. | AIP-3 enforcement | No for minimum inequality; yes for broader controller policy. |
| Provider / Claim submitter | accepted_allowed | Accepted provider may equal submitter. | Narrow submitter adds no release power. | Reduces key/availability burden. | Same role linkage is explicit. | Same/different address configuration. | Controller independence if distinct. | Accepted overlap. | Accepted overlap. | AIP-3 | No. |
| Client / Claim submitter | unresolved | No accepted rule; combined intent/client-response risk needs owner review. | Could combine proposal/cancellation with client rights but still no release by submitter alone. | May reduce keys. | More behavioral linkage. | Any later same/different-address rule. | Real-world control/intent. | High. | High. | ADR-0007/AIP-3 | Yes. |
| Provider / Resolver | accepted_prohibited | Accepted resolver inequality. | Reduces self-serving bounded resolution. | More dependency/key burden. | Distinct public roles remain linkable. | Different addresses. | Neutrality/non-collusion. | High residual. | High residual. | AIP-3 | No for address rule. |
| Client / Resolver | accepted_prohibited | Accepted resolver inequality. | Reduces self-serving bounded resolution. | More dependency/key burden. | Distinct public roles remain linkable. | Different addresses. | Neutrality/non-collusion. | High residual. | High residual. | AIP-3 | No for address rule. |
| Claim submitter / Resolver | accepted_prohibited | Accepted resolver inequality. | Keeps intent separate from resolution. | More dependency/key burden. | Separate activity is public. | Different addresses. | Independent controller. | High residual. | High residual. | AIP-3 | No for address rule. |
| Resolver / Protocol administrator | accepted_prohibited | Accepted reciprocal inequality. | Keeps bounded resolution separate from policy/admin. | More operational keys. | Public authority relation is linkable. | Different addresses. | Separate controllers or absence of collusion. | Critical residual. | Critical residual. | AIP-3/AIP-4 | No for address rule. |
| Protocol administrator / Upgrade authority | unresolved | Admin does not imply upgrade power; further separation not accepted. | Combined control concentrates denial plus logic replacement. | Separation increases recovery burden. | More addresses reveal governance. | A later inequality only if accepted. | Controller independence. | Critical. | Critical. | ADR-0007/0017, AIP-4/7 | Yes. |
| Resolver / Upgrade authority | unresolved | Combined bounded decision and logic replacement is highly concentrated. | Upgrade power can bypass resolver bounds. | Separation adds key burden. | Public role linkage. | Address inequality if later accepted. | Controller independence. | Critical. | Critical. | ADR-0007/0017 | Yes. |
| Client or Provider / Upgrade authority | unresolved | Party plus total replacement can defeat ordinary separation. | Critical theft/denial risk. | Separate governance increases burden. | Links deployer/party activity. | Later address inequality only. | Common owner/custodian. | Critical. | Critical. | ADR-0007/0017, AIP-7 | Yes. |
| Project owner / Upgrade authority | unresolved | Repository decisions and chain replacement are distinct domains. | Concentrates social and chain governance. | Separation may slow fixes. | Public association/linkage. | Nothing without selected chain address mapping. | Real-world role composition. | Critical. | Critical. | ADR-0017, AIP-7 | Yes. |
| Frontend operator / Deployment operator | unresolved | Common control can combine signing deception with release substitution. | Indirect critical risk. | Common operation may simplify recovery but widen outage. | Aggregates user/release telemetry. | No current on-chain rule. | Operational independence. | High. | High. | AIP-6/7 | Yes before deployment. |
| Source-platform operator / Adapter operator | proposed_allowed | Operational overlap is acceptable if adapter remains intent-only and source stays independent. | No direct fund authority; false intent risk. | Common outage increases intent unavailability. | Increases private correlation/access. | No chain check. | Process/data separation. | High. | High. | AIP-5 | AIP-2C accepts proposal; AIP-5 defines controls. |
| Indexer operator / Reconciliation operator | unresolved | Separation can improve detection; overlap can simplify rebuild. | No direct fund mutation, but false status risk. | Separation adds dependencies. | Shared public aggregation. | No chain check. | Detective independence. | High. | Medium. | ADR-0016, AIP-6/7 | Yes later. |
| Fee sponsor / Transaction submitter | proposed_allowed | Fee payment/submission may combine without product authority. | Censorship/correlation, no principal discretion. | Common role may improve or reduce availability. | Fee payer and submitter are public/linkable. | Transaction metadata only. | Beneficial owner/motive. | Medium. | Medium. | ADR-0019, AIP-6/7 | Later sponsorship decision. |
| One multisig controlling multiple logical roles | unresolved | Different multisig addresses may share signers/quorum. | Can defeat practical separation, including upgrade/admin. | Quorum loss can disable several roles. | Signer sets may reveal linkage where public. | Only distinct authority addresses. | Shared signers/controller decisions. | Critical. | Critical. | ADR-0017, AIP-7 | Yes. |
| One custodian controlling multiple role addresses | unresolved | Distinct addresses may share one signing/censorship/recovery provider. | Combined compromise can exercise multiple roles. | Custodian outage affects all roles. | Custodian can correlate all activity. | Different addresses only. | Common custody/controller. | Critical. | Critical. | ADR-0007, AIP-6/7 | Yes. |

No additional mandatory address inequality is introduced. The complete
accepted set remains:

```text
client != provider

provider may equal claim_submitter

resolver != client
resolver != provider
resolver != claim_submitter
resolver != protocol_administrator

protocol_administrator != resolver
```

## 9. Authority lifecycle and rotation

### Protocol administrator

- **Establishment point:** Future protocol configuration; not established now.
- **Proposed source of truth:** Finalized program configuration.
- **Mutability:** Proposed rotatable under later rules.
- **Current active powers:** None accepted.
- **Proposed future powers:** Bounded future defaults/safety only; no principal/resolution/upgrade implication.
- **Rotation initiator:** Active administrator under recommendation.
- **Rotation acceptor:** Pending administrator.
- **One-step or two-step recommendation:** Two-step recommended, not implemented.
- **Effect on existing agreements:** MUST NOT be assumed; AIP-4 decides.
- **Public visibility:** Authority and rotation would be public.
- **Compromise effect:** Denial/future-policy abuse within accepted bounds.
- **Lost-key effect:** Administration/recovery may stall.
- **Recovery assumption:** None.
- **Revocation assumption:** Later AIP-4 rule only.
- **AIP-2 boundary:** Logical role, least privilege, and negative authority only.
- **Later enforcement owner:** AIP-4, ADR-0011, and AIP-7.
- **Current status:** Proposed/unresolved.
- **Evidence classification:** RECOMMENDATION.

### Pending protocol administrator

- **Establishment point:** Later accepted rotation initiation.
- **Proposed source of truth:** Finalized pending-authority configuration.
- **Mutability:** Candidate can be replaced/canceled only under later rules.
- **Current active powers:** None.
- **Proposed future powers:** Accept rotation after proving control.
- **Rotation initiator:** Active administrator.
- **Rotation acceptor:** Pending address/controller.
- **One-step or two-step recommendation:** Second step of two-step process.
- **Effect on existing agreements:** None before activation; post-activation effect unresolved.
- **Public visibility:** Pending address would be public.
- **Compromise effect:** May capture future admin role if checks fail.
- **Lost-key effect:** Rotation stalls.
- **Recovery assumption:** Cancel/restart only if later rule permits.
- **Revocation assumption:** No active power to revoke before acceptance.
- **AIP-2 boundary:** No active power before acceptance.
- **Later enforcement owner:** AIP-4 and AIP-7.
- **Current status:** Recommended concept only.
- **Evidence classification:** RECOMMENDATION.

### Agreement resolver

- **Establishment point:** Agreement-specific proposal/funding under later state design.
- **Proposed source of truth:** Finalized agreement resolver field.
- **Mutability:** Changing an existing agreement's resolver MUST NOT be assumed.
- **Current active powers:** No implemented power; accepted dedicated role premise.
- **Proposed future powers:** Bounded challenged-claim result only.
- **Rotation initiator:** Unresolved.
- **Rotation acceptor:** Unresolved.
- **One-step or two-step recommendation:** No recommendation until liveness/threat scenarios.
- **Effect on existing agreements:** Resolver selection is agreement-specific; no automatic replacement.
- **Public visibility:** Resolver address and activity public.
- **Compromise effect:** Wrong bounded outcome/evidence misuse.
- **Lost-key effect:** Challenged-claim liveness failure.
- **Recovery assumption:** Timeout/exit unresolved; replacement not assumed.
- **Revocation assumption:** Unresolved.
- **AIP-2 boundary:** Separation and claim-bounded negative authority.
- **Later enforcement owner:** ADR-0005, ADR-0010, AIP-3, AIP-5, and AIP-7.
- **Current status:** Accepted premise; detailed lifecycle unresolved.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### Claim submitter

- **Establishment point:** Agreement-specific configuration under later state design.
- **Proposed source of truth:** Finalized agreement claim-submitter field.
- **Mutability:** Rotation remains unresolved.
- **Current active powers:** Accepted proposal/cancellation premise only; no implementation.
- **Proposed future powers:** Exact eligible proposal/cancellation.
- **Rotation initiator:** Unresolved.
- **Rotation acceptor:** Unresolved.
- **One-step or two-step recommendation:** Deferred.
- **Effect on existing agreements:** No change is assumed.
- **Public visibility:** Submitter address/activity public.
- **Compromise effect:** False/canceled intent; no release/redirection.
- **Lost-key effect:** New claims/cancellation may be unavailable.
- **Recovery assumption:** None.
- **Revocation assumption:** AIP-3/AIP-4 decision later.
- **AIP-2 boundary:** Narrow capability and explicit non-authority.
- **Later enforcement owner:** ADR-0007, AIP-3, AIP-5, and AIP-7.
- **Current status:** Accepted premise; rotation unresolved.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### Upgrade authority

- **Establishment point:** Loader/deployment rules if authority is retained.
- **Proposed source of truth:** Finalized loader/program authority state plus verified deployment evidence.
- **Mutability:** Retain/rotate/revoke/immutability all unresolved.
- **Current active powers:** None in BumpBox; no program deployed.
- **Proposed future powers:** Potential total logic replacement only.
- **Rotation initiator:** Later governance.
- **Rotation acceptor:** Later governance.
- **One-step or two-step recommendation:** Deferred to ADR-0017/AIP-4.
- **Effect on existing agreements:** Potentially all logic; this is the critical risk.
- **Public visibility:** Authority address public; controller/quorum may be unknown.
- **Compromise effect:** Total logic replacement.
- **Lost-key effect:** Fixes/rotation may be impossible.
- **Recovery assumption:** MUST NOT be assumed.
- **Revocation assumption:** Exact revocation/immutability later.
- **AIP-2 boundary:** Separate superuser role and no ordinary principal permission.
- **Later enforcement owner:** ADR-0017, AIP-4, AIP-6, and AIP-7.
- **Current status:** Critical unresolved future role.
- **Evidence classification:** EXTERNAL_SOURCE_FACT.

### Deployment operator

- **Establishment point:** Future release/deployment process.
- **Proposed source of truth:** Authorized release record and verified deployed identity/version.
- **Mutability:** Operational role can rotate under later process.
- **Current active powers:** None.
- **Proposed future powers:** Deploy only authorized artifact; no ordinary fund authority.
- **Rotation initiator:** Release governance.
- **Rotation acceptor:** Future operational process.
- **One-step or two-step recommendation:** Separation of artifact approval and deployment recommended.
- **Effect on existing agreements:** None without upgrade authority; deployment/upgrade may affect all if combined.
- **Public visibility:** Deployment identity/evidence public where practical.
- **Compromise effect:** Artifact substitution/denial; logic replacement only with authority path.
- **Lost-key effect:** Release blocked.
- **Recovery assumption:** Later operational procedure only.
- **Revocation assumption:** AIP-6/AIP-7.
- **AIP-2 boundary:** Operational, not ordinary financial authority.
- **Later enforcement owner:** AIP-6 and AIP-7.
- **Current status:** Future.
- **Evidence classification:** INFERENCE.

### Fee sponsor

- **Establishment point:** Per transaction or future sponsorship policy.
- **Proposed source of truth:** Signed transaction/fee-payer field and sponsor records for their own policy.
- **Mutability:** Sponsor may change without changing agreement authority.
- **Current active powers:** No sponsor selected.
- **Proposed future powers:** Pay/submit fee only.
- **Rotation initiator:** Operational/user choice later.
- **Rotation acceptor:** Alternate payer.
- **One-step or two-step recommendation:** not_applicable.
- **Effect on existing agreements:** None to product authority.
- **Public visibility:** Fee payer public.
- **Compromise effect:** Censorship, delay, correlation, fee loss.
- **Lost-key effect:** Sponsor unavailable; required role signatures unaffected.
- **Recovery assumption:** Alternate payer may be possible later.
- **Revocation assumption:** Stop sponsorship; no agreement mutation.
- **AIP-2 boundary:** Fee only, never token/product authority.
- **Later enforcement owner:** ADR-0019, AIP-6, and AIP-7.
- **Current status:** Stretch/future.
- **Evidence classification:** EXTERNAL_SOURCE_FACT.

### Adapter operator

- **Establishment point:** Synthetic demo or separately authorized future integration.
- **Proposed source of truth:** Adapter configuration for its processing only; source owns source revisions.
- **Mutability:** Operator may rotate under AIP-5 without rewriting settlement.
- **Current active powers:** None implemented.
- **Proposed future powers:** Authenticate/minimize/emit intent and reconcile processing.
- **Rotation initiator:** Future integration governance.
- **Rotation acceptor:** Future operational process.
- **One-step or two-step recommendation:** Deferred.
- **Effect on existing agreements:** Cannot rewrite finalized settlement.
- **Public visibility:** Mostly off-chain; emitted transactions/intents may become linkable.
- **Compromise effect:** Drop/reorder/duplicate/alter intent or leak data.
- **Lost-key effect:** Adapter unavailable; source remains independent.
- **Recovery assumption:** Replay/reconcile under AIP-5.
- **Revocation assumption:** Revoke credentials/stop adapter later.
- **AIP-2 boundary:** Intent only and no financial authority.
- **Later enforcement owner:** AIP-5 and AIP-7.
- **Current status:** Future/synthetic concept.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### Indexer and reconciliation operator

- **Establishment point:** Future derived-system deployment.
- **Proposed source of truth:** Operator configuration for processing; finalized chain remains financial authority.
- **Mutability:** Handover/rebuild may occur without settlement mutation.
- **Current active powers:** None implemented.
- **Proposed future powers:** Index and mark own projection reconciled.
- **Rotation initiator:** Operational governance.
- **Rotation acceptor:** Future operator/process.
- **One-step or two-step recommendation:** Independent reconciliation review remains unresolved.
- **Effect on existing agreements:** None to authoritative state.
- **Public visibility:** Operator may be public; projections aggregate public metadata.
- **Compromise effect:** Misleading status/censorship/reconciliation suppression.
- **Lost-key effect:** Projection unavailable/stale; settlement continues.
- **Recovery assumption:** Rebuild from finalized state.
- **Revocation assumption:** Replace operator and rebuild; no financial mutation.
- **AIP-2 boundary:** Own projection/comparison only.
- **Later enforcement owner:** ADR-0016, AIP-6, and AIP-7.
- **Current status:** Proposed future function.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

## 10. Upgrade-authority allocation

- **ADR-0007 owns:** upgrade authority as a distinct logical role; potential
  total logic replacement; the inability of address separation to prove
  controller independence; and no ordinary agreement-principal permission.
- **ADR-0017 and AIP-4 own:** retain/revoke decision, controller/address
  arrangement, rotation/revocation, multisig/timelock requirements,
  immutability triggers, and interaction with pause/financial governance.
- **AIP-6 owns:** loader mechanics, deployment procedure, artifact provenance,
  deployment verification, and program identity/version evidence.
- **AIP-7 owns:** operational key custody, monitoring, incident response,
  release authorization, and production controls.
- **AIP-2B.4 may own:** measurable upgrade-compromise and authority-loss
  scenarios, without selecting governance.

## 11. Matrix invariants and validation rules

1. All 40 actions and 24 roles appear in the complete matrix; every one of the
   960 permission cells contains one allowed value and no prose.
2. Every `allowed` cell traces to the accepted owner/product inputs. It does not
   claim implementation.
3. Every `future`/unresolved cell has its owner in the relevant role/action
   record.
4. `not_applicable` never hides a security-relevant denial.
5. Administrator principal withdrawal and payout/refund redirection are
   prohibited.
6. Submitter release/redirection and resolver arbitrary amount/destination are
   prohibited.
7. Permissionless callers have no result, amount, destination, policy, or
   eligibility discretion.
8. Frontend, RPC, indexer, reconciler, read model, adapter, source platform,
   evidence store, fee sponsor, and project owner have no settlement-principal
   authority by virtue of those roles.
9. Upgrade authority is separate and has no ordinary agreement action; if
   retained, logic replacement is explicitly critical.
10. Exact instruction enforcement remains AIP-3; exact upgrade governance
    remains ADR-0017/AIP-4 or later.

## 12. Later-phase deferrals

- **AIP-2B.4:** measurable security/privacy/correctness/liveness/availability/
  usability, upgrade-compromise, and authority-loss scenarios.
- **AIP-3:** exact states, transitions, signers, accounts, guards, deadlines,
  timeout result, cancellation, permissionless eligibility, terminality, and
  role-enforcement tests.
- **AIP-4:** mint/vault/accounts, custody/liability/surplus, rent/closure,
  pause, administrator fields/rotation, upgrade retention/revocation, and
  account/event versions.
- **AIP-5:** source authentication, adapter schema/IDs/revisions/idempotency,
  evidence access, commitment/canonicalization/hash/nonce, and privacy model.
- **AIP-6:** wallet/signing/preview implementation, toolchain/framework,
  clients/infrastructure, loader, deployment, artifact provenance, and
  verification.
- **AIP-7:** operational custody, production multisig/timelock if selected,
  monitoring, incident response, security review, release authorization,
  mainnet/real-funds gates, and implementation authorization.

### Quality-verification routing

The [quality-attribute scenario specification](quality-attribute-scenarios.md)
owns measurable coverage and later-verification routing for this authority
inventory:

- financial and logic-replacement `ACTION-*` records route to `SEC-QS-001`
  through `SEC-QS-006`, `COR-QS-007` through `COR-QS-010`, `GOV-QS-004`,
  `FIT-011`, `FIT-031`, and `FIT-032`;
- all 12 accepted `allowed` cells route through the quality source-coverage
  matrix and `FIT-009`;
- unresolved financial cells route through the same coverage matrix,
  `FIT-010`, their scenario blockers, and their later owners;
- negative authorities route to `SEC-QS-001` through `SEC-QS-005` and
  `FIT-012` through `FIT-015`;
- overlap/controller risks route to `SEC-QS-003`, `SEC-QS-006`,
  `SEC-QS-008`, `OPS-QS-002`, and `FIT-040`; and
- lifecycle/loss risks route to `REL-QS-009`, `REL-QS-010`, `OPS-QS-005`,
  and `FIT-038`.

These links do not alter a `ROLE-*` or `ACTION-*` record, any of the 960
permission cells, permission totals, financial-discretion records, negative
authorities, overlap dispositions, or lifecycle records.

## 13. AIP-2C acceptance criteria

AIP-2C may accept this specification only if all role/action records, matrix
cells, financial-discretion records, negative authorities, overlap records, and
nine lifecycles are complete and mutually consistent; no new inequality is
silently introduced; controller/custodial limits remain explicit; submitter,
resolver, administrator, permissionless, and operational powers remain bounded;
upgrade authority is visible as a separate superuser; and all exact mechanisms
remain deferred.

Acceptance also requires consistency with the [trust model](trust-model.md),
[source-of-truth matrix](source-of-truth-matrix.md),
[on-chain/off-chain boundary](onchain-offchain-boundary.md), and proposed
[ADR-0007](../decisions/ADR-0007-role-separation.md). No acceptance is inferred
from silence or this staged draft.

## 14. Sources and references

- [Accepted owner decision record](../product/owner-decision-record-2026-08-27.md)
- [Accepted product contract](../product/product-contract.md)
- [Accepted MVP and non-goals](../product/mvp-and-non-goals.md)
- [Accepted terminology](../product/terminology.md)
- [Proposed stakeholders and concerns](stakeholders-and-concerns.md)
- [Proposed trust model](trust-model.md)
- [Proposed source-of-truth matrix](source-of-truth-matrix.md)
- [Proposed on-chain/off-chain boundary](onchain-offchain-boundary.md)
- [Proposed ADR-0006](../decisions/ADR-0006-protocol-and-backend-boundary.md)
- [ADR governance](../decisions/README.md)

Official signer, account, CPI/PDA, SPL Token, transaction, RPC, upgrade, fee-
payer, and Wallet Standard facts are reused from the completed AIP-2B.3A
read-only discovery and the existing AIP-2B.2 official source registry. They
were not re-accessed on 2026-08-29. The links and limitations are catalogued in
the [trust-model sources](trust-model.md#17-sources-and-references); none
establishes an implemented BumpBox control.
