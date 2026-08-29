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

# BumpBox Trust Model

## 1. Purpose and status

This proposed specification defines the context-level trust vocabulary,
protected assets, trust zones, trust boundaries, privileged actors, abuse
cases, and residual trust risks for BumpBox. If accepted in AIP-2C, it will be
authoritative for those subjects. It does not accept ADR-0006 or ADR-0007 and
does not authorize implementation.

This document is not authoritative for exact states, transitions, instruction
signers or accounts, PDA authorities, deadlines, resolver-timeout outcomes,
account layouts, custody or accounting equations, token CPI behavior, pause
mechanics, upgrade-governance implementation, commitment encoding, adapter
schemas, infrastructure technology, or production key custody. Those matters
remain assigned to later phases.

## 2. Trust vocabulary

**actor** — A human, organization, service, program, or operational system
capable of initiating, receiving, observing, or affecting an action.

**logical role** — A named bundle of purpose, capabilities, prohibitions, and
obligations. It is not automatically one person, key, address, wallet,
custodian, or beneficial owner.

**address** — A public on-chain identifier. Different addresses prove address
inequality only.

**signer** — An address whose valid signature is required over transaction-
message bytes.

**key controller** — The person, organization, wallet, custodian, or automation
that can cause a signature to be produced.

**beneficial owner** — The real-world person or organization ultimately
controlling or benefiting from a logical role. A public address does not prove
this identity.

**authority** — Recognized power to decide, mutate, attest, or govern a fact or
action within a defined domain.

**capability** — What an actor or system can technically attempt.

**permission** — What accepted or proposed architecture permits an actor to do.

**privilege** — A capability unavailable to ordinary actors that can affect
protected assets.

**financial authority** — Any ability to choose an amount, choose a
destination, establish settlement eligibility, prevent a bounded financial
exit, or replace logic governing controlled value.

**policy authority** — Power to determine protocol rules or future defaults.

**administrative authority** — Bounded configuration or safety authority. It
does not imply principal withdrawal, dispute resolution, or upgrade authority.

**deployment authority** — Power to publish, replace, or bind executable
artifacts, deployment identity, or program version.

**observation authority** — Authority only over the observation or response
produced by an observer.

**reconciliation authority** — Authority to record whether a derived
projection agrees with finalized authoritative state. It cannot mutate that
state.

**private-data authority** — Authority to create, correct, disclose, retain, or
delete private-domain records under later accepted access rules.

**trust assumption** — A dependency on an actor or system behaving within
stated bounds where architecture cannot fully enforce that behavior.

**trust boundary** — A crossing where authentication, authorization,
integrity, confidentiality, replay, availability, or authority changes.

**trust zone** — A region sharing materially similar control and trust
assumptions.

**superuser** — A role whose compromise can override multiple ordinary
controls, particularly through logic replacement or broad policy control.

**separation of duties** — Division of conflicting capabilities so one logical
role cannot unilaterally complete a protected action.

**least privilege** — Granting only the minimum capability required for a
specific role and action.

**fail closed** — Refusing an action or preserving unknown or unavailable
status when required authority, validation, or evidence is missing.

**permissionless caller** — Any caller allowed to submit a deterministic
eligible transition without amount, destination, eligibility, or policy
discretion.

**compromise** — Loss of expected confidentiality, integrity, availability, or
control.

**collusion** — Coordinated behavior by nominally separate actors that defeats
an independence assumption.

**custodial control** — A third party's practical ability to sign for, censor,
recover, or correlate one or more role addresses.

The proposed model preserves these conclusions:

1. A key is not a human identity, and a public address is not a verified real-
   world actor.
2. A signature proves key authorization for signed bytes. It does not prove
   comprehension, informed consent, beneficial ownership, service truth,
   policy correctness, or resolver neutrality.
3. Address inequality does not prove separate humans, separate beneficial
   owners, independent controllers, neutrality, non-collusion, or non-
   custodial control.
4. Observation authority is not settlement authority.
5. Permissionless submission grants no amount, destination, eligibility, or
   policy discretion.
6. Resolver authority remains claim-bounded and MUST NOT include arbitrary
   amount or destination discretion.
7. Retained upgrade authority is a critical potential superuser.

## 3. Protected assets

The record heading supplies the Asset ID and Asset name. Every other required
field appears in each record.

### ASSET-001 — Controlled client principal

- **Proposed authority or owner:** Finalized Package Vault settlement state, if the proposed boundary is accepted.
- **Confidentiality requirement:** Public amount and custody metadata; private service meaning MUST remain off chain.
- **Integrity requirement:** Critical; principal MUST remain distinct from raw token balance and surplus.
- **Availability requirement:** High; every funded state requires a later-proven bounded exit.
- **Financial criticality:** Critical.
- **Privacy criticality:** Medium because amount, mint, parties, and timing are linkable.
- **Primary threat actors:** Compromised parties, resolver, administrator, upgrade authority, hostile signing surfaces, and faulty settlement logic.
- **Trust boundaries crossed:** TB-004, TB-007, TB-010, and TB-011.
- **Existing accepted controls:** Exact funding, controlled-liability conservation, no administrator withdrawal, and prototype-only assets are accepted product constraints.
- **Existing proposed controls:** Package Vault is the sole proposed settlement authority; supporting systems have explicit negative authority.
- **Unresolved controls:** Exact custody, accounts, accounting, exits, signers, and state guards.
- **Recovery assumptions:** No recovery is assumed beyond later-proven authorized release, refund, or migration paths.
- **Residual risk:** Incorrect or replaced logic could misallocate or lock all controlled value.
- **Later owning phase or ADR:** AIP-3, AIP-4, ADR-0010, ADR-0011, ADR-0012, and ADR-0017.
- **Evidence classification:** ACCEPTED_REQUIREMENT.
- **Current status:** Protected requirement; enforcement not designed or implemented.

### ASSET-002 — Provider payout entitlement

- **Proposed authority or owner:** Finalized claim and agreement state in Package Vault under later-accepted policy.
- **Confidentiality requirement:** Public recipient and amount; private delivery content remains off chain.
- **Integrity requirement:** Critical; entitlement MUST derive from eligible settlement state exactly once.
- **Availability requirement:** High; eligible payout needs a bounded submission path.
- **Financial criticality:** Critical.
- **Privacy criticality:** Medium due payout and relationship correlation.
- **Primary threat actors:** Client, submitter, resolver, administrator, upgrade authority, and misleading frontend.
- **Trust boundaries crossed:** TB-004, TB-006, TB-008, and TB-011.
- **Existing accepted controls:** Provider may not self-approve a bilateral claim or resolve a challenged claim.
- **Existing proposed controls:** Amount and destination are state-bound; permissionless submission adds no discretion.
- **Unresolved controls:** Exact eligibility, finalization, timeout, and transfer enforcement.
- **Recovery assumptions:** Recovery relies on later-defined retry, reconciliation, and bounded exit rather than an off-chain override.
- **Residual risk:** Resolver error, liveness failure, or malicious upgrade may deny or misdirect entitlement.
- **Later owning phase or ADR:** AIP-3, AIP-4, ADR-0004, ADR-0005, ADR-0010, and ADR-0017.
- **Evidence classification:** ACCEPTED_REQUIREMENT.
- **Current status:** Protected requirement; exact realization deferred.

### ASSET-003 — Client refund entitlement

- **Proposed authority or owner:** Finalized Package Vault state under later-accepted exit rules.
- **Confidentiality requirement:** Public destination and amount; private reason remains off chain.
- **Integrity requirement:** Critical; refund MUST derive from controlled liability, not raw balance.
- **Availability requirement:** High; a bounded exit must remain provable for funded states.
- **Financial criticality:** Critical.
- **Privacy criticality:** Medium due public timing and relationship metadata.
- **Primary threat actors:** Provider, resolver, administrator, upgrade authority, and liveness failures.
- **Trust boundaries crossed:** TB-004, TB-007, TB-008, TB-010, and TB-011.
- **Existing accepted controls:** Unused controlled liability remains refundable under owner-accepted rules; no guaranteed refund is claimed.
- **Existing proposed controls:** Destination is agreement-bound and no administrator or caller may redirect it.
- **Unresolved controls:** Expiry, timeout, cancellation, pause, accounting, and terminality.
- **Recovery assumptions:** Recovery requires later-defined on-chain exit; applications cannot fabricate a refund.
- **Residual risk:** A missing liveness rule or logic replacement could delay or deny refund.
- **Later owning phase or ADR:** AIP-3, AIP-4, ADR-0010, ADR-0011, ADR-0012, and ADR-0017.
- **Evidence classification:** ACCEPTED_REQUIREMENT.
- **Current status:** Protected requirement; exact realization deferred.

### ASSET-004 — Agreement settlement state

- **Proposed authority or owner:** Finalized Package Vault agreement state.
- **Confidentiality requirement:** Public and linkable; MUST contain no private service content.
- **Integrity requirement:** Critical; derived views MUST NOT override it.
- **Availability requirement:** High for settlement and bounded exits.
- **Financial criticality:** Critical.
- **Privacy criticality:** Medium.
- **Primary threat actors:** Unauthorized signers, upgrade authority, faulty program logic, RPC/indexer deception, and reconciliation suppression.
- **Trust boundaries crossed:** TB-004, TB-007, TB-009, TB-010, TB-012, and TB-013.
- **Existing accepted controls:** Product invariants distinguish settlement from private service truth.
- **Existing proposed controls:** Finalized state is authoritative; events and projections are derived.
- **Unresolved controls:** Exact states, transitions, accounts, versioning, and signer rules.
- **Recovery assumptions:** Derived state can be rebuilt; authoritative mutation requires later-accepted program rules.
- **Residual risk:** Program or upgrade defects can corrupt financial truth.
- **Later owning phase or ADR:** AIP-3, AIP-4, ADR-0014, ADR-0016, and ADR-0017.
- **Evidence classification:** PROPOSED_ARCHITECTURE.
- **Current status:** Proposed authority pending AIP-2C.

### ASSET-005 — Claim settlement state

- **Proposed authority or owner:** Finalized Package Vault claim state.
- **Confidentiality requirement:** Public generic claim metadata only.
- **Integrity requirement:** Critical; one unresolved claim and bounded outcomes must be preserved.
- **Availability requirement:** High while value is claim-bound.
- **Financial criticality:** Critical.
- **Privacy criticality:** Medium due timing and dispute linkage.
- **Primary threat actors:** Claim submitter, resolver, parties, upgrade authority, and stale observers.
- **Trust boundaries crossed:** TB-006, TB-007, TB-008, TB-012, and TB-013.
- **Existing accepted controls:** Submitter is proposal/cancellation only; resolver is claim-bounded.
- **Existing proposed controls:** Current finalized state governs over events and projections.
- **Unresolved controls:** Exact claim states, challenge, cancellation, timeout, and terminality.
- **Recovery assumptions:** Later-defined transitions and bounded exits only; no manual database override.
- **Residual risk:** Ambiguous liveness or authorization can lock or misrelease value.
- **Later owning phase or ADR:** AIP-3, ADR-0004, ADR-0005, ADR-0008, ADR-0009, and ADR-0010.
- **Evidence classification:** PROPOSED_ARCHITECTURE.
- **Current status:** Proposed authority pending AIP-2C.

### ASSET-006 — Role and authority configuration

- **Proposed authority or owner:** Finalized relevant program state plus accepted repository decisions within their separate domains.
- **Confidentiality requirement:** Public addresses; controller and custody details may remain private or unknown.
- **Integrity requirement:** Critical; role substitution can alter protected actions.
- **Availability requirement:** High for authorization and rotation.
- **Financial criticality:** Critical.
- **Privacy criticality:** High for controller linkage.
- **Primary threat actors:** Administrator, upgrade authority, repository owner, custodian, and colluding controllers.
- **Trust boundaries crossed:** TB-008, TB-009, TB-010, and TB-016.
- **Existing accepted controls:** Minimum address inequalities and owner-gated decisions.
- **Existing proposed controls:** Complete authority matrix, explicit non-authorities, and separate upgrade role.
- **Unresolved controls:** Establishment, rotation, revocation, recovery, controller policy, and exact enforcement.
- **Recovery assumptions:** No role recovery is assumed without a later accepted lifecycle.
- **Residual risk:** Distinct addresses can share one controller or custodian.
- **Later owning phase or ADR:** ADR-0007, AIP-3, AIP-4, ADR-0017, and AIP-7.
- **Evidence classification:** PROPOSED_ARCHITECTURE.
- **Current status:** Proposed context-level model.

### ASSET-007 — Executable program logic

- **Proposed authority or owner:** Deployed program bytes and loader-governed identity when implementation is later authorized.
- **Confidentiality requirement:** Public artifact; release credentials remain secret.
- **Integrity requirement:** Critical; logic governs every financial rule.
- **Availability requirement:** Critical for settlement and exits.
- **Financial criticality:** Critical.
- **Privacy criticality:** Low for public bytes; high for release compromise metadata.
- **Primary threat actors:** Upgrade authority, deployment operator, CI/release operator, and supply-chain attacker.
- **Trust boundaries crossed:** TB-010 and TB-017.
- **Existing accepted controls:** No implementation or deployment is currently authorized.
- **Existing proposed controls:** Artifact provenance, separate deployment and upgrade roles, and fail-closed release.
- **Unresolved controls:** Loader mechanics, reproducibility, governance, verification, rollback, and immutability.
- **Recovery assumptions:** No safe rollback is assumed until later designed and rehearsed.
- **Residual risk:** Malicious replacement can bypass all ordinary authorization controls.
- **Later owning phase or ADR:** ADR-0017, AIP-4, AIP-6, and AIP-7.
- **Evidence classification:** INFERENCE.
- **Current status:** Future critical asset; no executable artifact exists.

### ASSET-008 — Upgrade-authority control

- **Proposed authority or owner:** Separate upgrade-authority logical role if authority is retained.
- **Confidentiality requirement:** Public authority address; control and recovery arrangements may be private but cannot be assumed independent.
- **Integrity requirement:** Critical.
- **Availability requirement:** Governance-dependent; loss may prevent fixes while compromise may replace logic.
- **Financial criticality:** Critical.
- **Privacy criticality:** Medium.
- **Primary threat actors:** Key thief, malicious controller, colluding signers, custodian, and compromised release pipeline.
- **Trust boundaries crossed:** TB-010 and TB-017.
- **Existing accepted controls:** Upgrade authority is not implied by administrator status.
- **Existing proposed controls:** Treat it as a separate potential total-replacement superuser.
- **Unresolved controls:** Retention, revocation, multisig/timelock, rotation, recovery, and immutability triggers.
- **Recovery assumptions:** Recovery MUST NOT be assumed.
- **Residual risk:** Retention creates a fundamentally residual logic-replacement risk.
- **Later owning phase or ADR:** ADR-0007, ADR-0017, AIP-4, AIP-6, and AIP-7.
- **Evidence classification:** PROPOSED_ARCHITECTURE.
- **Current status:** Proposed role boundary; governance undecided.

### ASSET-009 — Protocol-administrator control

- **Proposed authority or owner:** Protocol-administrator role under later accepted configuration rules.
- **Confidentiality requirement:** Public address; controller arrangement may be unknown.
- **Integrity requirement:** Critical for bounded configuration and denial-of-service resistance.
- **Availability requirement:** Medium to high depending on future powers.
- **Financial criticality:** High because pause/default powers may affect exits, while principal authority is prohibited.
- **Privacy criticality:** Medium.
- **Primary threat actors:** Compromised administrator, common controller, custodian, and social engineer.
- **Trust boundaries crossed:** TB-009.
- **Existing accepted controls:** Administrator is distinct from resolver and has no principal-withdrawal authority.
- **Existing proposed controls:** Least privilege, two-step rotation recommendation, and explicit negative authority.
- **Unresolved controls:** Whether the role exists operationally, pause/default fields, rotation, recovery, and effect on existing agreements.
- **Recovery assumptions:** No one-step recovery or implicit owner override is assumed.
- **Residual risk:** A bounded administrator may still deny service or change future policy.
- **Later owning phase or ADR:** ADR-0007, AIP-4, ADR-0011, and AIP-7.
- **Evidence classification:** PROPOSED_ARCHITECTURE.
- **Current status:** Proposed role; active powers unresolved.

### ASSET-010 — Resolver control

- **Proposed authority or owner:** Agreement-specific resolver address under later accepted rules.
- **Confidentiality requirement:** Public address; beneficial ownership and evidence access remain private or unknown.
- **Integrity requirement:** Critical for bounded challenged-claim outcomes.
- **Availability requirement:** High because disappearance can trap claims without a timeout rule.
- **Financial criticality:** Critical but claim-bounded.
- **Privacy criticality:** High if private evidence is later disclosed.
- **Primary threat actors:** Malicious resolver, colluding party, custodian, social engineer, and evidence-store operator.
- **Trust boundaries crossed:** TB-008 and TB-015.
- **Existing accepted controls:** Resolver differs from client, provider, submitter, and administrator.
- **Existing proposed controls:** Binary claim-bounded outcome with no arbitrary amount or destination.
- **Unresolved controls:** Exact outcomes, evidence access, selection, replacement, timeout, loss, and recovery.
- **Recovery assumptions:** No resolver replacement or timeout outcome is assumed for existing agreements.
- **Residual risk:** A resolver can choose the wrong bounded outcome or disappear.
- **Later owning phase or ADR:** ADR-0005, ADR-0007, ADR-0010, AIP-3, and AIP-5.
- **Evidence classification:** ACCEPTED_REQUIREMENT.
- **Current status:** Accepted role premise; detailed authority proposed or unresolved.

### ASSET-011 — Client signing key

- **Proposed authority or owner:** Client key controller within the wallet/custody boundary.
- **Confidentiality requirement:** Secret; MUST never enter repository, logs, telemetry, fixtures, or public payloads.
- **Integrity requirement:** Critical for client-permitted actions.
- **Availability requirement:** High for funding, responses, and exits.
- **Financial criticality:** Critical.
- **Privacy criticality:** Critical.
- **Primary threat actors:** Phisher, malicious wallet, custodian, frontend attacker, and social engineer.
- **Trust boundaries crossed:** TB-003, TB-004, and TB-007.
- **Existing accepted controls:** Secret material is prohibited from the repository and real wallets are excluded.
- **Existing proposed controls:** Least privilege, transaction comprehension, bounded client actions, and later negative tests.
- **Unresolved controls:** Wallet model, recovery, signing preview, custody, and exact signer enforcement.
- **Recovery assumptions:** No key recovery is assumed.
- **Residual risk:** A valid signature may follow deception or custodial action.
- **Later owning phase or ADR:** AIP-3, AIP-6, ADR-0018, and AIP-7.
- **Evidence classification:** INFERENCE.
- **Current status:** Conceptual key asset; no key exists in repository.

### ASSET-012 — Provider signing key

- **Proposed authority or owner:** Provider key controller within the wallet/custody boundary.
- **Confidentiality requirement:** Secret; excluded from repository and telemetry.
- **Integrity requirement:** Critical for provider-permitted actions only.
- **Availability requirement:** High for proposal and eligible provider actions.
- **Financial criticality:** Critical.
- **Privacy criticality:** Critical.
- **Primary threat actors:** Phisher, custodian, malicious wallet/frontend, and social engineer.
- **Trust boundaries crossed:** TB-003 and TB-004.
- **Existing accepted controls:** Provider cannot self-approve a bilateral claim or resolve a challenge.
- **Existing proposed controls:** Role-bounded signing and destination constraints.
- **Unresolved controls:** Wallet, recovery, rotation, and exact instruction signers.
- **Recovery assumptions:** No key recovery or authority reassignment is assumed.
- **Residual risk:** Compromise can exercise provider-permitted actions and cause denial.
- **Later owning phase or ADR:** AIP-3, AIP-6, ADR-0018, and AIP-7.
- **Evidence classification:** INFERENCE.
- **Current status:** Conceptual key asset; no key exists in repository.

### ASSET-013 — Claim-submitter signing key

- **Proposed authority or owner:** Claim-submitter key controller.
- **Confidentiality requirement:** Secret.
- **Integrity requirement:** High for proposal/cancellation integrity.
- **Availability requirement:** Medium; provider overlap may exist but replacement is unresolved.
- **Financial criticality:** High because false intent can create claims, but release authority is prohibited.
- **Privacy criticality:** High.
- **Primary threat actors:** Key thief, custodian, source/adapter attacker, and social engineer.
- **Trust boundaries crossed:** TB-006.
- **Existing accepted controls:** Distinct submitter is proposal/cancellation only and cannot release or redirect funds.
- **Existing proposed controls:** Eligibility checks and negative-authority tests.
- **Unresolved controls:** Rotation, exact cancellation eligibility, and signer enforcement.
- **Recovery assumptions:** Compromise containment relies on later rotation/cancellation design, not off-chain fund control.
- **Residual risk:** False or canceled intent can create liveness and dispute cost.
- **Later owning phase or ADR:** ADR-0007, AIP-3, AIP-5, and AIP-7.
- **Evidence classification:** ACCEPTED_REQUIREMENT.
- **Current status:** Accepted narrow capability; exact enforcement deferred.

### ASSET-014 — Resolver signing key

- **Proposed authority or owner:** Agreement-specific resolver key controller.
- **Confidentiality requirement:** Secret.
- **Integrity requirement:** Critical for bounded resolution.
- **Availability requirement:** Critical while a challenge is unresolved.
- **Financial criticality:** Critical but bounded.
- **Privacy criticality:** Critical if evidence access is linked.
- **Primary threat actors:** Key thief, colluding party, custodian, and social engineer.
- **Trust boundaries crossed:** TB-008 and TB-015.
- **Existing accepted controls:** Address inequality from parties, submitter, and administrator.
- **Existing proposed controls:** No arbitrary amount/destination and explicit timeout/loss scenarios.
- **Unresolved controls:** Selection, rotation, timeout, evidence access, and recovery.
- **Recovery assumptions:** No recovery or replacement for existing agreements is assumed.
- **Residual risk:** Wrong bounded resolution or disappearance remains possible.
- **Later owning phase or ADR:** ADR-0005, ADR-0010, AIP-3, AIP-5, and AIP-7.
- **Evidence classification:** ACCEPTED_REQUIREMENT.
- **Current status:** Accepted role premise; lifecycle unresolved.

### ASSET-015 — Administrator signing key

- **Proposed authority or owner:** Protocol-administrator key controller if the role is activated later.
- **Confidentiality requirement:** Secret.
- **Integrity requirement:** Critical for bounded administrative controls.
- **Availability requirement:** Medium to high; powers remain unresolved.
- **Financial criticality:** High through denial/future policy, never direct principal authority.
- **Privacy criticality:** High.
- **Primary threat actors:** Key thief, custodian, common controller, and social engineer.
- **Trust boundaries crossed:** TB-009.
- **Existing accepted controls:** Administrator is not resolver and cannot withdraw principal.
- **Existing proposed controls:** Two-step rotation and least privilege.
- **Unresolved controls:** Establishment, powers, loss, revocation, and operational custody.
- **Recovery assumptions:** No implicit project-owner or resolver recovery is assumed.
- **Residual risk:** Compromise may deny service or alter future defaults.
- **Later owning phase or ADR:** ADR-0007, AIP-4, ADR-0011, and AIP-7.
- **Evidence classification:** PROPOSED_ARCHITECTURE.
- **Current status:** No operational key or active power exists.

### ASSET-016 — Upgrade key material

- **Proposed authority or owner:** Upgrade-authority controller if upgradeability is retained.
- **Confidentiality requirement:** Secret and production-critical; MUST never enter repository or ordinary telemetry.
- **Integrity requirement:** Critical across all program behavior.
- **Availability requirement:** Governance-dependent; both loss and retention are dangerous.
- **Financial criticality:** Critical.
- **Privacy criticality:** Critical.
- **Primary threat actors:** Key thief, custodian, malicious signer quorum, release attacker, and insider.
- **Trust boundaries crossed:** TB-010 and TB-017.
- **Existing accepted controls:** No key generation or deployment is authorized.
- **Existing proposed controls:** Separate role, provenance, monitoring, and later operational separation.
- **Unresolved controls:** Retention, custody, quorum, delay, rotation, revocation, recovery, and incident response.
- **Recovery assumptions:** Upgrade-key recovery MUST NOT be assumed.
- **Residual risk:** Compromise may replace all program logic; loss may prevent necessary fixes.
- **Later owning phase or ADR:** ADR-0017, AIP-4, AIP-6, and AIP-7.
- **Evidence classification:** INFERENCE.
- **Current status:** Future secret asset; absent.

### ASSET-017 — Private service records

- **Proposed authority or owner:** Private source platform.
- **Confidentiality requirement:** Critical; MUST remain private and off chain.
- **Integrity requirement:** High; source revision history governs service truth.
- **Availability requirement:** Source-defined and independent of settlement availability.
- **Financial criticality:** Indirect only; records cannot authorize funds.
- **Privacy criticality:** Critical.
- **Primary threat actors:** Source operator, adapter, evidence operator, insider, and external attacker.
- **Trust boundaries crossed:** TB-001, TB-015, and TB-019.
- **Existing accepted controls:** LuKul isolation, private-source authority, and no public service content.
- **Existing proposed controls:** Minimize before egress and authenticate future source origin.
- **Unresolved controls:** Access, retention, deletion, revision, breach response, and adapter contract.
- **Recovery assumptions:** Source platform owns correction/recovery; chain state cannot rewrite it.
- **Residual risk:** Source compromise can falsify service truth without gaining direct fund authority.
- **Later owning phase or ADR:** AIP-5 and private-source governance.
- **Evidence classification:** ACCEPTED_REQUIREMENT.
- **Current status:** Accepted private-domain boundary; no data accessed.

### ASSET-018 — Private terms

- **Proposed authority or owner:** Private source platform and its terms store.
- **Confidentiality requirement:** Critical.
- **Integrity requirement:** High; version and party acceptance remain source-domain concerns.
- **Availability requirement:** Source-defined; absence MUST remain unavailable or unknown.
- **Financial criticality:** Indirect; public settlement cannot infer or rewrite terms.
- **Privacy criticality:** Critical.
- **Primary threat actors:** Source/evidence operator, adapter, insider, and unauthorized party.
- **Trust boundaries crossed:** TB-001 and TB-015.
- **Existing accepted controls:** Human-readable terms stay off chain; commitments are not confidentiality.
- **Existing proposed controls:** Claim/party-bounded access and minimized public references.
- **Unresolved controls:** Access policy, versioning, retention, deletion, and commitment binding.
- **Recovery assumptions:** Private-source policy governs recovery.
- **Residual risk:** Disclosure or falsification can harm parties while remaining separate from settlement truth.
- **Later owning phase or ADR:** AIP-5.
- **Evidence classification:** ACCEPTED_REQUIREMENT.
- **Current status:** Accepted private-domain boundary; no data accessed.

### ASSET-019 — Private evidence

- **Proposed authority or owner:** Private evidence store under later claim/party access policy.
- **Confidentiality requirement:** Critical.
- **Integrity requirement:** High; provenance must be preserved without treating evidence as automatic truth.
- **Availability requirement:** High for fair review, but settlement behavior cannot assume unbounded availability.
- **Financial criticality:** Indirect through resolver decision.
- **Privacy criticality:** Critical.
- **Primary threat actors:** Evidence operator, resolver, parties, insider, adapter, and external attacker.
- **Trust boundaries crossed:** TB-008 and TB-015.
- **Existing accepted controls:** Evidence and narratives remain off chain and no real evidence enters the prototype.
- **Existing proposed controls:** Authenticated, claim/party-bounded access with least disclosure.
- **Unresolved controls:** Access matrix, retention, deletion, disclosure, provenance, and breach response.
- **Recovery assumptions:** No chain-based recovery or confidentiality is assumed.
- **Residual risk:** Leakage can be irreversible and may expose sensitive service context.
- **Later owning phase or ADR:** AIP-5 and AIP-7.
- **Evidence classification:** ACCEPTED_REQUIREMENT.
- **Current status:** Private critical asset; policy unresolved and no evidence accessed.

### ASSET-020 — Commitment nonces

- **Proposed authority or owner:** Private commitment creator/custodian under future AIP-5 rules.
- **Confidentiality requirement:** Critical where secrecy is required to resist guessing.
- **Integrity requirement:** High.
- **Availability requirement:** High for later verification if commitments are used.
- **Financial criticality:** None by itself.
- **Privacy criticality:** Critical.
- **Primary threat actors:** Source, adapter, evidence operator, logger, and repository contributor.
- **Trust boundaries crossed:** TB-001, TB-002, and TB-015.
- **Existing accepted controls:** Nonces and secrets are excluded from repository, logs, telemetry, fixtures, and public payloads.
- **Existing proposed controls:** Domain-specific lifecycle and least disclosure.
- **Unresolved controls:** Generation, storage, rotation, deletion, canonicalization, and verification format.
- **Recovery assumptions:** No recoverability is assumed; loss may make verification unavailable.
- **Residual risk:** Reuse or disclosure can enable correlation or guessing.
- **Later owning phase or ADR:** AIP-5 and ADR-0013.
- **Evidence classification:** PROPOSED_ARCHITECTURE.
- **Current status:** Deferred; no encoding or nonce exists.

### ASSET-021 — Adapter idempotency and revision state

- **Proposed authority or owner:** Future adapter for its own processing state; source remains authoritative for source revisions.
- **Confidentiality requirement:** Private or opaque; raw source identifiers are prohibited from public outputs.
- **Integrity requirement:** High to prevent duplicate or stale intent.
- **Availability requirement:** Medium; source workflow must remain independent.
- **Financial criticality:** Indirect; adapter state cannot release funds.
- **Privacy criticality:** High.
- **Primary threat actors:** Adapter/source operator, replay attacker, insider, and faulty retry process.
- **Trust boundaries crossed:** TB-001, TB-002, and TB-019.
- **Existing accepted controls:** Adapter output is intent only and LuKul remains inaccessible.
- **Existing proposed controls:** Revision checks, quarantine, minimization, and reconciliation.
- **Unresolved controls:** Schema, identifier, revision, idempotency, replay, retry, and retention algorithms.
- **Recovery assumptions:** Rebuild from source provenance under later rules; never infer settlement.
- **Residual risk:** Duplication or reordering can create false intent and operational disputes.
- **Later owning phase or ADR:** AIP-5 and ADR-0015.
- **Evidence classification:** PROPOSED_ARCHITECTURE.
- **Current status:** Future control state; not designed.

### ASSET-022 — Transaction intent

- **Proposed authority or owner:** BumpBox policy layer for its proposed intent; authoritative settlement constraints remain elsewhere.
- **Confidentiality requirement:** Minimized before submission; public fields become linkable when broadcast.
- **Integrity requirement:** High; displayed and signed intent must agree.
- **Availability requirement:** Medium; loss must not fabricate submission.
- **Financial criticality:** High because deceptive intent can induce signing.
- **Privacy criticality:** High.
- **Primary threat actors:** Frontend, adapter, wallet, RPC, and social engineer.
- **Trust boundaries crossed:** TB-002, TB-003, TB-004, and TB-005.
- **Existing accepted controls:** Intent is not settlement and source events do not directly authorize funds.
- **Existing proposed controls:** Sanitization, reviewable amount/destination/network, and fail-closed mismatch.
- **Unresolved controls:** Exact transaction construction, preview, signer list, account list, and transport.
- **Recovery assumptions:** Discard or rebuild intent; never treat it as landed state.
- **Residual risk:** A user may authorize malicious bytes despite presentation controls.
- **Later owning phase or ADR:** AIP-3, AIP-5, AIP-6, and ADR-0018.
- **Evidence classification:** PROPOSED_ARCHITECTURE.
- **Current status:** Proposed conceptual artifact; no transaction exists.

### ASSET-023 — Signed transaction bytes

- **Proposed authority or owner:** The signed artifact is authoritative only for the bytes authorized by its signers.
- **Confidentiality requirement:** Potentially private before broadcast; public metadata after landing; no key material included.
- **Integrity requirement:** Critical and signature-bound.
- **Availability requirement:** Medium for submission and investigation.
- **Financial criticality:** Critical.
- **Privacy criticality:** High.
- **Primary threat actors:** Malicious frontend/wallet, malware, custodian, and replay/submission actor.
- **Trust boundaries crossed:** TB-003, TB-004, TB-005, and TB-018.
- **Existing accepted controls:** A signature does not imply product correctness or settlement.
- **Existing proposed controls:** Compare bytes to intent, preserve status distinctions, and require program-side authorization.
- **Unresolved controls:** Construction, preview, replay protections, retention, and submission ownership.
- **Recovery assumptions:** Signing is not reversible; settlement outcome must be reconciled separately.
- **Residual risk:** Correctly signed malicious intent may execute if later enforcement is defective.
- **Later owning phase or ADR:** AIP-3, AIP-6, ADR-0018, and AIP-7.
- **Evidence classification:** EXTERNAL_SOURCE_FACT.
- **Current status:** Conceptual; no signed artifact exists.

### ASSET-024 — Indexed projection

- **Proposed authority or owner:** Indexer/read model for its own derived projection only.
- **Confidentiality requirement:** Public-derived data may amplify correlation and MUST contain no private enrichment.
- **Integrity requirement:** High for presentation; never financial authority.
- **Availability requirement:** Medium; it must be rebuildable.
- **Financial criticality:** Indirect through misleading presentation.
- **Privacy criticality:** High due aggregation and linkage.
- **Primary threat actors:** Indexer operator, RPC provider, read-model operator, and attacker suppressing gaps.
- **Trust boundaries crossed:** TB-012, TB-013, and TB-014.
- **Existing accepted controls:** Accepted product requirements call for finalized reconciliation.
- **Existing proposed controls:** Freshness, finality, gap, version, and reconciliation labels.
- **Unresolved controls:** Technology, cursors, replay, provider diversity, retention, and rebuild procedure.
- **Recovery assumptions:** Rebuild from finalized authoritative public state.
- **Residual risk:** A compromised projection can mislead or censor even though it cannot mutate settlement.
- **Later owning phase or ADR:** ADR-0016, AIP-6, and AIP-7.
- **Evidence classification:** PROPOSED_ARCHITECTURE.
- **Current status:** Proposed derived asset; no indexer exists.

### ASSET-025 — Reconciliation status

- **Proposed authority or owner:** Reconciler for its own comparison result.
- **Confidentiality requirement:** Public-derived operational status; alerts must remain sanitized.
- **Integrity requirement:** High; false reconciliation can conceal divergence.
- **Availability requirement:** High before durable downstream effects.
- **Financial criticality:** Indirect but high for safe consumption.
- **Privacy criticality:** Medium to high.
- **Primary threat actors:** Reconciliation operator, indexer, RPC, and version-mismatch attacker.
- **Trust boundaries crossed:** TB-012, TB-013, and TB-014.
- **Existing accepted controls:** Durable downstream effects require finalized settlement plus explicit reconciliation.
- **Existing proposed controls:** Unknown remains unknown; unsupported versions fail closed.
- **Unresolved controls:** Exact algorithm, replay, alerts, retention, and operational ownership.
- **Recovery assumptions:** Re-run comparison against authoritative current state; never mutate financial truth.
- **Residual risk:** Suppressed or forged status can mislead consumers.
- **Later owning phase or ADR:** ADR-0016, AIP-6, and AIP-7.
- **Evidence classification:** PROPOSED_ARCHITECTURE.
- **Current status:** Proposed derived asset; no reconciler exists.

### ASSET-026 — Deployment identity and program version

- **Proposed authority or owner:** Finalized deployment/program state plus independently verified release provenance.
- **Confidentiality requirement:** Public identity and version; release credentials remain secret.
- **Integrity requirement:** Critical.
- **Availability requirement:** High for clients, indexers, and incident response.
- **Financial criticality:** Critical because wrong identity/version changes enforcement assumptions.
- **Privacy criticality:** Low.
- **Primary threat actors:** Deployment operator, CI/release operator, upgrade authority, RPC, and supply-chain attacker.
- **Trust boundaries crossed:** TB-010, TB-012, and TB-017.
- **Existing accepted controls:** No deployment or program identity is authorized.
- **Existing proposed controls:** Provenance, independent verification, version support, and fail-closed decoding.
- **Unresolved controls:** Loader, deployment, artifact hash, release signing, rollback, and monitoring.
- **Recovery assumptions:** No rollback or redeployment path is assumed.
- **Residual risk:** Consumers may trust substituted bytes or stale version evidence.
- **Later owning phase or ADR:** ADR-0014, ADR-0017, AIP-6, and AIP-7.
- **Evidence classification:** INFERENCE.
- **Current status:** Future critical asset; absent.

### ASSET-027 — Documentation and decision integrity

- **Proposed authority or owner:** Repository governance and explicit project-owner decisions.
- **Confidentiality requirement:** Public; secrets and private evidence are prohibited.
- **Integrity requirement:** Critical for architecture authorization and phase gates.
- **Availability requirement:** High for review and traceability.
- **Financial criticality:** Indirect; documentation cannot itself move funds.
- **Privacy criticality:** Medium due accidental disclosure risk.
- **Primary threat actors:** Repository owner, compromised credentials, mistaken reviewer, and silent editor.
- **Trust boundaries crossed:** TB-016 and TB-017.
- **Existing accepted controls:** ADR governance, append-only accepted history, exact owner gates, Git review, and clean-room policy.
- **Existing proposed controls:** Cross-document authority routing and AIP-2C acceptance checks.
- **Unresolved controls:** Production branch protection, signing, review independence, and release governance.
- **Recovery assumptions:** Correct through explicit reviewed history; never infer acceptance from silence.
- **Residual risk:** A privileged repository actor can misrepresent status until detected.
- **Later owning phase or ADR:** Repository governance, AIP-2C, AIP-6, and AIP-7.
- **Evidence classification:** REPOSITORY_GOVERNANCE.
- **Current status:** Active governance asset; this document remains proposed.

### ASSET-028 — Availability of bounded exit paths

- **Proposed authority or owner:** Later-accepted Package Vault state machine and permission model.
- **Confidentiality requirement:** Public eligibility and timing; private service reasons remain off chain.
- **Integrity requirement:** Critical; exits cannot expand into discretionary withdrawal.
- **Availability requirement:** Critical for every funded state.
- **Financial criticality:** Critical.
- **Privacy criticality:** Medium.
- **Primary threat actors:** Resolver, administrator, upgrade authority, spammer, unavailable submitter, and defective timing logic.
- **Trust boundaries crossed:** TB-004, TB-006, TB-007, TB-008, TB-009, and TB-010.
- **Existing accepted controls:** The MVP requires a bounded resolver-timeout exit and refund of unused controlled liability.
- **Existing proposed controls:** Permissionless deterministic submission, fail-closed eligibility, and no caller discretion.
- **Unresolved controls:** Exact exits, deadlines, timeout outcome, pause behavior, fees, and loss recovery.
- **Recovery assumptions:** At least one later-proven path is required for each funded state; none is assumed implemented now.
- **Residual risk:** Incomplete liveness design can lock principal despite correct safety rules.
- **Later owning phase or ADR:** AIP-2B.4, AIP-3, AIP-4, ADR-0010, and ADR-0011.
- **Evidence classification:** ACCEPTED_REQUIREMENT.
- **Current status:** Required outcome; exact mechanism unresolved.

## 4. Trust zones

The diagram is informative navigation; the records below are the proposed
normative zone inventory. Solid arrows are MVP-context crossings. Dashed arrows
are future-only crossings. “Financial authority” appears only at the Package
Vault/SPL Token execution boundary; RPC and indexer paths are observation.

```mermaid
flowchart LR
  Z1["ZONE-001: Private source"]
  Z2["ZONE-002: BumpBox policy"]
  Z3["ZONE-003: Browser/frontend"]
  Z4["ZONE-004: Wallet/key custody"]
  Z5["ZONE-005: Solana execution"]
  Z6["ZONE-006: Package Vault financial authority"]
  Z7["ZONE-007: Standard SPL Token"]
  Z8["ZONE-008: RPC observation"]
  Z9["ZONE-009: Indexer/reconciliation observation"]
  Z10["ZONE-010: Private evidence"]
  Z11["ZONE-011: Deployment/upgrade"]
  Z12["ZONE-012: Future fee sponsor"]
  Z13["ZONE-013: Future external adapter"]
  FB["Future conforming settlement backend"]
  Z1 -. "FUTURE sanitized source event" .-> Z13
  Z13 -. "FUTURE intent only" .-> Z2
  Z2 -->|MVP reviewable intent| Z3
  Z3 -->|MVP presentation| Z4
  Z4 -->|MVP signed bytes| Z5
  Z5 -->|MVP execution| Z6
  Z6 -->|MVP constrained token effect| Z7
  Z5 -->|MVP public observation| Z8
  Z8 -->|MVP observation only| Z9
  Z9 -->|MVP derived status| Z3
  Z10 -. "FUTURE private authorized access" .-> Z2
  Z11 -. "FUTURE deployment/upgrade" .-> Z5
  Z12 -. "FUTURE fee only" .-> Z5
  Z6 -. "FUTURE conformance and migration" .-> FB
```

### ZONE-001 — Private source zone

- **Systems and roles contained:** Independently usable source platform, source operator, and private service workflow.
- **Protected assets:** ASSET-017, ASSET-018, and source portions of ASSET-021.
- **Authoritative facts:** Private service records, terms, delivery events, corrections, and source availability.
- **Non-authoritative facts:** Funds, settlement eligibility, finalized settlement, and public chain state.
- **Trust assumptions:** Source controls its own private workflow and future event provenance.
- **Explicit non-assumptions:** Source correctness outside its private domain and source financial authority.
- **Failure behavior:** Remain independently usable; missing facts stay unavailable or unknown.
- **Privacy classification:** Private off-chain and potentially sensitive.
- **MVP/future status:** MVP external context; real integration future only.
- **Later owner:** AIP-5 and private-source governance.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ZONE-002 — BumpBox policy and orchestration zone

- **Systems and roles contained:** Proposed policy/orchestration logic and sanitized-intent coordination.
- **Protected assets:** ASSET-022 and documentation-level policy constraints.
- **Authoritative facts:** Its own non-financial orchestration records only.
- **Non-authoritative facts:** Private service truth, funds, token balance, and finalized settlement.
- **Trust assumptions:** Inputs remain untrusted until their separate authorities validate them.
- **Explicit non-assumptions:** Application state implies settlement or source truth.
- **Failure behavior:** Stop orchestration without blocking source workflows or rewriting settlement.
- **Privacy classification:** Sanitized intent and public-derived status.
- **MVP/future status:** MVP architecture; not implemented.
- **Later owner:** AIP-3, AIP-5, and AIP-6.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ZONE-003 — Browser and frontend zone

- **Systems and roles contained:** Frontend operator, browser presentation, and future application surface.
- **Protected assets:** ASSET-022 and user comprehension of proposed actions.
- **Authoritative facts:** Its own presentation/configuration only.
- **Non-authoritative facts:** Signer authorization, funds, source truth, and final settlement.
- **Trust assumptions:** Presentation may be compromised and must be independently constrained.
- **Explicit non-assumptions:** Frontend integrity or transaction correctness.
- **Failure behavior:** Wallet/user refusal or no submission; never fabricate success.
- **Privacy classification:** Public/sanitized data with high correlation risk.
- **MVP/future status:** Candidate MVP container; not implemented.
- **Later owner:** AIP-6 and ADR-0018.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ZONE-004 — Wallet and key-custody zone

- **Systems and roles contained:** Wallet provider/custodian, key controllers, and party signing keys.
- **Protected assets:** ASSET-011 through ASSET-016 and ASSET-023.
- **Authoritative facts:** Whether its controller approved/refused and the signed bytes it produced.
- **Non-authoritative facts:** Comprehension, beneficial ownership, policy correctness, and settlement outcome.
- **Trust assumptions:** Valid signatures bind keys to bytes under platform rules.
- **Explicit non-assumptions:** Wallet honesty, user comprehension, or independent control of different addresses.
- **Failure behavior:** No required signature means no authorized submission; loss/recovery remains unresolved.
- **Privacy classification:** Secret key material plus public/linkable addresses.
- **MVP/future status:** External MVP dependency; provider/custody model unselected.
- **Later owner:** AIP-6, ADR-0018, and AIP-7.
- **Evidence classification:** EXTERNAL_SOURCE_FACT.

### ZONE-005 — Solana execution zone

- **Systems and roles contained:** Solana runtime, transactions, programs, accounts, and consensus observation.
- **Protected assets:** ASSET-004, ASSET-005, ASSET-023, and ASSET-026.
- **Authoritative facts:** Finalized public execution and account state within network semantics.
- **Non-authoritative facts:** Private service truth, user comprehension, and derived application status.
- **Trust assumptions:** Finalized consensus is the durable public execution boundary proposed for reconciliation.
- **Explicit non-assumptions:** Availability, confidentiality, or correctness of future BumpBox logic.
- **Failure behavior:** No new authoritative transition; prior finalized history is not rewritten by applications.
- **Privacy classification:** Public and linkable.
- **MVP/future status:** MVP external platform; no connection made in this sprint.
- **Later owner:** AIP-3, AIP-4, AIP-6, and AIP-7.
- **Evidence classification:** EXTERNAL_SOURCE_FACT.

### ZONE-006 — Package Vault financial zone

- **Systems and roles contained:** Future Package Vault settlement program boundary.
- **Protected assets:** ASSET-001 through ASSET-006 and ASSET-028.
- **Authoritative facts:** Proposed accepted settlement state, controlled liabilities, releases, refunds, and bounded eligibility.
- **Non-authoritative facts:** Private service content, evidence, beneficial ownership, and application projections.
- **Trust assumptions:** Only later-accepted program rules can mutate settlement.
- **Explicit non-assumptions:** Implementation correctness, availability, or accepted ADR-0006 status.
- **Failure behavior:** Fail closed; no off-chain substitute may fabricate financial state.
- **Privacy classification:** Public settlement metadata; private content prohibited.
- **MVP/future status:** Selected reference architecture; realization not started.
- **Later owner:** AIP-3, AIP-4, ADR-0006, and ADR-0017.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ZONE-007 — Standard SPL Token zone

- **Systems and roles contained:** Standard SPL Token Program and token accounts at conceptual level.
- **Protected assets:** Raw token balance and token authority relevant to ASSET-001 and ASSET-023.
- **Authoritative facts:** Finalized raw token-account state.
- **Non-authoritative facts:** Controlled principal, liability, payout eligibility, and private terms.
- **Trust assumptions:** Token authorization rules govern token effects.
- **Explicit non-assumptions:** Raw balance equals controlled liability or supplies product authorization.
- **Failure behavior:** Failed token effect means unsuccessful settlement attempt.
- **Privacy classification:** Public token metadata.
- **MVP/future status:** Standard token architecture only; exact mechanics deferred.
- **Later owner:** AIP-4.
- **Evidence classification:** EXTERNAL_SOURCE_FACT.

### ZONE-008 — RPC observation zone

- **Systems and roles contained:** RPC provider and submission/observation interfaces.
- **Protected assets:** Observations affecting ASSET-024 and ASSET-025.
- **Authoritative facts:** Its own acknowledgement or response only.
- **Non-authoritative facts:** Funds, final settlement, service truth, and reconciliation.
- **Trust assumptions:** Responses can be queried and compared but may be stale, incomplete, or divergent.
- **Explicit non-assumptions:** RPC honesty, completeness, availability, or finality from submission.
- **Failure behavior:** Preserve unknown/stale status and reconcile later.
- **Privacy classification:** Public data plus operational credentials and query metadata.
- **MVP/future status:** External MVP dependency; provider unselected.
- **Later owner:** ADR-0016, AIP-6, and AIP-7.
- **Evidence classification:** EXTERNAL_SOURCE_FACT.

### ZONE-009 — Indexer and reconciliation zone

- **Systems and roles contained:** Indexer, reconciliation operator, and rebuildable read model.
- **Protected assets:** ASSET-024 and ASSET-025.
- **Authoritative facts:** Its own projection and comparison result.
- **Non-authoritative facts:** Funds, finalized chain state, and private source truth.
- **Trust assumptions:** Rebuild and comparison use finalized authoritative state.
- **Explicit non-assumptions:** Correctness, freshness, availability, or power to repair financial state.
- **Failure behavior:** Mark stale/unreconciled; rebuild without mutating settlement.
- **Privacy classification:** Public-derived with aggregation/linkability risk.
- **MVP/future status:** Candidate MVP container; not implemented.
- **Later owner:** ADR-0016, AIP-6, and AIP-7.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ZONE-010 — Private evidence zone

- **Systems and roles contained:** Private evidence store/operator and later authorized readers.
- **Protected assets:** ASSET-018, ASSET-019, and ASSET-020.
- **Authoritative facts:** Stored evidence object/provenance within later policy, not truth of the underlying claim.
- **Non-authoritative facts:** Settlement outcome, service truth outside source records, and fund eligibility.
- **Trust assumptions:** Future access can be authenticated and scoped.
- **Explicit non-assumptions:** Availability, confidentiality from commitments, or resolver neutrality.
- **Failure behavior:** Deny access or preserve unavailable status; do not publish or fabricate evidence.
- **Privacy classification:** Critical private data.
- **MVP/future status:** External/private conceptual zone; policy future.
- **Later owner:** AIP-5 and AIP-7.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ZONE-011 — Deployment and upgrade zone

- **Systems and roles contained:** Upgrade authority, deployment operator, and future CI/release process.
- **Protected assets:** ASSET-007, ASSET-008, ASSET-016, and ASSET-026.
- **Authoritative facts:** Its own release approvals and artifacts; deployed state separately proves what is live.
- **Non-authoritative facts:** Ordinary agreement actions and private service truth.
- **Trust assumptions:** Later provenance can bind reviewed artifacts to deployment.
- **Explicit non-assumptions:** Benign upgrade authority, recoverable keys, reproducible release, or independent controllers.
- **Failure behavior:** Fail closed without provenance; incident behavior remains future.
- **Privacy classification:** Public artifacts plus critical secret controls.
- **MVP/future status:** Future deployment/upgrade architecture.
- **Later owner:** ADR-0017, AIP-6, and AIP-7.
- **Evidence classification:** INFERENCE.

### ZONE-012 — Future fee-sponsor zone

- **Systems and roles contained:** Future fee payer/sponsor and sponsorship policy.
- **Protected assets:** Fee balance and availability aspects of ASSET-023 and ASSET-028.
- **Authoritative facts:** Whether the sponsor pays/submits its fee obligation.
- **Non-authoritative facts:** Token ownership, role authorization, amount, destination, eligibility, and settlement.
- **Trust assumptions:** Sponsorship can remain separable from required signatures.
- **Explicit non-assumptions:** Walletless operation, censorship resistance, or sponsor financial authority.
- **Failure behavior:** User/another later-authorized payer may submit; otherwise delay is visible.
- **Privacy classification:** Public fee payer and transaction linkage.
- **MVP/future status:** Stretch/future only.
- **Later owner:** ADR-0019, AIP-6, and AIP-7.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ZONE-013 — Future external-adapter zone

- **Systems and roles contained:** Future adapter/operator between a private source and BumpBox.
- **Protected assets:** ASSET-021 and ASSET-022.
- **Authoritative facts:** Its own processing result only.
- **Non-authoritative facts:** Private service truth, funds, eligibility, and finalized settlement.
- **Trust assumptions:** Future source origin can be authenticated and payload minimized.
- **Explicit non-assumptions:** Adapter correctness, availability, idempotency, or release authority.
- **Failure behavior:** Reject/quarantine/retry under future rules; source remains independent.
- **Privacy classification:** Private/opaque input and sanitized intent output.
- **MVP/future status:** Future real integration; synthetic boundary only in MVP scope.
- **Later owner:** AIP-5 and ADR-0015.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

## 5. Trust boundaries

The boundary heading supplies Boundary ID and Boundary name.

### TB-001 — Private source to future adapter

- **Source zone:** ZONE-001.
- **Destination zone:** ZONE-013.
- **Assets crossing:** Sanitized subset of ASSET-017 and ASSET-021; no raw service content.
- **Authentication expectation:** Future source origin is authenticated; mechanism deferred.
- **Authorization expectation:** Source may emit only later-authorized event classes.
- **Integrity expectation:** Preserve source revision/provenance through minimization.
- **Confidentiality expectation:** Minimize before egress; prohibited fields never cross.
- **Replay expectation:** Detect stale/duplicate revisions under AIP-5 rules.
- **Availability assumption:** Source workflow remains independent of adapter availability.
- **Authority on the source side:** Source owns private service truth.
- **Authority on the destination side:** Adapter owns only its processing result.
- **Failure behavior:** Reject/quarantine and keep status unknown; never invent intent.
- **Abuse cases:** ABUSE-021 and ABUSE-022.
- **Proposed preventive controls:** Origin authentication, allowlisted fields, revision validation, and least privilege.
- **Proposed detective controls:** Provenance audit and duplicate/reorder alerts.
- **Recovery expectation:** Replay from source under future rules without rewriting settlement.
- **Residual risk:** Authenticated false source events remain possible.
- **Later owning phase or ADR:** AIP-5 and ADR-0015.
- **Current status:** Future; not designed or implemented.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### TB-002 — Adapter to BumpBox claim proposal

- **Source zone:** ZONE-013.
- **Destination zone:** ZONE-002.
- **Assets crossing:** Sanitized ASSET-022 intent and opaque ASSET-021 provenance.
- **Authentication expectation:** Future adapter identity is authenticated.
- **Authorization expectation:** Adapter may propose intent only.
- **Integrity expectation:** Validate schema/version later without trusting service truth.
- **Confidentiality expectation:** No private narrative, identity, evidence, raw ID, or secret.
- **Replay expectation:** Duplicate/revision handling remains AIP-5.
- **Availability assumption:** BumpBox and source continue independently.
- **Authority on the source side:** Adapter owns its emitted intent record only.
- **Authority on the destination side:** BumpBox owns only policy/orchestration handling; Package Vault later enforces funds.
- **Failure behavior:** Reject or defer; never release funds.
- **Abuse cases:** ABUSE-003, ABUSE-004, and ABUSE-022.
- **Proposed preventive controls:** Minimized contract, intent review, and explicit no-release authority.
- **Proposed detective controls:** Revision, rejection, and duplicate metrics without private content.
- **Recovery expectation:** Reprocess safe intent after correction.
- **Residual risk:** False but well-formed intent can create review/dispute cost.
- **Later owning phase or ADR:** AIP-5 and ADR-0015.
- **Current status:** Future/synthetic boundary only.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### TB-003 — Frontend to wallet

- **Source zone:** ZONE-003.
- **Destination zone:** ZONE-004.
- **Assets crossing:** ASSET-022 transaction intent and signing request.
- **Authentication expectation:** Future origin/wallet connection; exact interface deferred.
- **Authorization expectation:** Wallet/user independently approves or refuses.
- **Integrity expectation:** Displayed intent should match requested bytes under later controls.
- **Confidentiality expectation:** No key material crosses to frontend; minimize pre-broadcast intent.
- **Replay expectation:** Wallet and later client rules govern freshness; exact mechanism deferred.
- **Availability assumption:** Wallet refusal/outage stops signing.
- **Authority on the source side:** Frontend controls presentation only.
- **Authority on the destination side:** Wallet controls whether its key signs bytes, not product correctness.
- **Failure behavior:** Fail closed on mismatch, refusal, or unavailable wallet.
- **Abuse cases:** ABUSE-017, ABUSE-018, and ABUSE-028.
- **Proposed preventive controls:** Clear preview, network/program binding, and independent wallet confirmation.
- **Proposed detective controls:** User-visible receipts and later origin/release monitoring.
- **Recovery expectation:** Discard unsigned intent; signed effects require reconciliation.
- **Residual risk:** A hostile frontend may induce a valid dangerous signature.
- **Later owning phase or ADR:** AIP-6 and ADR-0018.
- **Current status:** Proposed; interface unselected.
- **Evidence classification:** EXTERNAL_SOURCE_FACT.

### TB-004 — Wallet to Solana

- **Source zone:** ZONE-004.
- **Destination zone:** ZONE-005.
- **Assets crossing:** ASSET-023 signed bytes and public addresses.
- **Authentication expectation:** Transaction signature verification under platform rules.
- **Authorization expectation:** Required signatures plus later program-side constraints.
- **Integrity expectation:** Signed message bytes cannot change without invalidating signatures.
- **Confidentiality expectation:** Submitted transaction metadata is public; secret keys stay in wallet boundary.
- **Replay expectation:** Platform and later program rules apply; exact protections deferred.
- **Availability assumption:** A submitter and network access are required.
- **Authority on the source side:** Signers authorize bytes only.
- **Authority on the destination side:** Solana executes; Package Vault later decides valid product effects.
- **Failure behavior:** Rejected/unknown submission is not settlement.
- **Abuse cases:** ABUSE-001, ABUSE-002, ABUSE-017, ABUSE-018, and ABUSE-028.
- **Proposed preventive controls:** Least-privilege instructions and signer-negative tests later.
- **Proposed detective controls:** Signature/status and finalized-state reconciliation.
- **Recovery expectation:** Reconcile actual chain state; never infer from wallet UI.
- **Residual risk:** Signature proves authorization of bytes, not comprehension or correctness.
- **Later owning phase or ADR:** AIP-3, AIP-6, and ADR-0018.
- **Current status:** External fact plus proposed BumpBox constraints.
- **Evidence classification:** EXTERNAL_SOURCE_FACT.

### TB-005 — Frontend or SDK to RPC

- **Source zone:** ZONE-003.
- **Destination zone:** ZONE-008.
- **Assets crossing:** Signed submissions, public queries, and observations affecting ASSET-024.
- **Authentication expectation:** Provider endpoint/credential policy later.
- **Authorization expectation:** RPC may submit or observe; it cannot authorize funds.
- **Integrity expectation:** Treat every response as an observation subject to comparison.
- **Confidentiality expectation:** Public query data; protect credentials and avoid private enrichment.
- **Replay expectation:** Subscription/response duplication handled by later consumers.
- **Availability assumption:** Provider may fail, censor, lag, or diverge.
- **Authority on the source side:** Client controls request; no financial authority follows.
- **Authority on the destination side:** RPC owns only its acknowledgement/response.
- **Failure behavior:** Preserve unknown/stale state and reconcile later.
- **Abuse cases:** ABUSE-019.
- **Proposed preventive controls:** Qualified statuses and later provider/endpoint validation.
- **Proposed detective controls:** Cross-check status/account state and expose freshness.
- **Recovery expectation:** Retry/reconcile without fabricating success.
- **Residual risk:** RPC can censor or mislead a user temporarily.
- **Later owning phase or ADR:** ADR-0016, AIP-6, and AIP-7.
- **Current status:** Proposed observation boundary.
- **Evidence classification:** EXTERNAL_SOURCE_FACT.

### TB-006 — Claim submitter to Package Vault

- **Source zone:** ZONE-004.
- **Destination zone:** ZONE-006.
- **Assets crossing:** Claim intent affecting ASSET-005 and ASSET-013.
- **Authentication expectation:** Later exact signer checks; address role known in agreement context.
- **Authorization expectation:** Eligible proposal/cancellation only.
- **Integrity expectation:** Amount intent must be constrained by agreement terms and later rules.
- **Confidentiality expectation:** Sanitized public claim fields only.
- **Replay expectation:** Exact state/retry guards deferred to AIP-3.
- **Availability assumption:** Submitter loss may block new intent; rotation unresolved.
- **Authority on the source side:** Submitter chooses eligible proposal quantity only under later constraints.
- **Authority on the destination side:** Package Vault determines eligibility and settlement state.
- **Failure behavior:** Unauthorized/ineligible action fails closed.
- **Abuse cases:** ABUSE-003 and ABUSE-004.
- **Proposed preventive controls:** No release/redirection/admin powers and later negative-authority tests.
- **Proposed detective controls:** Public role/action audit and claim monitoring.
- **Recovery expectation:** Cancel/rotate only under later accepted rules.
- **Residual risk:** Compromise can create false intent and disputes but not release funds.
- **Later owning phase or ADR:** ADR-0007 and AIP-3.
- **Current status:** Context boundary proposed; exact enforcement deferred.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### TB-007 — Client to Package Vault

- **Source zone:** ZONE-004.
- **Destination zone:** ZONE-006.
- **Assets crossing:** Client-authorized actions affecting ASSET-001 through ASSET-005 and ASSET-011.
- **Authentication expectation:** Later exact client signer/account checks.
- **Authorization expectation:** Agreement- and state-bounded client rights only.
- **Integrity expectation:** Amount, destination, mint, and eligibility derive from authoritative agreement state.
- **Confidentiality expectation:** Public settlement metadata only.
- **Replay expectation:** Exact guards deferred to AIP-3.
- **Availability assumption:** Client key/wallet availability affects client-specific actions.
- **Authority on the source side:** Client may fund and exercise accepted client rights.
- **Authority on the destination side:** Package Vault enforces later accepted limits.
- **Failure behavior:** Refuse invalid action; preserve current state.
- **Abuse cases:** ABUSE-001, ABUSE-015, ABUSE-016, and ABUSE-028.
- **Proposed preventive controls:** Address inequality, state-bound destinations, and negative tests.
- **Proposed detective controls:** Public action/role audit and reconciliation.
- **Recovery expectation:** Later bounded exit/rotation only; no assumed key recovery.
- **Residual risk:** Compromise can exercise all client-permitted actions.
- **Later owning phase or ADR:** ADR-0007, AIP-3, and AIP-4.
- **Current status:** Proposed context boundary.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### TB-008 — Resolver to Package Vault

- **Source zone:** ZONE-004.
- **Destination zone:** ZONE-006.
- **Assets crossing:** Bounded resolution affecting ASSET-002, ASSET-003, ASSET-005, and ASSET-014.
- **Authentication expectation:** Later agreement-specific resolver signer check.
- **Authorization expectation:** Challenged-claim binary outcome only under later rules.
- **Integrity expectation:** Resolver cannot alter parties, amount, mint, unit price, units, or destinations.
- **Confidentiality expectation:** Public resolution result; private evidence does not cross.
- **Replay expectation:** Exact claim-state guards deferred.
- **Availability assumption:** Resolver may disappear; timeout outcome unresolved.
- **Authority on the source side:** Resolver chooses only a later-accepted bounded outcome.
- **Authority on the destination side:** Package Vault constrains outcome and executes settlement.
- **Failure behavior:** Ineligible/unbounded resolution fails closed; absence remains unresolved until later rule.
- **Abuse cases:** ABUSE-005 through ABUSE-008.
- **Proposed preventive controls:** Address separation, claim bounds, no arbitrary amount/destination.
- **Proposed detective controls:** Resolution audit, timing, and later abuse scenarios.
- **Recovery expectation:** Later timeout/exit; no replacement assumed.
- **Residual risk:** Resolver can choose a wrong bounded outcome or deny liveness.
- **Later owning phase or ADR:** ADR-0005, ADR-0007, ADR-0010, and AIP-3.
- **Current status:** Proposed; exact behavior unresolved.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### TB-009 — Protocol administrator to Package Vault

- **Source zone:** ZONE-004.
- **Destination zone:** ZONE-006.
- **Assets crossing:** Future configuration affecting ASSET-006, ASSET-009, and ASSET-028.
- **Authentication expectation:** Later administrator signer and rotation checks.
- **Authorization expectation:** Bounded future configuration/safety powers only.
- **Integrity expectation:** No principal withdrawal, resolution, payout redirection, or refund redirection.
- **Confidentiality expectation:** Public authority/configuration; key stays secret.
- **Replay expectation:** Exact governance guards deferred to AIP-4.
- **Availability assumption:** Lost key and denial effects remain unresolved.
- **Authority on the source side:** Administrator has no accepted substantive operational power yet.
- **Authority on the destination side:** Package Vault would enforce later accepted bounds.
- **Failure behavior:** Unauthorized financial action fails closed.
- **Abuse cases:** ABUSE-009 through ABUSE-011.
- **Proposed preventive controls:** Least privilege, role separation, and two-step rotation recommendation.
- **Proposed detective controls:** Public config/rotation monitoring.
- **Recovery expectation:** Later governance only; no owner override assumed.
- **Residual risk:** Bounded power may still cause denial or future-policy abuse.
- **Later owning phase or ADR:** ADR-0007, AIP-4, ADR-0011, and AIP-7.
- **Current status:** Proposed; powers unresolved.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### TB-010 — Upgrade authority to program loader

- **Source zone:** ZONE-011.
- **Destination zone:** ZONE-005.
- **Assets crossing:** ASSET-007, ASSET-008, ASSET-016, and ASSET-026.
- **Authentication expectation:** Loader-recognized upgrade authority under later deployment rules.
- **Authorization expectation:** Only later retained authority may replace logic.
- **Integrity expectation:** Reviewed artifact provenance must match deployed bytes.
- **Confidentiality expectation:** Public artifact/authority; secret upgrade material stays protected.
- **Replay expectation:** Loader/deployment mechanics deferred to AIP-6.
- **Availability assumption:** Loss may block upgrades; retention enables replacement.
- **Authority on the source side:** Upgrade role may have total logic-replacement capability.
- **Authority on the destination side:** Loader governs accepted deployment mutation.
- **Failure behavior:** Future release must fail closed without provenance/authorization.
- **Abuse cases:** ABUSE-012 through ABUSE-014 and ABUSE-025.
- **Proposed preventive controls:** Separate role, governance, provenance, and independent verification.
- **Proposed detective controls:** Public authority/program-version monitoring and byte verification.
- **Recovery expectation:** No recovery or rollback is assumed.
- **Residual risk:** A valid malicious upgrade can defeat all ordinary controls.
- **Later owning phase or ADR:** ADR-0017, AIP-4, AIP-6, and AIP-7.
- **Current status:** Future critical boundary.
- **Evidence classification:** EXTERNAL_SOURCE_FACT.

### TB-011 — Package Vault to standard SPL Token Program

- **Source zone:** ZONE-006.
- **Destination zone:** ZONE-007.
- **Assets crossing:** Constrained token-effect intent affecting ASSET-001 through ASSET-003.
- **Authentication expectation:** Later program/account authority under standard token rules.
- **Authorization expectation:** Package Vault receives no arbitrary privilege escalation.
- **Integrity expectation:** Token effects must match accepted settlement amounts/destinations.
- **Confidentiality expectation:** Public token metadata.
- **Replay expectation:** Exact CPI/account/state mechanics deferred.
- **Availability assumption:** Token program failure makes settlement attempt unsuccessful.
- **Authority on the source side:** Package Vault proposes product-authorized token effect.
- **Authority on the destination side:** SPL Token owns raw token-account effect.
- **Failure behavior:** No off-chain success and no partial fabricated outcome.
- **Abuse cases:** ABUSE-009, ABUSE-012, and ABUSE-013.
- **Proposed preventive controls:** Least privilege and separation of raw balance from liability.
- **Proposed detective controls:** Reconcile finalized token and Package Vault state.
- **Recovery expectation:** Later retry/exit under authoritative state; no balance-based invention.
- **Residual risk:** Incorrect future CPI/account logic could misdirect or lock value.
- **Later owning phase or ADR:** AIP-4.
- **Current status:** Conceptual only; exact token mechanics deferred.
- **Evidence classification:** EXTERNAL_SOURCE_FACT.

### TB-012 — Solana or RPC to indexer

- **Source zone:** ZONE-005 and ZONE-008.
- **Destination zone:** ZONE-009.
- **Assets crossing:** Public state/events used for ASSET-024 and ASSET-025.
- **Authentication expectation:** Endpoint/network/program identity validation later.
- **Authorization expectation:** Read/observe only.
- **Integrity expectation:** Finality, gaps, duplicates, account state, and program version are checked.
- **Confidentiality expectation:** Public data; no private enrichment.
- **Replay expectation:** Replays/duplicates are expected and handled later.
- **Availability assumption:** Observation may lag or fail.
- **Authority on the source side:** Solana owns finalized public state; RPC owns only its response.
- **Authority on the destination side:** Indexer owns only its projection.
- **Failure behavior:** Mark stale/unreconciled; do not fabricate missing state.
- **Abuse cases:** ABUSE-019 and ABUSE-020.
- **Proposed preventive controls:** Finalized current-state reconciliation and supported-version checks.
- **Proposed detective controls:** Gap, divergence, freshness, and provider disagreement alerts.
- **Recovery expectation:** Replay/rebuild from authoritative current state.
- **Residual risk:** Censorship or coordinated observation failure can delay truth.
- **Later owning phase or ADR:** ADR-0016, AIP-6, and AIP-7.
- **Current status:** Proposed observation boundary.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### TB-013 — Indexer ingestion to read model

- **Source zone:** ZONE-009.
- **Destination zone:** ZONE-009.
- **Assets crossing:** ASSET-024 and ASSET-025.
- **Authentication expectation:** Internal service identity later.
- **Authorization expectation:** Write derived projection only.
- **Integrity expectation:** Preserve provenance, freshness, version, and reconciliation state.
- **Confidentiality expectation:** Public-derived data only.
- **Replay expectation:** Idempotent rebuild mechanics deferred.
- **Availability assumption:** Read model may be lost and rebuilt.
- **Authority on the source side:** Indexer owns ingestion result.
- **Authority on the destination side:** Read model owns stored projection only.
- **Failure behavior:** Mark unavailable/stale; never promote to financial truth.
- **Abuse cases:** ABUSE-020.
- **Proposed preventive controls:** Derived-only schema and no financial mutation path.
- **Proposed detective controls:** Reconciliation and freshness monitoring.
- **Recovery expectation:** Rebuild from finalized public state.
- **Residual risk:** False reconciled labels can mislead users.
- **Later owning phase or ADR:** ADR-0016, AIP-6, and AIP-7.
- **Current status:** Proposed; technology unselected.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### TB-014 — Read model to frontend

- **Source zone:** ZONE-009.
- **Destination zone:** ZONE-003.
- **Assets crossing:** Derived ASSET-024 and ASSET-025 status.
- **Authentication expectation:** Future service/origin controls.
- **Authorization expectation:** Read/present only.
- **Integrity expectation:** Show source, freshness, finality, and reconciliation qualifier.
- **Confidentiality expectation:** Public-derived only; no private correlation enrichment.
- **Replay expectation:** Stale/cached responses remain visibly qualified.
- **Availability assumption:** Frontend may fall back only to separately qualified observations.
- **Authority on the source side:** Read model owns only its response/projection.
- **Authority on the destination side:** Frontend owns presentation only.
- **Failure behavior:** Display stale/unknown/unavailable; never financial success.
- **Abuse cases:** ABUSE-017, ABUSE-019, and ABUSE-020.
- **Proposed preventive controls:** Status vocabulary and authority links.
- **Proposed detective controls:** User-visible freshness and reconciliation discrepancies.
- **Recovery expectation:** Re-query/rebuild and compare authoritative state.
- **Residual risk:** Coordinated frontend/read-model compromise can mislead despite immutable chain state.
- **Later owning phase or ADR:** ADR-0016, ADR-0018, AIP-6, and AIP-7.
- **Current status:** Proposed presentation boundary.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### TB-015 — Private evidence store to authorized party

- **Source zone:** ZONE-010.
- **Destination zone:** ZONE-001, ZONE-002, or authorized human boundary under future policy.
- **Assets crossing:** ASSET-018 and ASSET-019; ASSET-020 only where verification requires it.
- **Authentication expectation:** Strong party/role authentication later.
- **Authorization expectation:** Claim-, party-, purpose-, and time-bounded access.
- **Integrity expectation:** Preserve provenance; access does not make evidence true.
- **Confidentiality expectation:** Critical least disclosure; no public-chain publication.
- **Replay expectation:** Download/share/reuse controls and audit deferred.
- **Availability assumption:** Evidence may be unavailable; no fabricated substitute.
- **Authority on the source side:** Store owns custody of evidence object under policy.
- **Authority on the destination side:** Authorized reader may assess within role, not gain fund authority.
- **Failure behavior:** Deny access or mark unavailable.
- **Abuse cases:** ABUSE-005, ABUSE-007, ABUSE-008, and ABUSE-023.
- **Proposed preventive controls:** Least privilege, scoped access, encryption at rest/in transit later, and no public identifiers.
- **Proposed detective controls:** Access audit and breach alerts without sensitive payload logging.
- **Recovery expectation:** Revoke future access and follow later incident process; disclosure cannot be undone.
- **Residual risk:** Authorized or compromised readers can exfiltrate evidence.
- **Later owning phase or ADR:** AIP-5 and AIP-7.
- **Current status:** Future; access policy unresolved.
- **Evidence classification:** RECOMMENDATION.

### TB-016 — Project owner to repository architecture decisions

- **Source zone:** Human/social governance outside runtime zones.
- **Destination zone:** Repository governance represented by ZONE-002 documentation context.
- **Assets crossing:** ASSET-027 and explicit owner gate responses.
- **Authentication expectation:** Repository/GitHub identity evidence within governed process.
- **Authorization expectation:** Project owner may accept, reject, amend, defer, or authorize bounded work.
- **Integrity expectation:** Exact response, date, scope, and decision status are recorded.
- **Confidentiality expectation:** Public decisions only; no private data or secrets.
- **Replay expectation:** Old decisions remain history and cannot silently answer a new gate.
- **Availability assumption:** No response means pending, never acceptance.
- **Authority on the source side:** Project owner has repository decision authority.
- **Authority on the destination side:** Repository records accepted history; it has no chain fund authority.
- **Failure behavior:** Stop at pending/ambiguous gate.
- **Abuse cases:** ABUSE-026.
- **Proposed preventive controls:** Canonical ADR metadata, append-only history, bounded work orders, and review.
- **Proposed detective controls:** Git diff/history and cross-document status checks.
- **Recovery expectation:** Explicit corrective/superseding decision; no silent rewrite.
- **Residual risk:** A compromised repository owner can create convincing false governance history until detected.
- **Later owning phase or ADR:** Repository governance and AIP-7 release governance.
- **Current status:** Active accepted governance boundary.
- **Evidence classification:** REPOSITORY_GOVERNANCE.

### TB-017 — Future CI and release process to deployment authority

- **Source zone:** ZONE-011.
- **Destination zone:** ZONE-011 and ZONE-005.
- **Assets crossing:** ASSET-007, ASSET-016, ASSET-026, and release evidence.
- **Authentication expectation:** Future release/deployment identities.
- **Authorization expectation:** Explicit release authorization separate from artifact production.
- **Integrity expectation:** Provenance binds reviewed source/build/artifact/deployment evidence.
- **Confidentiality expectation:** Secrets isolated from logs and artifacts.
- **Replay expectation:** Release identifiers/versions prevent stale substitution; mechanics deferred.
- **Availability assumption:** Pipeline outage blocks release, not existing settlement.
- **Authority on the source side:** CI produces evidence/artifact; no automatic financial authority.
- **Authority on the destination side:** Deployment/upgrade role authorizes later loader action.
- **Failure behavior:** Fail closed without provenance.
- **Abuse cases:** ABUSE-012, ABUSE-013, and ABUSE-025.
- **Proposed preventive controls:** Reproducibility, separation, approvals, and secret isolation later.
- **Proposed detective controls:** Artifact hash and deployed-byte verification.
- **Recovery expectation:** Incident response/rollback only after later design and rehearsal.
- **Residual risk:** Authorized pipeline compromise can substitute malicious bytes.
- **Later owning phase or ADR:** AIP-6 and AIP-7.
- **Current status:** Future; no workflow exists.
- **Evidence classification:** RECOMMENDATION.

### TB-018 — Future fee sponsor to transaction

- **Source zone:** ZONE-012.
- **Destination zone:** ZONE-005.
- **Assets crossing:** Fee-funded ASSET-023 transaction.
- **Authentication expectation:** Future sponsor policy/transaction signature as applicable.
- **Authorization expectation:** Fee payment only; cannot replace token owner or role signatures.
- **Integrity expectation:** Sponsor cannot change protected intent after required authorization.
- **Confidentiality expectation:** Fee payer and transaction relation are public.
- **Replay expectation:** Platform and future sponsor policy; exact mechanics deferred.
- **Availability assumption:** Sponsor can censor/delay; no availability guarantee.
- **Authority on the source side:** Sponsor decides whether to fund its fee.
- **Authority on the destination side:** Program and required signers still govern product action.
- **Failure behavior:** Delay/refusal is visible; no settlement fabricated.
- **Abuse cases:** ABUSE-024.
- **Proposed preventive controls:** Separate fee and token/product authorization.
- **Proposed detective controls:** Sponsorship refusal/latency metrics later.
- **Recovery expectation:** Another later-authorized payer may submit.
- **Residual risk:** Sponsor can correlate, censor, or condition service.
- **Later owning phase or ADR:** ADR-0019, AIP-6, and AIP-7.
- **Current status:** Future only.
- **Evidence classification:** EXTERNAL_SOURCE_FACT.

### TB-019 — Future source adapter to source platform

- **Source zone:** ZONE-013.
- **Destination zone:** ZONE-001.
- **Assets crossing:** Acknowledgements/reconciliation for ASSET-021; no settlement command.
- **Authentication expectation:** Mutual origin authentication later.
- **Authorization expectation:** Adapter reads only allowed event/revision data and may return bounded processing status.
- **Integrity expectation:** Source revision remains authoritative.
- **Confidentiality expectation:** No bulk/private leakage beyond allowed fields.
- **Replay expectation:** Future revision/idempotency contract.
- **Availability assumption:** Source remains usable without adapter.
- **Authority on the source side:** Adapter owns processing acknowledgement only.
- **Authority on the destination side:** Source owns private records and workflow.
- **Failure behavior:** Queue/retry/quarantine future; never block private service.
- **Abuse cases:** ABUSE-021 and ABUSE-022.
- **Proposed preventive controls:** Least access, independent operation, and minimized interface.
- **Proposed detective controls:** Source/adapter revision mismatch alerts.
- **Recovery expectation:** Reconcile processing without rewriting source or settlement.
- **Residual risk:** Common operator control may weaken independent monitoring.
- **Later owning phase or ADR:** AIP-5 and ADR-0015.
- **Current status:** Future only; no LuKul access authorized.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### TB-020 — Package Vault to future settlement-backend migration boundary

- **Source zone:** ZONE-006.
- **Destination zone:** Future conforming backend outside the current MVP zones.
- **Assets crossing:** Versioned public settlement state/evidence for ASSET-001 through ASSET-006 and ASSET-026.
- **Authentication expectation:** Future backend/deployment identity verification.
- **Authorization expectation:** Explicit owner-approved migration only.
- **Integrity expectation:** Conformance, authority transfer, conservation, and reconciliation are proven.
- **Confidentiality expectation:** Public settlement data only; private source/evidence excluded.
- **Replay expectation:** Duplicate settlement across backends MUST be prevented by later migration design.
- **Availability assumption:** Migration MUST NOT strand existing bounded exits.
- **Authority on the source side:** Package Vault remains authority for its accepted settlement state until explicit transfer.
- **Authority on the destination side:** New backend gains authority only after accepted transfer evidence.
- **Failure behavior:** Stop migration and retain prior authority; never infer cutover.
- **Abuse cases:** ABUSE-013, ABUSE-020, ABUSE-025, and ABUSE-026.
- **Proposed preventive controls:** Full conformance, conservation, version, and cutover review.
- **Proposed detective controls:** Parallel reconciliation without dual-authority ambiguity.
- **Recovery expectation:** Revert to prior authoritative boundary only under later accepted migration rules.
- **Residual risk:** In-flight obligations or semantic mismatch may strand/misstate value.
- **Later owning phase or ADR:** ADR-0021 reassessment, ADR-0006, AIP-4, AIP-6, and AIP-7.
- **Current status:** Future; no second MVP backend.
- **Evidence classification:** RECOMMENDATION.

## 6. Accepted trust assumptions

- The project owner is authoritative for repository ADR and phase gates; that
  human/social authority is not chain financial authority.
- Private source platforms are authoritative for private service records,
  terms, delivery events, and corrections within their domain.
- Package Vault is the selected reference-kernel strategy. Its proposed
  financial authority remains pending ADR-0006 and AIP-2C acceptance.
- Solana consensus is authoritative for finalized public execution, while the
  standard SPL Token Program is authoritative for finalized raw token state.
- A wallet/key controller can cause signatures to be produced; a signature
  binds a key to bytes, not to comprehension or real-world identity.
- The accepted minimum address rules are `client != provider`, provider may
  equal claim submitter, and resolver differs from client, provider, claim
  submitter, and protocol administrator.
- A distinct claim submitter is proposal/cancellation only.
- LuKul remains outside the MVP dependency graph and inaccessible in this
  phase.
- No frontend, RPC, indexer, reconciler, adapter, read model, evidence store,
  source platform, fee sponsor, or other supporting operational system has
  financial authority by virtue of that role.

## 7. Proposed trust assumptions

- **Proposed:** Resolver action is limited to a later-defined binary,
  claim-bounded outcome.
- **Proposed:** Future administrator powers follow least privilege and exclude
  principal withdrawal, redirection, resolution, and implied upgrade power.
- **Proposed:** Indexer/read-model output exposes freshness, finality, version,
  and reconciliation state.
- **Proposed:** Future release infrastructure preserves artifact provenance and
  fails closed when it cannot bind reviewed artifacts to deployment.
- **Proposed:** Future adapters authenticate source origin and minimize data
  before egress.
- **Proposed:** Future evidence access is authenticated and claim/party/purpose
  scoped.
- **Unresolved:** Operational control of upgrade authority can be separated
  from administrator, resolver, deployment, and repository roles.
- **Proposed:** Future fee sponsorship remains a fee boundary only and cannot
  replace token-owner or product-role authorization.

## 8. Explicit non-assumptions

BumpBox does not assume that different addresses mean different humans or
beneficial owners. It does not assume resolver neutrality, absence of
collusion, absence of custodial control, or user comprehension from a
signature. It does not assume frontend integrity, wallet integrity, RPC
honesty/completeness, indexer correctness, adapter correctness, source-platform
correctness outside the private source domain, or that source events directly
prove payment eligibility.

BumpBox also does not assume that upgrade authority is benign, commitments make
private data confidential, public-chain metadata is anonymous, fee sponsorship
is walletless, any external system is available, or eligible execution occurs
without a transaction submitter. Production security, legal suitability,
resolver fairness, guaranteed refunds, and real-world controller independence
are explicitly not assumed.

## 9. Privileged actors and superusers

Legend for consequence cells: `no` means no capability by virtue of the role;
`yes P/D/R/X` means possible with preventive, detective, recovery, and
fundamentally residual treatment respectively; a missing letter means that
treatment is not currently credible. All controls are proposed or later unless
identified as an accepted negative authority.

| Privileged actor | Authority category / assets | Direct theft | Incorrect payout | Refund denial | Denial of service | Logic replacement | Misleading presentation | Private disclosure | Service-truth falsification | Settlement-truth falsification | Reconciliation suppression | Release compromise | Later owner |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Upgrade authority | Deployment/superuser; ASSET-001–008, ASSET-026 | yes P/D/R/X | yes P/D/R/X | yes P/D/R/X | yes P/D/R/X | yes P/D/R/X | yes D/R/X | indirect X | indirect X | yes P/D/R/X | yes D/R/X | yes P/D/R/X | ADR-0017, AIP-4/6/7 |
| Protocol administrator | Administrative/policy; ASSET-006, ASSET-009, ASSET-028 | no | no | indirect P/D/R/X | yes P/D/R/X | no | indirect D/R | no | no | no | indirect D/R | no | AIP-4, ADR-0011, AIP-7 |
| Resolver | Bounded financial eligibility; ASSET-002, ASSET-003, ASSET-005, ASSET-010 | no arbitrary theft | yes P/D/R/X within bound | yes P/D/R/X within bound | yes P/D/R/X | no | indirect D/R | yes P/D/R/X if evidence access | no | no arbitrary state; bounded result | no | no | ADR-0005/0010, AIP-3/5 |
| Project/repository owner | Human/social governance; ASSET-027 | no | no | no | yes D/R/X for governance | no chain power | yes P/D/R/X | yes P/D/R/X through repository disclosure | yes D/R/X in documents only | no chain state | yes D/R/X in governance records | yes P/D/R/X | Repository governance, AIP-7 |
| Deployment operator | Deployment; ASSET-007, ASSET-026 | indirect P/D/R/X | indirect P/D/R/X | indirect P/D/R/X | yes P/D/R/X | only through authorized deployment path P/D/R/X | yes D/R | no by role | no | indirect P/D/R/X | no | yes P/D/R/X | AIP-6/7 |
| CI/release operator | Release infrastructure; ASSET-007, ASSET-016, ASSET-026 | indirect P/D/R/X | indirect P/D/R/X | indirect P/D/R/X | yes P/D/R/X | indirect P/D/R/X | yes D/R | yes P/D/R/X for release secrets | no | indirect P/D/R/X | no | yes P/D/R/X | AIP-6/7 |
| Wallet provider/custodian | Key control; ASSET-011–016, ASSET-023 | yes within controlled keys P/D/R/X | yes within permitted actions P/D/R/X | yes P/D/R/X | yes P/D/R/X | only if upgrade key controlled | yes P/D/R/X | yes P/D/R/X | no source authority | no independent chain rewrite | no | no release-pipeline power | AIP-6/7, ADR-0018 |
| RPC provider | Observation/submission; ASSET-024, ASSET-025 | no | no | no direct | yes D/R/X | no | yes P/D/R/X | query metadata P/D/R/X | no | no | yes P/D/R/X | no | ADR-0016, AIP-6/7 |
| Indexer operator | Observation/reconciliation influence; ASSET-024, ASSET-025 | no | no | no direct | yes D/R/X | no | yes P/D/R/X | public aggregation P/D/R/X | no | no | yes P/D/R/X | no | ADR-0016, AIP-6/7 |
| Source-platform operator | Private-domain authority; ASSET-017–019 | no | indirect false intent P/D/R/X | indirect false intent P/D/R/X | yes D/R/X for source workflow | no | yes D/R/X in source views | yes P/D/R/X | yes P/D/R/X | no | no | no | AIP-5/7 |
| Adapter operator | Intent integrity/availability; ASSET-021, ASSET-022 | no | no direct | no direct | yes D/R/X for intent | no | yes D/R/X | yes P/D/R/X at boundary | no source authority | no | no | no | AIP-5/7 |

Mandatory conclusions follow from the table: upgrade authority is the most
powerful potential chain superuser; protocol administrator MUST NOT withdraw
principal; resolver can still choose a wrong bounded outcome; project-owner
documentation authority is not chain authority; infrastructure can mislead or
censor without becoming financial authority; source authority remains private-
domain authority; and adapter influence is intent integrity/availability only.

```mermaid
flowchart TD
  PARTY["Ordinary client/provider roles: later bounded principal actions"]
  SUB["Claim submitter: eligibility intent only"]
  RES["Resolver: bounded challenged-claim outcome"]
  ADM["Protocol administrator: future bounded policy/safety"]
  UPG["Upgrade authority: potential total logic replacement"]
  DEP["Deployment/release operator: artifact influence"]
  SRC["Source operator: private service truth"]
  OBS["Frontend/RPC/indexer: observation and presentation"]
  FUNDS["Package Vault financial boundary"]
  PARTY -->|later accepted actions| FUNDS
  SUB -->|propose/cancel eligibility only| FUNDS
  RES -->|bounded outcome only| FUNDS
  ADM -->|future non-principal controls only| FUNDS
  UPG -->|may replace logic if retained| FUNDS
  DEP -.->|artifact path; no ordinary funds| UPG
  SRC -.->|sanitized intent only| SUB
  OBS -.->|observe/present only| PARTY
  ADM --> XADM["PROHIBITED: withdraw, redirect, or resolve"]
  SUB --> XSUB["PROHIBITED: release or redirect"]
  OBS --> XOBS["PROHIBITED: authorize funds"]
  SRC --> XSRC["PROHIBITED: authorize funds"]
  classDef blocked fill:#fee,stroke:#b00,color:#600
  class XADM,XSUB,XOBS,XSRC blocked
```

## 10. Compromise and abuse cases

The record heading supplies Abuse ID and Abuse-case name.

### ABUSE-001 — Compromised client key

- **Threat actor:** Key thief, custodian, malware, or social engineer.
- **Compromised role or system:** Client key/controller.
- **Protected assets affected:** ASSET-001, ASSET-003, ASSET-011, and ASSET-023.
- **Preconditions:** Attacker can produce client signatures.
- **Capability gained:** Client-permitted actions only.
- **Capability explicitly not gained:** Provider, resolver, administrator, submitter, or upgrade authority.
- **Preventive architecture control:** Least-privilege client actions, state-bound amount/destination, and later signer-negative tests.
- **Detective control:** Public action audit, wallet alerts, and reconciliation later.
- **Recovery or exit:** Later key/role recovery and bounded exits; none assumed now.
- **Residual risk:** Valid malicious client actions may be irreversible.
- **Later test family:** Client signer and negative-authority tests.
- **Later owning phase or ADR:** AIP-3, AIP-6, and AIP-7.
- **Severity:** Critical.
- **Current status:** Proposed abuse case; controls not implemented.
- **Evidence classification:** INFERENCE.

### ABUSE-002 — Compromised provider key

- **Threat actor:** Key thief, custodian, malware, or social engineer.
- **Compromised role or system:** Provider key/controller.
- **Protected assets affected:** ASSET-002, ASSET-012, and ASSET-022.
- **Preconditions:** Attacker can produce provider signatures.
- **Capability gained:** Provider-permitted proposal and later eligible actions.
- **Capability explicitly not gained:** Self-approval, challenged-claim resolution, client rights, or administrator power.
- **Preventive architecture control:** Role separation and explicit negative authority.
- **Detective control:** Agreement/claim action monitoring.
- **Recovery or exit:** Later rotation/cancellation and party response rules.
- **Residual risk:** False proposals and denial may harm client/provider workflow.
- **Later test family:** Provider signer and self-approval rejection tests.
- **Later owning phase or ADR:** AIP-3, AIP-6, and AIP-7.
- **Severity:** High.
- **Current status:** Proposed abuse case.
- **Evidence classification:** INFERENCE.

### ABUSE-003 — Compromised claim-submitter key

- **Threat actor:** Key thief, malicious operator, custodian, or source/adapter attacker.
- **Compromised role or system:** Claim submitter.
- **Protected assets affected:** ASSET-005, ASSET-013, and ASSET-022.
- **Preconditions:** Attacker can submit as the configured claim submitter.
- **Capability gained:** Eligible claim proposal/cancellation only.
- **Capability explicitly not gained:** Approval, rejection, challenge, resolution, release, redirection, administration, or principal receipt.
- **Preventive architecture control:** Narrow role and later eligibility/state guards.
- **Detective control:** Claim-intent and cancellation audit.
- **Recovery or exit:** Later submitter rotation/cancellation policy; unresolved.
- **Residual risk:** Spam/false intent can create disputes and liveness cost.
- **Later test family:** Submitter negative-authority and eligibility tests.
- **Later owning phase or ADR:** ADR-0007, AIP-3, and AIP-5.
- **Severity:** High.
- **Current status:** Proposed abuse case.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ABUSE-004 — Malicious claim submitter

- **Threat actor:** Authorized but malicious submitter.
- **Compromised role or system:** Claim-submitter role without key compromise.
- **Protected assets affected:** ASSET-005, ASSET-022, and party liveness.
- **Preconditions:** Role is valid and a later eligibility boundary is reached.
- **Capability gained:** Repeated or strategically timed eligible intent.
- **Capability explicitly not gained:** Any release or destination discretion.
- **Preventive architecture control:** One unresolved claim, bounded proposal/cancellation, and no financial authority.
- **Detective control:** Rate/behavior and claim audit later.
- **Recovery or exit:** Later cancellation/rotation and spam policy.
- **Residual risk:** Operational burden and public linkability.
- **Later test family:** Adversarial submitter and duplicate-intent tests.
- **Later owning phase or ADR:** AIP-3 and AIP-5.
- **Severity:** High.
- **Current status:** Proposed abuse case.
- **Evidence classification:** INFERENCE.

### ABUSE-005 — Malicious resolver

- **Threat actor:** Authorized resolver acting dishonestly.
- **Compromised role or system:** Resolver.
- **Protected assets affected:** ASSET-002, ASSET-003, ASSET-005, ASSET-010, and ASSET-019.
- **Preconditions:** A challenged claim awaits resolution.
- **Capability gained:** Choose one later-accepted bounded outcome.
- **Capability explicitly not gained:** Arbitrary amount, destination, parties, mint, unit price, or administrator/upgrade power.
- **Preventive architecture control:** Claim-bounded binary authority and address separation.
- **Detective control:** Public resolution/timing audit and evidence-access log later.
- **Recovery or exit:** Later timeout/appeal is not assumed; exact outcome remains open.
- **Residual risk:** Wrong bounded outcome and privacy misuse remain possible.
- **Later test family:** Resolver-bound and wrong-outcome scenarios.
- **Later owning phase or ADR:** ADR-0005, ADR-0010, AIP-3, and AIP-5.
- **Severity:** Critical.
- **Current status:** Proposed abuse case.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ABUSE-006 — Resolver disappearance

- **Threat actor:** Lost key, unavailable resolver, censoring custodian, or operational outage.
- **Compromised role or system:** Resolver availability.
- **Protected assets affected:** ASSET-002, ASSET-003, ASSET-005, and ASSET-028.
- **Preconditions:** A challenged claim requires resolver action.
- **Capability gained:** No malicious mutation; liveness is withheld.
- **Capability explicitly not gained:** Amount/destination selection or authority transfer.
- **Preventive architecture control:** A later-proven bounded timeout/exit is required.
- **Detective control:** Resolver deadline/availability scenarios later.
- **Recovery or exit:** Resolver-timeout result remains unresolved.
- **Residual risk:** Principal may remain locked until a correct liveness rule exists.
- **Later test family:** Resolver-loss and timeout-boundary scenarios.
- **Later owning phase or ADR:** ADR-0010, AIP-2B.4, and AIP-3.
- **Severity:** Critical.
- **Current status:** Open critical risk.
- **Evidence classification:** UNKNOWN.

### ABUSE-007 — Resolver and provider collusion

- **Threat actor:** Resolver/provider common controller or coordinated actors.
- **Compromised role or system:** Nominally separated provider and resolver.
- **Protected assets affected:** ASSET-001 through ASSET-005 and ASSET-010.
- **Preconditions:** Address inequality exists but controllers collude.
- **Capability gained:** Provider intent plus wrong bounded resolution.
- **Capability explicitly not gained:** Arbitrary amount/destination beyond authoritative agreement constraints.
- **Preventive architecture control:** Accepted address inequality and bounded resolver outcome.
- **Detective control:** Public linkage and later governance/behavior review.
- **Recovery or exit:** No real-world independence remedy is assumed.
- **Residual risk:** Address checks cannot prevent collusion.
- **Later test family:** Collusion and controller-overlap threat scenarios.
- **Later owning phase or ADR:** ADR-0007, AIP-2B.4, and AIP-7.
- **Severity:** Critical.
- **Current status:** Residual real-world risk.
- **Evidence classification:** ACCEPTED_DECISION.

### ABUSE-008 — Resolver and client collusion

- **Threat actor:** Resolver/client common controller or coordinated actors.
- **Compromised role or system:** Nominally separated client and resolver.
- **Protected assets affected:** ASSET-002 through ASSET-005 and ASSET-010.
- **Preconditions:** Distinct addresses but common control/collusion.
- **Capability gained:** Client challenge plus wrong bounded resolution.
- **Capability explicitly not gained:** Arbitrary amount/destination or provider-key action.
- **Preventive architecture control:** Address inequality and agreement-bound result.
- **Detective control:** Public linkage and later governance review.
- **Recovery or exit:** No controller-independence remedy is assumed.
- **Residual risk:** Address checks cannot prove neutrality.
- **Later test family:** Collusion and bounded-outcome scenarios.
- **Later owning phase or ADR:** ADR-0007, AIP-2B.4, and AIP-7.
- **Severity:** Critical.
- **Current status:** Residual real-world risk.
- **Evidence classification:** ACCEPTED_DECISION.

### ABUSE-009 — Compromised protocol administrator

- **Threat actor:** Key thief, custodian, or insider.
- **Compromised role or system:** Protocol administrator.
- **Protected assets affected:** ASSET-006, ASSET-009, and ASSET-028.
- **Preconditions:** Administrator powers are later activated and key control is lost.
- **Capability gained:** Only later-accepted administrative capabilities.
- **Capability explicitly not gained:** Principal withdrawal/redirection, resolver, or upgrade authority.
- **Preventive architecture control:** Least privilege, separation, and two-step rotation recommendation.
- **Detective control:** Public configuration/rotation monitoring.
- **Recovery or exit:** Later revocation/recovery; not assumed.
- **Residual risk:** Compromise may deny service or alter future defaults.
- **Later test family:** Administrator negative-authority and rotation tests.
- **Later owning phase or ADR:** AIP-4, ADR-0011, and AIP-7.
- **Severity:** High.
- **Current status:** Proposed abuse case; powers unresolved.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ABUSE-010 — Malicious protocol administrator

- **Threat actor:** Authorized administrator abusing bounded powers.
- **Compromised role or system:** Administrative governance.
- **Protected assets affected:** ASSET-006, ASSET-009, and ASSET-028.
- **Preconditions:** Future configuration/pause powers exist.
- **Capability gained:** Misuse of those exact powers.
- **Capability explicitly not gained:** Withdrawal, payout/refund redirection, resolution, or upgrade by implication.
- **Preventive architecture control:** Explicit negative authority and future/existing-agreement separation.
- **Detective control:** Public policy/configuration change audit.
- **Recovery or exit:** Later rotation/revocation and bounded exits.
- **Residual risk:** Lawful-but-harmful denial or defaults remain possible.
- **Later test family:** Administrator abuse and bounded-exit scenarios.
- **Later owning phase or ADR:** AIP-4, ADR-0011, and AIP-7.
- **Severity:** High.
- **Current status:** Proposed abuse case.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ABUSE-011 — Lost protocol-administrator key

- **Threat actor:** Accidental loss, unavailable custodian, or destroyed key.
- **Compromised role or system:** Administrator availability.
- **Protected assets affected:** ASSET-009 and future configuration availability.
- **Preconditions:** Role is active and no accepted recovery path exists.
- **Capability gained:** None; authority becomes unavailable.
- **Capability explicitly not gained:** No substitute role gains authority automatically.
- **Preventive architecture control:** Two-step rotation/recovery planning before activation.
- **Detective control:** Authority health/rotation monitoring later.
- **Recovery or exit:** Later governance; no implicit owner override.
- **Residual risk:** Configuration or safety response may be permanently unavailable.
- **Later test family:** Lost-admin-key and rotation-interruption scenarios.
- **Later owning phase or ADR:** AIP-4 and AIP-7.
- **Severity:** High.
- **Current status:** Unresolved lifecycle risk.
- **Evidence classification:** INFERENCE.

### ABUSE-012 — Compromised upgrade authority

- **Threat actor:** Key thief, malicious quorum, custodian, or insider.
- **Compromised role or system:** Upgrade authority.
- **Protected assets affected:** ASSET-001 through ASSET-008, ASSET-016, ASSET-026, and ASSET-028.
- **Preconditions:** Upgrade authority is retained and compromised.
- **Capability gained:** Potential replacement of all program logic.
- **Capability explicitly not gained:** No ordinary agreement action by virtue of the role before replacement.
- **Preventive architecture control:** Later governance, separation, provenance, and possible revocation.
- **Detective control:** Public authority/program-byte monitoring.
- **Recovery or exit:** Not assumed; later incident/migration plan required.
- **Residual risk:** Valid malicious replacement may defeat every ordinary control.
- **Later test family:** Upgrade-compromise and byte-substitution scenarios.
- **Later owning phase or ADR:** ADR-0017, AIP-2B.4, AIP-4, AIP-6, and AIP-7.
- **Severity:** Critical.
- **Current status:** Critical unresolved superuser risk.
- **Evidence classification:** EXTERNAL_SOURCE_FACT.

### ABUSE-013 — Malicious program upgrade

- **Threat actor:** Authorized malicious upgrade controller or compromised release path.
- **Compromised role or system:** Executable logic.
- **Protected assets affected:** All financial and authority assets.
- **Preconditions:** Malicious bytes are validly deployed.
- **Capability gained:** Logic-defined theft, denial, falsification, or policy replacement.
- **Capability explicitly not gained:** Private source truth outside systems, although logic may misrepresent it.
- **Preventive architecture control:** Retention decision, governance, provenance, independent verification, and exit planning later.
- **Detective control:** Deployed-byte/version monitoring and reconciliation anomalies.
- **Recovery or exit:** Later rollback/migration/incident process; none assumed.
- **Residual risk:** Detection may occur after irreversible public effects.
- **Later test family:** Malicious-upgrade and invariant-regression scenarios.
- **Later owning phase or ADR:** ADR-0017, AIP-4, AIP-6, and AIP-7.
- **Severity:** Critical.
- **Current status:** Critical unresolved risk.
- **Evidence classification:** INFERENCE.

### ABUSE-014 — Lost upgrade-authority key

- **Threat actor:** Accidental loss, destroyed quorum, or unavailable custodian.
- **Compromised role or system:** Upgrade-authority availability.
- **Protected assets affected:** ASSET-007, ASSET-008, ASSET-016, and ASSET-028.
- **Preconditions:** Authority is retained without a usable recovery path.
- **Capability gained:** None; fixes/rotation may become impossible.
- **Capability explicitly not gained:** No other role inherits upgrade authority.
- **Preventive architecture control:** Later retention/revocation/recovery decision before deployment.
- **Detective control:** Authority-health rehearsal and monitoring later.
- **Recovery or exit:** MUST NOT be assumed.
- **Residual risk:** Permanent inability to fix logic or prove safe immutability intent.
- **Later test family:** Authority-loss and recovery-failure scenarios.
- **Later owning phase or ADR:** ADR-0017, AIP-2B.4, AIP-4, and AIP-7.
- **Severity:** Critical.
- **Current status:** Critical unresolved lifecycle risk.
- **Evidence classification:** INFERENCE.

### ABUSE-015 — One beneficial owner controls nominally distinct addresses

- **Threat actor:** Common beneficial owner or colluding organization.
- **Compromised role or system:** Address-level separation assumption.
- **Protected assets affected:** ASSET-001 through ASSET-010 and ASSET-027.
- **Preconditions:** Accepted inequalities pass while control is common.
- **Capability gained:** Combined capabilities of controlled roles.
- **Capability explicitly not gained:** Capabilities outside those roles unless logic/governance is also compromised.
- **Preventive architecture control:** Do not claim independence; minimize incompatible overlaps; later governance where justified.
- **Detective control:** Public linkage/behavior and disclosure, without identity claims.
- **Recovery or exit:** No on-chain identity proof or automatic remedy.
- **Residual risk:** Address inequality is insufficient for real-world separation.
- **Later test family:** Common-controller threat and role-composition analysis.
- **Later owning phase or ADR:** ADR-0007 and AIP-7.
- **Severity:** High.
- **Current status:** Explicit residual risk.
- **Evidence classification:** ACCEPTED_DECISION.

### ABUSE-016 — Custodial wallet controls multiple roles

- **Threat actor:** Custodian, wallet provider, or compromised custody platform.
- **Compromised role or system:** Multiple nominal role addresses.
- **Protected assets affected:** ASSET-006 and ASSET-011 through ASSET-016.
- **Preconditions:** Different addresses depend on one custodian/controller.
- **Capability gained:** Combined signing/censorship/recovery influence.
- **Capability explicitly not gained:** Program authority not represented by controlled keys.
- **Preventive architecture control:** Explicit custodial-control limitation and later operational separation.
- **Detective control:** Custody disclosure and controller-overlap review later.
- **Recovery or exit:** Move/rotate roles only under later lifecycle rules.
- **Residual risk:** Public addresses do not reveal common custody reliably.
- **Later test family:** Custodial-overlap and combined-role scenarios.
- **Later owning phase or ADR:** ADR-0007, AIP-6, and AIP-7.
- **Severity:** High.
- **Current status:** Explicit residual risk.
- **Evidence classification:** INFERENCE.

### ABUSE-017 — Hostile frontend constructs misleading transaction

- **Threat actor:** Frontend operator, dependency attacker, or compromised origin.
- **Compromised role or system:** Browser/frontend.
- **Protected assets affected:** ASSET-001, ASSET-011 through ASSET-013, ASSET-022, and ASSET-023.
- **Preconditions:** User trusts hostile presentation and wallet accepts request.
- **Capability gained:** Construct/present deceptive intent and request signing.
- **Capability explicitly not gained:** Independent signature or bypass of later program authorization.
- **Preventive architecture control:** Independent wallet preview and least-privilege program checks.
- **Detective control:** Receipt/intended-byte comparison and origin monitoring later.
- **Recovery or exit:** Unsigned intent discarded; signed effects may be irreversible.
- **Residual risk:** User may knowingly or unknowingly authorize dangerous bytes.
- **Later test family:** Signing-origin, preview-mismatch, and phishing scenarios.
- **Later owning phase or ADR:** ADR-0018, AIP-6, and AIP-7.
- **Severity:** Critical.
- **Current status:** Proposed abuse case.
- **Evidence classification:** INFERENCE.

### ABUSE-018 — Malicious wallet conceals transaction meaning

- **Threat actor:** Wallet provider/custodian or compromised wallet.
- **Compromised role or system:** Wallet/key-custody zone.
- **Protected assets affected:** ASSET-011 through ASSET-016 and ASSET-023.
- **Preconditions:** Wallet can produce valid signatures and misrepresent bytes.
- **Capability gained:** Sign/censor for controlled keys and mislead presentation.
- **Capability explicitly not gained:** Roles/keys it does not control or program authority beyond valid signatures.
- **Preventive architecture control:** Program least privilege, transaction simulation/preview later, and controller disclosure.
- **Detective control:** Independent receipt/byte inspection and on-chain monitoring later.
- **Recovery or exit:** Rotate/revoke where later supported; no current recovery promise.
- **Residual risk:** Signature remains valid despite concealed meaning.
- **Later test family:** Malicious-wallet and signer-boundary scenarios.
- **Later owning phase or ADR:** ADR-0018, AIP-6, and AIP-7.
- **Severity:** Critical.
- **Current status:** Proposed abuse case.
- **Evidence classification:** INFERENCE.

### ABUSE-019 — Stale or malicious RPC response

- **Threat actor:** RPC provider, network attacker, or faulty endpoint.
- **Compromised role or system:** RPC observation.
- **Protected assets affected:** ASSET-024 and ASSET-025; user decisions indirectly.
- **Preconditions:** Consumer trusts one stale/false response.
- **Capability gained:** Mislead, censor, delay, or provide inconsistent observations.
- **Capability explicitly not gained:** Rewrite finalized state or authorize funds.
- **Preventive architecture control:** Qualified status and finalized current-state reconciliation.
- **Detective control:** Provider/status/account cross-checks and freshness alerts.
- **Recovery or exit:** Retry and reconcile against restored authoritative observation.
- **Residual risk:** Coordinated/censored observation can delay detection.
- **Later test family:** RPC divergence, staleness, and outage scenarios.
- **Later owning phase or ADR:** ADR-0016, AIP-6, and AIP-7.
- **Severity:** High.
- **Current status:** Proposed abuse case.
- **Evidence classification:** EXTERNAL_SOURCE_FACT.

### ABUSE-020 — Compromised indexer marks stale state reconciled

- **Threat actor:** Indexer/reconciliation operator or attacker.
- **Compromised role or system:** Indexer/read model/reconciler.
- **Protected assets affected:** ASSET-024 and ASSET-025.
- **Preconditions:** Consumers trust a false reconciled label.
- **Capability gained:** Misleading presentation and reconciliation suppression.
- **Capability explicitly not gained:** Mutation of finalized chain settlement.
- **Preventive architecture control:** Rebuildability, provenance, finality/version checks, and no financial write path.
- **Detective control:** Independent authoritative-state comparison and alerts.
- **Recovery or exit:** Mark unreconciled and rebuild projection.
- **Residual risk:** Users may act on false status before detection.
- **Later test family:** Projection divergence and false-reconciliation scenarios.
- **Later owning phase or ADR:** ADR-0016, AIP-6, and AIP-7.
- **Severity:** High.
- **Current status:** Proposed abuse case.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ABUSE-021 — Source-platform operator fabricates a service event

- **Threat actor:** Malicious/compromised source operator.
- **Compromised role or system:** Private source authority.
- **Protected assets affected:** ASSET-017, ASSET-018, ASSET-021, and ASSET-022.
- **Preconditions:** Source creates a false but authoritative private record.
- **Capability gained:** Falsify source-domain service truth and future intent input.
- **Capability explicitly not gained:** Direct release, settlement authority, or bypass of party/resolver/program rules.
- **Preventive architecture control:** Source provenance, review, minimized intent, and no fund authority.
- **Detective control:** Source audit/correction and discrepancy review later.
- **Recovery or exit:** Source correction/revision; finalized settlement is not automatically rewritten.
- **Residual risk:** False intent can trigger claims/disputes and private harm.
- **Later test family:** False-source-event and correction/reconciliation scenarios.
- **Later owning phase or ADR:** AIP-5.
- **Severity:** High.
- **Current status:** Proposed abuse case.
- **Evidence classification:** INFERENCE.

### ABUSE-022 — Adapter drops, reorders, or duplicates intent

- **Threat actor:** Faulty/malicious adapter, replay actor, or operator.
- **Compromised role or system:** Adapter processing.
- **Protected assets affected:** ASSET-021, ASSET-022, and workflow availability.
- **Preconditions:** Future adapter boundary exists.
- **Capability gained:** Delay, omit, reorder, duplicate, or alter sanitized intent.
- **Capability explicitly not gained:** Service-truth authority or direct fund release.
- **Preventive architecture control:** Revision/idempotency contract, minimization, and intent-only boundary later.
- **Detective control:** Source/adapter reconciliation and duplicate/gap alerts.
- **Recovery or exit:** Replay/reprocess under future rules; never repair chain state from adapter.
- **Residual risk:** Operational disputes and delayed claims.
- **Later test family:** Adapter duplicate/reorder/retry scenarios.
- **Later owning phase or ADR:** AIP-5 and ADR-0015.
- **Severity:** High.
- **Current status:** Future abuse case.
- **Evidence classification:** PROPOSED_ARCHITECTURE.

### ABUSE-023 — Evidence-store operator leaks private evidence

- **Threat actor:** Malicious operator, insider, or external attacker.
- **Compromised role or system:** Private evidence store.
- **Protected assets affected:** ASSET-018, ASSET-019, and ASSET-020.
- **Preconditions:** Evidence is stored and operator/access control is compromised.
- **Capability gained:** Disclose, correlate, withhold, or tamper with private evidence.
- **Capability explicitly not gained:** Chain settlement mutation by virtue of store role.
- **Preventive architecture control:** Data minimization, scoped access, encryption/secret handling later, and no public identifiers.
- **Detective control:** Access/breach audit without payload logging.
- **Recovery or exit:** Revoke access and incident response; disclosure cannot be undone.
- **Residual risk:** Critical irreversible privacy harm.
- **Later test family:** Evidence access, exfiltration, and retention scenarios.
- **Later owning phase or ADR:** AIP-5 and AIP-7.
- **Severity:** Critical.
- **Current status:** Critical unresolved private-domain risk.
- **Evidence classification:** INFERENCE.

### ABUSE-024 — Fee sponsor censors or delays a transaction

- **Threat actor:** Future sponsor/operator.
- **Compromised role or system:** Fee-sponsor availability/policy.
- **Protected assets affected:** ASSET-023 and ASSET-028.
- **Preconditions:** User relies on sponsorship.
- **Capability gained:** Refuse, delay, correlate, or condition fee payment.
- **Capability explicitly not gained:** Replace required signatures, choose settlement amount/destination, or move tokens.
- **Preventive architecture control:** Keep sponsorship separable and never required for authority.
- **Detective control:** Sponsor latency/refusal monitoring later.
- **Recovery or exit:** Another later-authorized fee payer may submit.
- **Residual risk:** Economic/access friction may still censor users.
- **Later test family:** Sponsor outage/censorship and alternate-payer scenarios.
- **Later owning phase or ADR:** ADR-0019, AIP-6, and AIP-7.
- **Severity:** Medium.
- **Current status:** Future abuse case.
- **Evidence classification:** EXTERNAL_SOURCE_FACT.

### ABUSE-025 — CI or release pipeline substitutes program bytes

- **Threat actor:** Pipeline attacker, insider, or compromised dependency.
- **Compromised role or system:** CI/release/deployment path.
- **Protected assets affected:** ASSET-007, ASSET-016, ASSET-026, and all downstream financial assets.
- **Preconditions:** Build/deploy trust lacks verified provenance.
- **Capability gained:** Substitute malicious executable artifact or false version evidence.
- **Capability explicitly not gained:** Loader authority unless deployment/upgrade authorization is also available.
- **Preventive architecture control:** Reproducibility, provenance, separation, and explicit release authorization later.
- **Detective control:** Artifact/deployed-byte verification and public version monitoring.
- **Recovery or exit:** Later incident/rollback/migration; none assumed.
- **Residual risk:** Combined pipeline and authority compromise can deploy valid malicious logic.
- **Later test family:** Supply-chain, reproducibility, and deployment-substitution scenarios.
- **Later owning phase or ADR:** AIP-6 and AIP-7.
- **Severity:** Critical.
- **Current status:** Future critical risk.
- **Evidence classification:** INFERENCE.

### ABUSE-026 — Repository owner silently changes accepted architecture

- **Threat actor:** Malicious/compromised repository owner or mistaken maintainer.
- **Compromised role or system:** Repository governance.
- **Protected assets affected:** ASSET-027 and implementation authorization boundary.
- **Preconditions:** Change bypasses review or misstates owner acceptance.
- **Capability gained:** Alter documentation/history/branch presentation.
- **Capability explicitly not gained:** Direct chain financial authority by documentation alone.
- **Preventive architecture control:** Append-only accepted history, explicit gates, bounded branches, and review.
- **Detective control:** Git history/diff, status scans, and owner evidence cross-check.
- **Recovery or exit:** Corrective/superseding record; never infer prior acceptance.
- **Residual risk:** Reviewers may rely on false status before detection.
- **Later test family:** Governance/status-drift and release-gate checks.
- **Later owning phase or ADR:** Repository governance and AIP-7.
- **Severity:** High.
- **Current status:** Active governance risk.
- **Evidence classification:** REPOSITORY_GOVERNANCE.

### ABUSE-027 — Permissionless caller spams transitions

- **Threat actor:** Any caller or bot.
- **Compromised role or system:** Permissionless submission surface.
- **Protected assets affected:** ASSET-005, ASSET-023, ASSET-024, and availability.
- **Preconditions:** Later deterministic transition is callable.
- **Capability gained:** Submit eligible/invalid transactions and consume fees/observation capacity.
- **Capability explicitly not gained:** Result, amount, destination, policy, or eligibility discretion.
- **Preventive architecture control:** Deterministic guards and no caller-selected financial fields.
- **Detective control:** Transaction/rejection/operational monitoring later.
- **Recovery or exit:** Continue correct state; operational controls later.
- **Residual risk:** Denial/cost and public-noise effects remain.
- **Later test family:** Permissionless spam, replay, and concurrency scenarios.
- **Later owning phase or ADR:** AIP-3, AIP-6, and AIP-7.
- **Severity:** Medium.
- **Current status:** Proposed abuse case.
- **Evidence classification:** ACCEPTED_REQUIREMENT.

### ABUSE-028 — Social engineering induces wrong-role signing

- **Threat actor:** Phisher, colluding party, hostile support actor, or compromised interface.
- **Compromised role or system:** Human/key-controller comprehension.
- **Protected assets affected:** ASSET-001 through ASSET-016, ASSET-022, and ASSET-023.
- **Preconditions:** Authorized key controller is deceived.
- **Capability gained:** Valid signature for misleading bytes within controlled roles.
- **Capability explicitly not gained:** Capabilities not allowed to the signed role or blocked by program constraints.
- **Preventive architecture control:** Clear role-specific preview, least privilege, and independent program enforcement later.
- **Detective control:** Out-of-pattern signing and action monitoring later.
- **Recovery or exit:** Rotate/contain where supported; executed effects may be irreversible.
- **Residual risk:** Signature cannot prove comprehension or informed consent.
- **Later test family:** Wrong-role signing, phishing, and preview-comprehension scenarios.
- **Later owning phase or ADR:** AIP-2B.4, AIP-3, AIP-6, and AIP-7.
- **Severity:** Critical.
- **Current status:** Proposed abuse case.
- **Evidence classification:** INFERENCE.

## 11. Failure and recovery assumptions

- Unknown authority, unsupported program version, missing evidence, ambiguous
  state, or failed authentication MUST fail closed.
- Source, BumpBox, wallet, RPC, indexer, and evidence failures remain separate;
  none may fabricate another domain's authoritative fact.
- Derived projections are recoverable by rebuild and reconciliation. This does
  not imply that lost keys, leaked evidence, malicious finalized transitions,
  or valid upgrades are recoverable.
- Every funded state requires a later-proven bounded exit, including measurable
  resolver disappearance and authority-loss scenarios in AIP-2B.4.
- Recovery MUST identify the same authoritative source as normal operation.
  Manual databases, webhooks, source events, and administrator assertions cannot
  repair financial truth.
- Existing agreements MUST NOT be assumed to adopt a rotated resolver,
  administrator, submitter, or upgrade arrangement without a later accepted
  rule.

## 12. Private-domain versus financial-domain trust

Private source platforms own service records, terms, delivery events,
corrections, identities, and private evidence within their policies. They do
not own settlement state or authorize release. Package Vault is proposed to own
accepted settlement state, controlled principal/liability, release, refund,
and bounded eligibility. It does not own service truth or evidence.

An adapter may carry minimized intent without acquiring either source or
financial authority. A resolver may later consume private evidence and choose a
bounded outcome without making Package Vault authoritative for the evidence.
Finalized settlement does not rewrite private records, and source corrections
do not rewrite finalized settlement. Conflicts preserve both facts and route
reconciliation to their separate authorities.

## 13. Public-chain metadata and privacy trust limits

Addresses, amounts, mint, timing, transaction relations, role addresses,
program identity, authority addresses, and settlement state are public and may
be aggregated by RPC providers, indexers, wallets, explorers, and observers.
Different addresses may still be linked through behavior, timing, funding,
multisig signers, or custodians.

Commitments are integrity values, not encryption, confidentiality, anonymity,
or deletion. Low-entropy inputs, nonce reuse/disclosure, equality, and external
correlation can leak information. Exact encoding, hash, canonicalization,
domain separation, and nonce lifecycle remain AIP-5 decisions. The proposed
model minimizes public fields but makes no privacy guarantee.

## 14. Residual risks

| Risk | Rating | Why residual now | Blocks |
| --- | --- | --- | --- |
| Upgrade authority can replace all financial logic | Critical | Retention, governance, custody, detection, and recovery are undecided. | ADR-0017, AIP-4/6/7 and production |
| Resolver disappearance or wrong bounded outcome | Critical | Timeout/outcome and evidence process are unresolved. | ADR-0010, AIP-3, AIP-2B.4 |
| Address separation masks common control/custody | High | Public keys do not prove identity or independence. | ADR-0007 acceptance and later governance |
| Wallet/frontend social deception | High | Valid signatures do not prove comprehension. | ADR-0018, AIP-6, measurable scenarios |
| Private evidence leakage | Critical | Access, retention, and operational controls are absent. | AIP-5/7 |
| Administrator denial or future-policy abuse | High | Exact powers and exits are unresolved. | AIP-4, ADR-0011 |
| False source/adapter intent | High | Future authentication/revision/idempotency are undefined. | AIP-5 |
| RPC/indexer misleading status | High | Technology and operational diversity are unselected. | ADR-0016, AIP-6/7 |
| Missing bounded exit | Critical | Exact states, deadlines, timeout, and pause behavior are deferred. | AIP-3/4 |
| Documentation or release-governance drift | High | Production review/signing controls are absent. | AIP-7 |

## 15. Later-phase controls

- **AIP-2B.4:** measurable security, privacy, correctness, liveness,
  availability, usability, upgrade-compromise, and authority-loss scenarios.
- **AIP-3:** exact agreement/claim states, transitions, signers, accounts,
  guards, deadlines, timeout outcome, cancellation, permissionless eligibility,
  terminality, and role-enforcement tests.
- **AIP-4:** mint/vault/account design, custody and liability accounting,
  surplus, rent/closure, pause, administrator fields/rotation, upgrade retention
  or revocation, and account/event versioning.
- **AIP-5:** source authentication, adapter schema/IDs/revisions/idempotency,
  evidence access, commitment/canonicalization/hash/nonce, and detailed privacy
  threat model.
- **AIP-6:** wallet/signing implementation, preview, toolchain/framework,
  clients, infrastructure technology, loader, deployment, artifact provenance,
  and verification.
- **AIP-7:** operational custody, production multisig/timelock if accepted,
  monitoring, incident response, security review, release authorization,
  mainnet/real-funds gates, and final implementation authorization.

### Quality-verification routing

The [quality-attribute scenario specification](quality-attribute-scenarios.md)
owns measurable coverage and verification routing for this trust inventory:

- all critical/high `ASSET-*` records route through the source-coverage matrix
  and `FIT-016`;
- all critical/high `TB-*` records route through the scenario catalogue and
  `FIT-017`;
- `ABUSE-001` through `ABUSE-028` route through the security, privacy,
  correctness, reliability, governance, and usability scenario families;
- superuser and authority-loss risks route to `SEC-QS-006`, `REL-QS-009`,
  `OPS-QS-002`, `OPS-QS-005`, `GOV-QS-004`, `FIT-038`, and `FIT-040`; and
- private/financial-domain separation routes to `BUS-QS-001`,
  `PRIV-QS-001` through `PRIV-QS-009`, `COR-QS-002`, `FIT-015`, `FIT-018`,
  and `FIT-021`.

These links do not alter an `ASSET-*`, `ZONE-*`, `TB-*`, or `ABUSE-*` record
or either diagram.

## 16. AIP-2C acceptance criteria

AIP-2C may accept this trust model only if all 28 assets, 13 zones, 20
boundaries, 11 privileged actors, and 28 abuse cases are complete; every
boundary names authentication, authorization, integrity, confidentiality,
replay, availability, authorities, failure, controls, recovery, and residual
risk; private and financial authority remain separate; upgrade authority is a
critical superuser; submitter/administrator/operational negative authorities
remain explicit; public linkability and controller limitations are visible;
and all implementation mechanisms remain assigned to later phases.

Acceptance also requires consistency with the complete
[authority matrix](authority-matrix.md), the proposed
[ADR-0007](../decisions/ADR-0007-role-separation.md), the
[source-of-truth matrix](source-of-truth-matrix.md), and the
[on-chain/off-chain boundary](onchain-offchain-boundary.md). No acceptance may
be inferred from silence or this staged draft.

## 17. Sources and references

Repository authorities and proposed inputs:

- [Accepted owner decision record](../product/owner-decision-record-2026-08-27.md)
- [Accepted product contract](../product/product-contract.md)
- [Accepted MVP and non-goals](../product/mvp-and-non-goals.md)
- [Accepted terminology](../product/terminology.md)
- [Proposed system context](system-context.md)
- [Proposed stakeholders and concerns](stakeholders-and-concerns.md)
- [Proposed source-of-truth matrix](source-of-truth-matrix.md)
- [Proposed on-chain/off-chain boundary](onchain-offchain-boundary.md)
- [Proposed ADR-0006](../decisions/ADR-0006-protocol-and-backend-boundary.md)
- [ADR governance](../decisions/README.md)

Official platform evidence below was reused from the completed AIP-2B.3A
read-only discovery and the existing AIP-2B.2 source registry; it was **not
re-accessed on 2026-08-29**:

| Source | Publisher | Supported conclusion | Limitation / affected scope |
| --- | --- | --- | --- |
| [Transactions](https://solana.com/docs/core/transactions) | Solana Foundation | Signatures bind required signing keys to transaction-message bytes; fee payer and account metadata are transaction concepts. | Does not prove comprehension, beneficial ownership, or BumpBox authorization; vocabulary and TB-003/TB-004. |
| [Programs](https://solana.com/docs/core/programs) | Solana Foundation | Programs execute against accounts and program ownership/loader rules create distinct authority boundaries. | Does not select BumpBox accounts, loader, or upgrade governance; ZONE-005 and TB-010. |
| [Cross Program Invocation](https://solana.com/docs/core/cpi) | Solana Foundation | CPI cannot arbitrarily escalate signer/writable privileges beyond transaction/runtime rules; PDAs can sign conceptually for their program. | No CPI, PDA, seed, or account design is selected; TB-011. |
| [Token accounts](https://solana.com/docs/tokens/basics/create-token-account) | Solana Foundation | Standard token ownership/delegation governs raw token-account effects. | Raw balance is not controlled-liability truth; ZONE-007 and TB-011. |
| [RPC](https://solana.com/docs/rpc) and [sendTransaction](https://solana.com/docs/rpc/http/sendtransaction) | Solana Foundation | RPC submits and observes; acknowledgement does not guarantee processing/finality. | Provider choice and reconciliation mechanism remain later; ZONE-008 and TB-005/TB-012. |
| [Wallet Standard at immutable commit 4b6a165](https://github.com/anza-xyz/wallet-standard/tree/4b6a165dc8fdedc28a59af05a72a0f91cefffc0d) | Anza | Wallet interfaces can request transaction signing without establishing product correctness. | No wallet/vendor/origin is selected; TB-003 and ADR-0018. |
