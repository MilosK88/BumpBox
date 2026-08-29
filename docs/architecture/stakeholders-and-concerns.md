Artifact class: Architecture stakeholder and concern specification
Status: Proposed
Owner acceptance: Pending AIP-2C
Delivery horizon: MVP architecture
Assurance: Prototype only; security unreviewed; legally unreviewed; production blocked
Implementation authority: None
Last updated: 2026-08-28

# BumpBox Stakeholders and Concerns

Uppercase normative terms describe the proposed AIP-2 architecture.
They become accepted architecture only after explicit owner review in
AIP-2C.

## 1. Purpose and status

This document identifies the people, organizations, and operational roles whose
concerns must shape BumpBox architecture. When accepted, it will be the
authoritative source for:

- stakeholder identities;
- stakeholder objectives;
- stakeholder-owned assets;
- stakeholder concerns;
- required architecture views; and
- accepted versus unresolved trust assumptions.

It does not define exact instruction authorization. Context-level powers below
are accepted inputs or proposed architecture boundaries; signer checks,
instruction accounts, transitions, deadlines, resolver liveness, token
mechanics, and deployment governance remain later decisions. The document is
proposed and grants no implementation authority.

## 2. Stakeholder-identification method

Stakeholders were identified from the accepted product actors, owner responses,
logical system boundary, operational dependencies, review responsibilities, and
known future authority boundaries. A role is included when it can:

- authorize or be affected by a financial outcome;
- create, own, observe, or transform an authoritative fact;
- operate a dependency whose failure changes system behavior;
- replace or govern executable behavior;
- review a material security, privacy, legal, or product claim; or
- supply evidence for an architecture or product gate.

Role names do not imply one person per role. Conversely, one real-world person
or custodian may control multiple addresses even where addresses differ. The
accepted address constraints are model inputs, not evidence of independent
beneficial ownership or human control.

## 3. Stakeholder catalogue

Each entry contains every required stakeholder field. “Accepted power” means a
product/context-level premise only; it is not an implemented instruction
permission.

### STK-001 Client

- **Definition:** Party that reviews and funds a proposed settlement agreement
  and exercises accepted client confirmation rights.
- **Objectives:** Understand reserved value, authorize only intended actions,
  receive correct non-delivery protection, and recover eligible unused
  controlled liability under later-accepted rules.
- **Assets:** Signing authority; controlled principal supplied for the
  agreement; private identity, terms, and service records held off chain.
- **Accepted powers:** May fund and exercise product-level client confirmation
  rights.
- **Explicitly prohibited powers:** Must not act as provider under the accepted
  address model; cannot redefine finalized settlement through a frontend,
  source platform, or application database.
- **Accepted trust assumptions:** Controls the client signing address for a
  submitted transaction; relies on later-defined Package Vault enforcement for
  financial outcomes.
- **Unresolved trust assumptions:** Wallet custody/recovery, comprehension,
  exact timeout/refund permissions, resolver trust, and beneficial ownership.
- **Failure concerns:** Locked or misdirected principal, unavailable wallet/RPC,
  stale status, resolver non-response, and misunderstood exits.
- **Security concerns:** Hostile signing origin, wrong role/network, key loss,
  arbitrary destination, and unauthorized release.
- **Privacy concerns:** Wallet, amount, timing, mint, and relationship
  linkability; exposure of service or identity data.
- **Operational concerns:** Fee availability, transaction lifecycle, recovery,
  support, and clear reconciliation.
- **Usability concerns:** Human-readable intent, status/finality distinctions,
  challenge consequences, and accessible refusal/recovery paths.
- **Authoritative source:** [Product contract](../product/product-contract.md)
  and [owner decision record](../product/owner-decision-record-2026-08-27.md).
- **Required AIP-2 view:** System context, trust model, authority matrix,
  source-of-truth matrix, on-chain/off-chain boundary, and quality scenarios.
- **Later owning ADR or sprint:** ADR-0007, AIP-2B.2/B.3/B.4, and AIP-3.

### STK-002 Provider

- **Definition:** Party that proposes an agreement and may receive controlled
  value only through eligible accepted settlement.
- **Objectives:** Verify reserved principal, obtain predictable settlement for
  eligible delivery claims, and avoid arbitrary client or operator outcomes.
- **Assets:** Provider signing authority, payout destination constrained by
  later rules, private service records, and business reputation outside chain.
- **Accepted powers:** May create the proposed agreement and may equal the claim
  submitter.
- **Explicitly prohibited powers:** May not act as client, approve its own
  bilateral claim, resolve its own challenged claim, or withdraw unearned
  principal.
- **Accepted trust assumptions:** Controls its submitted signing address and
  relies on later settlement rules rather than frontend promises.
- **Unresolved trust assumptions:** Exact proposal/claim enforcement, payout
  binding, resolver liveness, timeout outcomes, wallet custody, and beneficial
  ownership.
- **Failure concerns:** Client inactivity, resolver inactivity, unavailable
  settlement, stale indexing, and trapped eligible value.
- **Security concerns:** Client or administrator abuse, payout substitution,
  compromised claim submitter, and program replacement.
- **Privacy concerns:** Public payout address, amount, timing, and repeat-service
  correlation.
- **Operational concerns:** Funding visibility, claim submission, fee payment,
  status recovery, and source-system independence.
- **Usability concerns:** Clear claim consequences, challenge/refusal status,
  and distinction between submitted and finalized settlement.
- **Authoritative source:** [Product contract](../product/product-contract.md)
  and [MVP boundary](../product/mvp-and-non-goals.md).
- **Required AIP-2 view:** System context, authority matrix, trust model,
  source-of-truth matrix, and quality scenarios.
- **Later owning ADR or sprint:** ADR-0007, ADR-0004/0009/0010, AIP-2B.3/B.4,
  and AIP-3.

### STK-003 Claim submitter

- **Definition:** Address authorized to turn a private delivery fact into
  sanitized claim intent; it may be the provider or a distinct address.
- **Objectives:** Propose eligible claims without gaining settlement,
  resolution, administration, or principal authority.
- **Assets:** Claim-submission signing authority and sanitized intent; no
  ownership of private evidence is implied.
- **Accepted powers:** If distinct from the provider, may propose and cancel
  eligible claim intent only.
- **Explicitly prohibited powers:** If distinct, may not approve, reject,
  challenge, resolve, receive or redirect agreement principal, or obtain
  administrator powers.
- **Accepted trust assumptions:** Its signature identifies control of the
  submitting key for that transaction only.
- **Unresolved trust assumptions:** Revocation, rotation, eligibility guards,
  source-event authenticity, key custody, collusion, and exact cancellation.
- **Failure concerns:** Duplicate, missing, stale, or malicious intent and
  inability to revoke a compromised submitter.
- **Security concerns:** Forged or replayed intent, privilege escalation, and
  use of direct program access to bypass application policy.
- **Privacy concerns:** Address/activity correlation and accidental inclusion of
  private source fields.
- **Operational concerns:** Idempotency, asynchronous delivery, cancellation,
  and source-independent recovery.
- **Usability concerns:** Clear distinction between proposing a claim and
  receiving payment.
- **Authoritative source:** [Owner decision record](../product/owner-decision-record-2026-08-27.md)
  and [product terminology](../product/terminology.md).
- **Required AIP-2 view:** Authority matrix, trust model, source-of-truth matrix,
  on-chain/off-chain boundary, and quality scenarios.
- **Later owning ADR or sprint:** ADR-0007, ADR-0015, AIP-2B.2/B.3, and AIP-3.

### STK-004 Resolver

- **Definition:** Separately addressed party proposed to decide a challenged
  claim within later-defined bounded authority.
- **Objectives:** Reach an explainable terminal decision without arbitrary
  amount, destination, administrative, or principal powers.
- **Assets:** Resolver signing authority and access to separately governed
  private evidence where later authorized.
- **Accepted powers:** Has only later-specified challenged-claim authority.
- **Explicitly prohibited powers:** Cannot choose an arbitrary amount or
  destination and cannot be client, provider, claim submitter, or protocol
  administrator.
- **Accepted trust assumptions:** A resolver remains a trusted decision party
  for challenged claims; address separation is accepted.
- **Unresolved trust assumptions:** Neutrality, beneficial ownership, evidence
  access, selection, rotation, compromise recovery, availability, and exact
  authority.
- **Failure concerns:** Non-response, inconsistent judgment, key loss, and
  collusion.
- **Security concerns:** Arbitrary allocation, replay, privilege overlap,
  coercion, and denial of service.
- **Privacy concerns:** Exposure of dispute narrative/evidence and correlation
  of resolver activity.
- **Operational concerns:** Availability, rotation, evidence handling, and
  later timeout recovery.
- **Usability concerns:** Parties must understand resolver scope, trust, cost,
  and non-guaranteed outcome.
- **Authoritative source:** [Owner decision record](../product/owner-decision-record-2026-08-27.md)
  and [product contract](../product/product-contract.md).
- **Required AIP-2 view:** Trust model, authority matrix, on-chain/off-chain
  boundary, quality scenarios, and later state machine.
- **Later owning ADR or sprint:** ADR-0005, ADR-0007, ADR-0010, AIP-2B.3/B.4,
  and AIP-3.

### STK-005 Protocol administrator

- **Definition:** Later-governed operational role for only explicitly accepted
  configuration or safety actions.
- **Objectives:** Maintain prototype operability without discretionary access
  to agreement principal or resolver authority.
- **Assets:** Potential later configuration/pause authority; no agreement
  principal entitlement.
- **Accepted powers:** No substantive operational power is accepted yet beyond
  being a distinct modelled role.
- **Explicitly prohibited powers:** No agreement-principal withdrawal; cannot
  be resolver; is not upgrade authority by implication.
- **Accepted trust assumptions:** Address differs from resolver.
- **Unresolved trust assumptions:** Whether it exists operationally, exact
  pause/default powers, rotation, custody, recovery, and denial-of-service
  limits.
- **Failure concerns:** Compromise, loss, or misuse preventing new obligations
  or safe exits.
- **Security concerns:** Privilege creep, principal access, resolver overlap,
  and unsafe pause/unpause.
- **Privacy concerns:** Configuration activity may link an operator to public
  program administration.
- **Operational concerns:** Incident containment, continuity, key rotation, and
  transparent changes.
- **Usability concerns:** Users must distinguish administrative status from
  settlement outcomes.
- **Authoritative source:** [Product contract](../product/product-contract.md)
  and [owner decision record](../product/owner-decision-record-2026-08-27.md).
- **Required AIP-2 view:** Trust model, authority matrix, quality scenarios, and
  later deployment/governance view.
- **Later owning ADR or sprint:** ADR-0007, ADR-0011, ADR-0017, AIP-2B.3, and
  AIP-4.

### STK-006 Future upgrade authority

- **Definition:** Potential future superuser able to replace executable program
  logic if upgradeability is retained.
- **Objectives:** Enable reviewed fixes or migration while minimizing unilateral
  replacement risk.
- **Assets:** Potential loader upgrade authority and therefore control over
  future executable behavior.
- **Accepted powers:** None; the role is represented because retained authority
  could replace program logic.
- **Explicitly prohibited powers:** Must not be inferred from protocol
  administrator status or treated as harmless/trustless.
- **Accepted trust assumptions:** Upgradeable code would retain a critical
  upgrade-authority trust assumption.
- **Unresolved trust assumptions:** Whether authority exists, custody,
  multisig/timelock, transparency, rotation, revocation, emergency use, and
  migration governance.
- **Failure concerns:** Key loss, hostile replacement, unavailable governance,
  and incompatible migration.
- **Security concerns:** Complete logic replacement, bypassed invariants, and
  compromised deployment process.
- **Privacy concerns:** Replacement logic could expand public fields or access
  patterns.
- **Operational concerns:** Release review, rollback, authority continuity, and
  immutability trade-offs.
- **Usability concerns:** Users need clear disclosure of upgradeability and
  current authority; exact presentation is later work.
- **Authoritative source:** [Decision register](../decisions/decision-register.md)
  and [owner role decision](../product/owner-decision-record-2026-08-27.md).
- **Required AIP-2 view:** Trust model, authority matrix, quality scenarios, and
  deployment/governance view.
- **Later owning ADR or sprint:** ADR-0017, AIP-2B.3/B.4, and AIP-4/AIP-6.

### STK-007 Permissionless finalizer

- **Definition:** Any address that may later submit an already eligible,
  deterministic finalization transition.
- **Objectives:** Improve liveness without receiving policy discretion.
- **Assets:** Transaction-submission capability and fee balance; no claim or
  principal entitlement by virtue of submission.
- **Accepted powers:** May submit a later-defined eligible transition.
- **Explicitly prohibited powers:** May not choose amount, destination, policy,
  or eligibility and receives no financial authority from being the submitter.
- **Accepted trust assumptions:** Permissionless means callable by an address,
  not automatic execution.
- **Unresolved trust assumptions:** Eligibility, timing, fee incentives,
  transaction ordering, replay protection, and failure handling.
- **Failure concerns:** No caller submits, wrong boundary assumptions, or stale
  state causes failure.
- **Security concerns:** Amount/destination substitution, early finalization,
  replay, and denial of service.
- **Privacy concerns:** Caller and timing add public correlation metadata.
- **Operational concerns:** Fee payment and liveness monitoring.
- **Usability concerns:** Users must not interpret “permissionless” as
  automatic, free, or discretionary.
- **Authoritative source:** [Product terminology](../product/terminology.md) and
  [product contract](../product/product-contract.md).
- **Required AIP-2 view:** Authority matrix, trust model, quality scenarios, and
  later state machine.
- **Later owning ADR or sprint:** ADR-0004, ADR-0009, ADR-0010, AIP-2B.3/B.4,
  and AIP-3.

### STK-008 Source-platform operator

- **Definition:** Operator of an independently usable private source system
  authoritative for service facts.
- **Objectives:** Preserve private workflow continuity, data authority, and
  optional future sanitized integration without acquiring fund authority.
- **Assets:** Private service records, identities, terms, timestamps, evidence,
  source-event history, and private operational credentials.
- **Accepted powers:** Creates/corrects private service facts and may, only in a
  future authorized phase, emit sanitized asynchronous intent.
- **Explicitly prohibited powers:** Never authoritative for funds and may not
  directly release funds or make BumpBox/Solana availability a core dependency.
- **Accepted trust assumptions:** Source system is authoritative for private
  service records and remains independently usable.
- **Unresolved trust assumptions:** Future event authenticity, correction,
  withdrawal, mapping retention, and operator governance.
- **Failure concerns:** Source outage, duplicate/missing events, and divergence
  from derived claim intent.
- **Security concerns:** Credential compromise, event forgery, and accidental
  fund-authority coupling.
- **Privacy concerns:** Prohibited-field leakage, identifier/timestamp exposure,
  and unauthorized evidence access.
- **Operational concerns:** Independent continuity, asynchronous recovery,
  idempotency, and reconciliation.
- **Usability concerns:** Private users must not be forced into BumpBox or
  wallet flows for core source-platform work.
- **Authoritative source:** [Product contract](../product/product-contract.md)
  and accepted [LuKul isolation](../product/owner-decision-record-2026-08-27.md).
- **Required AIP-2 view:** System context, source-of-truth matrix,
  on-chain/off-chain boundary, trust model, and quality scenarios.
- **Later owning ADR or sprint:** ADR-0006, ADR-0015, AIP-2B.2/B.3/B.4, and
  AIP-5.

### STK-009 Adapter operator

- **Definition:** Operator of the MVP synthetic adapter or a separately
  authorized future source adapter.
- **Objectives:** Transform valid source events into minimal claim intent while
  preserving source and settlement authority boundaries.
- **Assets:** Adapter credentials/configuration, event cursor/idempotency state,
  and sanitized payloads; no principal authority.
- **Accepted powers:** Synthetic adapter may propose generated sanitized intent;
  future real adapter powers are not accepted.
- **Explicitly prohibited powers:** No direct fund release, private-data dump,
  settlement authority, or live LuKul access.
- **Accepted trust assumptions:** Adapter output is untrusted intent and must be
  independently authorized and enforced.
- **Unresolved trust assumptions:** Future origin authentication, idempotency,
  correction, replay, rotation, and operational ownership.
- **Failure concerns:** Duplicate, reordered, missing, stale, or malformed
  events and unavailable adapter.
- **Security concerns:** Credential compromise, replay, privilege escalation,
  and fabricated intent.
- **Privacy concerns:** Leakage of source IDs, service content, identities,
  exact private timestamps, or evidence.
- **Operational concerns:** Queue/retry/reconciliation design and source
  independence.
- **Usability concerns:** Operators need clear rejected-event and non-settlement
  status; exact UI is future work.
- **Authoritative source:** [System context](system-context.md) and
  [product contract](../product/product-contract.md).
- **Required AIP-2 view:** Trust model, source-of-truth matrix,
  on-chain/off-chain boundary, and quality scenarios.
- **Later owning ADR or sprint:** ADR-0006, ADR-0015, AIP-2B.2/B.3/B.4, and
  AIP-5.

### STK-010 Wallet provider

- **Definition:** External provider of the user-controlled signing interface.
- **Objectives:** Present transaction intent, obtain user authorization, and
  protect signing secrets within the wallet boundary.
- **Assets:** Wallet software, signing keys or custody boundary, connection
  state, network selection, and authorization UX.
- **Accepted powers:** May present, approve/refuse, and sign only under its own
  user/custody model; exact wallet model is unselected.
- **Explicitly prohibited powers:** Must not become settlement-policy or private
  service authority; fee sponsorship does not remove token-owner authorization.
- **Accepted trust assumptions:** A valid signature proves control of the
  signing key for that transaction only.
- **Unresolved trust assumptions:** Custody, recovery, provider integrity,
  transaction decoding, compatibility, and phishing protections.
- **Failure concerns:** Unavailable wallet, rejected signature, wrong network,
  lost access, and incompatible transaction display.
- **Security concerns:** Key compromise, malicious extension/provider, altered
  intent, and origin spoofing.
- **Privacy concerns:** Wallet-provider telemetry, address correlation, and
  network/provider data collection.
- **Operational concerns:** Availability, compatibility, support, recovery, and
  network configuration.
- **Usability concerns:** Comprehensible amount/destination/network/consequence
  and explicit refusal/failure.
- **Authoritative source:** [Product requirements](../product/product-contract.md)
  and [terminology](../product/terminology.md).
- **Required AIP-2 view:** System context, trust model, quality scenarios, and
  later deployment/signing view.
- **Later owning ADR or sprint:** ADR-0018, AIP-2B.3/B.4, and AIP-6.

### STK-011 Transaction fee payer or sponsor

- **Definition:** Party that supplies network fees for a submitted transaction,
  whether the user or a future sponsor.
- **Objectives:** Enable eligible submission without acquiring token-owner,
  policy, or settlement authority.
- **Assets:** Fee balance, submission service availability, and future
  sponsorship policy.
- **Accepted powers:** May pay a network fee for a transaction; no sponsor is
  selected for the MVP.
- **Explicitly prohibited powers:** Cannot substitute for required wallet/token-
  owner authorization, choose settlement amounts/destinations, or imply a
  walletless flow.
- **Accepted trust assumptions:** Fee payment and fund authorization are
  distinct boundaries.
- **Unresolved trust assumptions:** Whether sponsorship exists, abuse controls,
  eligibility, availability, cost, and privacy.
- **Failure concerns:** Sponsor refusal/outage, fee exhaustion, and users
  mistaking sponsorship for authorization.
- **Security concerns:** Transaction substitution, abuse, denial of service, and
  policy overreach.
- **Privacy concerns:** Sponsor can correlate addresses, timing, and actions.
- **Operational concerns:** Funding, quotas, monitoring, recovery, and cost.
- **Usability concerns:** Clear disclosure that sponsorship does not remove
  wallet authorization or public-chain exposure.
- **Authoritative source:** [Product contract PRD-039](../product/product-contract.md)
  and [target-user evidence](../product/target-users-and-adoption.md).
- **Required AIP-2 view:** Trust model, quality scenarios, and later
  deployment/governance view.
- **Later owning ADR or sprint:** ADR-0019, AIP-2B.3/B.4, and AIP-6.

### STK-012 RPC provider

- **Definition:** External observation and transaction-submission interface to
  Solana.
- **Objectives:** Return available public observations and accept valid
  submissions under its service contract.
- **Assets:** RPC availability, response integrity/freshness, access controls,
  operational logs, and provider history.
- **Accepted powers:** May observe and relay; it has no accepted financial
  authority.
- **Explicitly prohibited powers:** Must not determine settlement truth,
  override Package Vault, or turn an acknowledgement into success.
- **Accepted trust assumptions:** An RPC response is an observation, not
  authoritative financial state.
- **Unresolved trust assumptions:** Provider selection, completeness, retention,
  censorship, rate limits, credential policy, and replacement.
- **Failure concerns:** Stale, incomplete, forked, censored, unavailable, or
  inconsistent responses.
- **Security concerns:** Malicious response, transaction tampering, credential
  compromise, and endpoint substitution.
- **Privacy concerns:** Provider sees queries, addresses, timing, network
  metadata, and potentially user origin.
- **Operational concerns:** Availability, quotas, history, provider replacement,
  and reconciliation.
- **Usability concerns:** Provider failure must surface as stale/unknown rather
  than an apparent settled outcome.
- **Authoritative source:** [System context](system-context.md) and
  [product status requirements](../product/product-contract.md).
- **Required AIP-2 view:** System context, trust model, source-of-truth matrix,
  and quality scenarios.
- **Later owning ADR or sprint:** ADR-0016, AIP-2B.2/B.3/B.4, and AIP-6.

### STK-013 Indexer/read-model operator

- **Definition:** Operator of the derived public-state index, reconciliation
  process, and rebuildable read model.
- **Objectives:** Provide searchable, explainable, fresh, and reconciled status
  without becoming authoritative for funds.
- **Assets:** Derived database, cursors, reconciliation metadata, operational
  credentials, and alerts.
- **Accepted powers:** May index public chain state and mark its own projection
  reconciled under a later-defined rule.
- **Explicitly prohibited powers:** Cannot move funds, redefine finalized
  settlement, fabricate missing events, or become private-service authority.
- **Accepted trust assumptions:** Its data is derived and rebuildable.
- **Unresolved trust assumptions:** Finality rule, replay range, gap detection,
  provider strategy, retention, repair, and operator access.
- **Failure concerns:** Restart, missed/duplicate/out-of-order observations,
  divergence, stale projection, and database loss.
- **Security concerns:** Poisoned input, unauthorized projection changes,
  credential compromise, and misleading reconciliation.
- **Privacy concerns:** Indexes amplify public metadata and may create new
  correlations or retention surfaces.
- **Operational concerns:** Freshness, rebuild, backfill, alerts, provider
  replacement, and status disclosure.
- **Usability concerns:** Users must distinguish indexed/reconciled from
  finalized and see freshness.
- **Authoritative source:** [System context](system-context.md) and accepted
  [terminology](../product/terminology.md).
- **Required AIP-2 view:** Source-of-truth matrix, trust model,
  on-chain/off-chain boundary, and quality scenarios.
- **Later owning ADR or sprint:** ADR-0016 and AIP-2B.2/B.3/B.4.

### STK-014 Frontend operator

- **Definition:** Operator of the BumpBox presentation and wallet-coordination
  surface inside the logical product boundary but outside financial authority.
- **Objectives:** Present accurate intent and qualified status while preserving
  wallet, source, and settlement boundaries.
- **Assets:** Web origin, presentation content, deployment configuration,
  dependency surface, and operational telemetry.
- **Accepted powers:** May present and coordinate wallet requests; no
  implementation or origin is selected.
- **Explicitly prohibited powers:** Cannot sign independently, determine
  financial truth, release funds, store wallet secrets, or claim source truth.
- **Accepted trust assumptions:** Frontend compromise can mislead users, so
  authoritative rules must remain elsewhere.
- **Unresolved trust assumptions:** Origin control, deployment authority,
  dependencies, content integrity, telemetry, accessibility, and recovery.
- **Failure concerns:** Outage, stale display, wrong network, misleading status,
  and unavailable signing flow.
- **Security concerns:** Phishing, origin takeover, supply-chain compromise,
  intent substitution, and wallet-secret exposure.
- **Privacy concerns:** Analytics/session replay, address tracking, and leakage
  of private service information.
- **Operational concerns:** Deployment, rollback, observability, support, and
  incident communication.
- **Usability concerns:** Intent preview, network/mint warnings, lifecycle
  states, accessible errors, and non-guaranteed outcomes.
- **Authoritative source:** [System context](system-context.md) and
  [product contract](../product/product-contract.md).
- **Required AIP-2 view:** System context, trust model, quality scenarios, and
  later deployment/signing view.
- **Later owning ADR or sprint:** ADR-0018, AIP-2B.3/B.4, and AIP-6.

### STK-015 Private terms/evidence-store operator

- **Definition:** Custodian/operator of private service terms, identity,
  records, evidence, and dispute narratives for the source platform.
- **Objectives:** Preserve confidentiality, integrity, authorized access,
  correction, and retention outside public settlement.
- **Assets:** Private identities, terms, exact timestamps, service records,
  evidence, narratives, mappings, and access credentials.
- **Accepted powers:** May manage private records under source-platform policy;
  it has no accepted settlement power.
- **Explicitly prohibited powers:** Must not release funds, publish prohibited
  fields on chain, or make Package Vault authoritative for service content.
- **Accepted trust assumptions:** Private service facts remain outside BumpBox
  and Package Vault financial authority.
- **Unresolved trust assumptions:** Concrete store ownership, access model,
  retention/deletion, evidence sharing with a resolver, and breach response.
- **Failure concerns:** Loss, corruption, unavailability, over-retention, and
  inability to support later authorized dispute review.
- **Security concerns:** Unauthorized read/write, exfiltration, tampering, and
  credential compromise.
- **Privacy concerns:** Direct exposure of sensitive identities, service
  content, timestamps, evidence, and linkage mappings.
- **Operational concerns:** Backup, recovery, deletion, access audit, and
  independent continuity.
- **Usability concerns:** Authorized users need understandable private-record
  access and correction; exact UX is outside this sprint.
- **Authoritative source:** [Product contract](../product/product-contract.md)
  and [system context](system-context.md).
- **Required AIP-2 view:** Source-of-truth matrix, on-chain/off-chain boundary,
  trust model, and quality scenarios.
- **Later owning ADR or sprint:** AIP-2B.2/B.3/B.4, AIP-5, and future source
  architecture.

### STK-016 Security reviewer

- **Definition:** Independent or project-designated reviewer of authority,
  abuse, liveness, custody, upgrade, and operational security assumptions.
- **Objectives:** Make threats, controls, evidence gaps, and residual risk
  explicit before implementation or deployment gates.
- **Assets:** Review scope, evidence, findings, and independence/qualification
  disclosures.
- **Accepted powers:** May review and recommend; no acceptance or deployment
  authority is implied unless separately granted.
- **Explicitly prohibited powers:** Must not convert a document review, test
  count, or internal review into an audit or production assurance claim.
- **Accepted trust assumptions:** Security remains unreviewed until the required
  evidence and explicit status change exist.
- **Unresolved trust assumptions:** Reviewer independence, scope, method,
  remediation authority, and future disclosure process.
- **Failure concerns:** Missing threat, incomplete evidence, scope confusion,
  and unremediated critical finding.
- **Security concerns:** Every fund, signing, resolver, administrator, upgrade,
  RPC, indexer, adapter, and deployment boundary.
- **Privacy concerns:** Security controls must not expand unnecessary data
  collection or public disclosure.
- **Operational concerns:** Review timing, evidence retention, remediation,
  regression, and disclosure.
- **Usability concerns:** Security warnings and signing flows must remain
  comprehensible; exact evaluation is later work.
- **Authoritative source:** [Security policy](../../SECURITY.md) and
  [architecture standard](README.md).
- **Required AIP-2 view:** Trust model, authority matrix, quality scenarios, and
  deployment/governance view.
- **Later owning ADR or sprint:** AIP-2B.3/B.4 and later security phases.

### STK-017 Privacy reviewer

- **Definition:** Reviewer of data minimization, public metadata, linkage,
  retention, telemetry, and private-source boundaries.
- **Objectives:** Prevent prohibited data from entering public or derived
  systems and make unavoidable public exposure explicit.
- **Assets:** Data inventory, threat findings, classification decisions, and
  review evidence.
- **Accepted powers:** May review and recommend privacy controls; no acceptance
  or implementation authority is implied.
- **Explicitly prohibited powers:** Must not describe hashing as confidentiality
  or imply anonymity, deletion of chain history, or private chain execution.
- **Accepted trust assumptions:** Public wallet, amount, timing, and relationship
  metadata remains potentially linkable.
- **Unresolved trust assumptions:** Concrete field schema, commitment threat
  model, telemetry, retention, resolver evidence access, and deletion limits.
- **Failure concerns:** Prohibited field leakage, correlation amplification,
  mapping loss, and misleading privacy claims.
- **Security concerns:** Exfiltration, overbroad access, logging, and public
  payload manipulation.
- **Privacy concerns:** Private source IDs, exact timestamps, identity, evidence,
  low-entropy commitments, and indexer replication.
- **Operational concerns:** Review gates, data inventory maintenance, incident
  handling, and retention/deletion evidence.
- **Usability concerns:** Users must understand public linkability and off-chain
  privacy limits.
- **Authoritative source:** [Product terminology](../product/terminology.md),
  [product contract](../product/product-contract.md), and [system context](system-context.md).
- **Required AIP-2 view:** On-chain/off-chain boundary, source-of-truth matrix,
  trust model, and quality scenarios.
- **Later owning ADR or sprint:** AIP-2B.2/B.3/B.4 and AIP-5.

### STK-018 Future settlement-backend integrator

- **Definition:** Future party evaluating replacement of Package Vault with a
  maintained conforming settlement backend.
- **Objectives:** Integrate without weakening accepted policy, private-source
  boundaries, finality/reconciliation, or safe migration.
- **Assets:** Backend interface/deployment evidence, integration code, migration
  plan, and operational dependency relationship.
- **Accepted powers:** None in the MVP; may evaluate future conformance only
  under a later authorized phase.
- **Explicitly prohibited powers:** No second MVP backend, silent backend
  switch, copied competitor implementation, or off-chain substitution for
  fund-critical enforcement.
- **Accepted trust assumptions:** Package Vault remains replaceable before
  production and existing backends remain reassessment candidates.
- **Unresolved trust assumptions:** Candidate conformance, license, deployment,
  upgrade authority, interface stability, migration, and operations.
- **Failure concerns:** Semantic distortion, external upgrade, interface drift,
  double settlement across backends, and stranded in-flight agreements.
- **Security concerns:** Imported authority, weakened invariants, supply chain,
  and migration compromise.
- **Privacy concerns:** Imported marketplace/source fields and expanded public
  metadata.
- **Operational concerns:** Release pinning, provider continuity,
  reconciliation, coexistence, and retirement.
- **Usability concerns:** Users must understand backend/version changes; exact
  communication is future work.
- **Authoritative source:** [ADR-0021](../decisions/ADR-0021-reference-kernel-strategy.md)
  and informative [conformance evidence](../research/settlement-backend-conformance.md).
- **Required AIP-2 view:** System context, trust model, source-of-truth matrix,
  quality scenarios, and later migration view.
- **Later owning ADR or sprint:** ADR-0006, ADR-0014/0016/0017, and future
  backend-reassessment sprint.

### STK-019 Project owner

- **Definition:** Accountable authority for product, architecture, scope, and
  later implementation gates.
- **Objectives:** Preserve bounded, reviewable progress; accept only evidence-
  supported decisions; and maintain reversibility and public limitations.
- **Assets:** Decision authority, repository direction, project identity, risk
  acceptance, and phase authorization.
- **Accepted powers:** May explicitly accept, reject, amend, defer, or authorize
  work through governed owner decisions.
- **Explicitly prohibited powers:** No decision is inferred from silence,
  implementation, recommendation, or this proposed document.
- **Accepted trust assumptions:** The recorded owner responses are the authority
  for accepted gates.
- **Unresolved trust assumptions:** Future governance delegation, entity/legal
  authority, production risk ownership, and emergency/deployment roles.
- **Failure concerns:** Ambiguous decision, scope creep, conflicting sources,
  missing evidence, and irreversible work before review.
- **Security concerns:** Accepting hidden authority, inadequate review, or
  premature implementation/deployment.
- **Privacy concerns:** Authorizing unnecessary data access or misleading
  privacy claims.
- **Operational concerns:** Sequencing, review evidence, commit boundaries,
  sustainability, and stop criteria.
- **Usability concerns:** Decision packets must make consequences and unknowns
  comprehensible.
- **Authoritative source:** [Owner decision record](../product/owner-decision-record-2026-08-27.md)
  and [ADR governance](../decisions/README.md).
- **Required AIP-2 view:** Every AIP-2 view and the AIP-2C acceptance record.
- **Later owning ADR or sprint:** AIP-2C and every subsequent owner gate.

### STK-020 Product-discovery participant

- **Definition:** Wallet-tolerant provider or client with relevant prepaid-
  service experience who may participate only in a later authorized discovery
  activity.
- **Objectives:** Evaluate problem relevance and workflow comprehension without
  real funds, production use, or coerced disclosure.
- **Assets:** Opinions, experience, time, consent, and any voluntarily supplied
  research data outside this sprint.
- **Accepted powers:** None in the architecture system; may provide future
  evidence under a separately authorized discovery method.
- **Explicitly prohibited powers:** Must not be represented as a validated
  market, current LuKul cohort, customer, or implementation user.
- **Accepted trust assumptions:** The two-layer audience is an architecture
  assumption only.
- **Unresolved trust assumptions:** Recruitment, consent, representativeness,
  wallet familiarity, incentives, evidence quality, and retention.
- **Failure concerns:** Fabricated, biased, overgeneralized, or privacy-invasive
  research.
- **Security concerns:** Exposure to real signing, funds, credentials, or unsafe
  prototype behavior is prohibited.
- **Privacy concerns:** Collection of identity or private service details beyond
  an approved minimum.
- **Operational concerns:** Recruitment, consent, segmentation, recording,
  storage, and review remain future work.
- **Usability concerns:** Wallet, transaction, challenge, finality, and recovery
  comprehension are central future observations.
- **Authoritative source:** [Target users and adoption](../product/target-users-and-adoption.md)
  and [owner decision record](../product/owner-decision-record-2026-08-27.md).
- **Required AIP-2 view:** Stakeholder concerns and quality scenarios; no
  operational system access is implied.
- **Later owning ADR or sprint:** AIP-2B.4 and a separately authorized product-
  discovery sprint.

## 4. Stakeholder concern catalogue

Concern IDs are stable within this proposed specification. Later views SHOULD
link to them rather than restating independent versions.

| ID | Category | Concern | Primary stakeholders | Required later evidence |
| --- | --- | --- | --- | --- |
| `BUS-001` | Business | Controlled principal is protected by authoritative rules rather than UI, operator, or source-platform convention. | STK-001, STK-002, STK-019 | Authority/source matrices and later invariant evidence. |
| `BUS-002` | Business | Release and refund outcomes are correct, explainable, bounded, and never guaranteed beyond accepted rules. | STK-001, STK-002, STK-004 | Later state/accounting/liveness decisions. |
| `BUS-003` | Business | Product-discovery evidence is genuine, segmented, limited, and never presented as market validation prematurely. | STK-019, STK-020 | Authorized discovery record and owner review. |
| `SEC-001` | Security | A wrong or compromised role cannot exercise unauthorized action or redirect principal. | STK-001–STK-007, STK-016 | Detailed authority matrix and later signer-negative tests. |
| `SEC-002` | Security | Resolver abuse cannot choose arbitrary amount/destination or escape bounded authority. | STK-001, STK-002, STK-004, STK-016 | ADR-0005/0007 and challenged-claim threat scenarios. |
| `SEC-003` | Security | A retained upgrade authority can replace logic and must be treated as a critical superuser. | STK-005, STK-006, STK-016, STK-019 | ADR-0017 and deployment-governance evidence. |
| `SEC-004` | Security | A hostile signing origin or frontend cannot conceal amount, destination, network, or consequence. | STK-001, STK-002, STK-010, STK-014, STK-016 | ADR-0018 and measurable signing scenarios. |
| `SEC-005` | Security | Wallet loss, compromise, or custodial control remains visible and has no invented recovery promise. | STK-001, STK-002, STK-010, STK-016 | Wallet/recovery threat and usability evidence. |
| `PRIV-001` | Privacy | Public wallet, amount, timing, mint, and relationship data remains linkable and cannot be deleted by BumpBox. | All user and review roles | On-chain/off-chain boundary and privacy scenarios. |
| `PRIV-002` | Privacy | Private identities, source IDs, exact service timestamps, terms, evidence, and narratives stay outside public payloads. | STK-003, STK-008, STK-009, STK-015, STK-017 | Field classification and prohibited-field verification plan. |
| `COR-001` | Correctness | Indexer, read model, frontend, webhook, adapter, RPC, or source platform never becomes authoritative for funds. | STK-008, STK-009, STK-012–STK-014 | Source-of-truth matrix and reconciliation scenarios. |
| `COR-002` | Correctness | Private service truth and accepted settlement truth remain separate, with explicit conflict handling. | STK-001, STK-002, STK-008, STK-013 | ADR-0006 and source-of-truth matrix. |
| `REL-001` | Reliability | RPC observations expose freshness, completeness, commitment, and failure limits. | STK-001, STK-002, STK-012, STK-013 | ADR-0016 and stale/malicious RPC scenarios. |
| `REL-002` | Reliability | Resolver unavailability has a later owner-accepted bounded outcome and does not silently lock or release funds. | STK-001, STK-002, STK-004 | ADR-0010 and AIP-3 liveness model. |
| `REL-003` | Reliability | Private source workflows continue during BumpBox, Solana, RPC, indexer, or adapter failure. | STK-008, STK-009, STK-019 | Degraded-mode and adapter contract scenarios. |
| `OPS-001` | Operations | Protocol-administrator compromise or outage cannot become silent principal access and its denial-of-service impact is explicit. | STK-005, STK-016, STK-019 | ADR-0007/0011 and operational recovery model. |
| `OPS-002` | Operations | LuKul remains inaccessible and independent; no MVP availability or signing dependency exists. | STK-008, STK-014, STK-019 | Boundary review and repository/dependency evidence. |
| `USE-001` | Usability | Users understand the transaction state, network, amount, direction, role, and non-guaranteed consequence before signing. | STK-001, STK-002, STK-010, STK-014, STK-020 | Measurable comprehension scenarios. |
| `USE-002` | Usability | Submitted, processed, confirmed, finalized, indexed, and reconciled are not conflated. | STK-001, STK-002, STK-012–STK-014 | Status contract and stale-state scenarios. |
| `COMP-001` | Compatibility | Package Vault can be replaced only after conformance and without silent semantic weakening or double settlement. | STK-013, STK-018, STK-019 | ADR-0006, conformance rerun, and migration plan. |
| `COMP-002` | Compatibility | Program/account/event version changes preserve explicit interpretation and migration boundaries. | STK-006, STK-013, STK-018 | ADR-0014/0016/0017 and later compatibility evidence. |
| `GOV-001` | Governance | Prototype, security-unreviewed, legally unreviewed, production-blocked, licensing, and naming limitations remain explicit. | STK-016, STK-017, STK-019, STK-020 | Owner, legal, security, and release-gate review. |
| `GOV-002` | Governance | Address separation is enforced only as accepted and never used as proof of real-world independence or neutrality. | STK-001–STK-006, STK-016, STK-019 | ADR-0007 and governance/custody evidence. |

## 5. Stakeholder-to-concern matrix

Every stakeholder maps to at least one concern and later architecture view.

| Stakeholder | Primary concern IDs | Required views |
| --- | --- | --- |
| `STK-001` Client | BUS-001, BUS-002, SEC-001, SEC-004, SEC-005, PRIV-001, REL-002, USE-001, USE-002 | System context; trust; authority; source of truth; on/off-chain; quality; later state machine. |
| `STK-002` Provider | BUS-001, BUS-002, SEC-001, SEC-002, PRIV-001, REL-002, USE-001, USE-002 | System context; trust; authority; source of truth; quality; later state machine. |
| `STK-003` Claim submitter | SEC-001, PRIV-002, COR-002, GOV-002 | Trust; authority; source of truth; on/off-chain; quality; later state machine. |
| `STK-004` Resolver | BUS-002, SEC-001, SEC-002, REL-002, GOV-002 | Trust; authority; on/off-chain; quality; later state machine. |
| `STK-005` Protocol administrator | SEC-001, SEC-003, OPS-001, GOV-002 | Trust; authority; quality; deployment/governance. |
| `STK-006` Future upgrade authority | SEC-003, COMP-002, GOV-002 | Trust; authority; quality; deployment/governance. |
| `STK-007` Permissionless finalizer | SEC-001, PRIV-001, REL-002, USE-002 | Trust; authority; quality; later state machine. |
| `STK-008` Source-platform operator | PRIV-002, COR-001, COR-002, REL-003, OPS-002 | System context; trust; source of truth; on/off-chain; quality. |
| `STK-009` Adapter operator | SEC-001, PRIV-002, COR-001, REL-003, OPS-002 | Trust; authority; source of truth; on/off-chain; quality. |
| `STK-010` Wallet provider | SEC-004, SEC-005, PRIV-001, USE-001 | System context; trust; quality; deployment/signing. |
| `STK-011` Fee payer/sponsor | SEC-001, PRIV-001, USE-001, GOV-001 | Trust; quality; deployment/governance. |
| `STK-012` RPC provider | COR-001, REL-001, PRIV-001, USE-002 | System context; trust; source of truth; quality. |
| `STK-013` Indexer/read-model operator | PRIV-001, COR-001, COR-002, REL-001, USE-002, COMP-001, COMP-002 | Trust; source of truth; on/off-chain; quality. |
| `STK-014` Frontend operator | SEC-004, PRIV-001, PRIV-002, COR-001, USE-001, USE-002 | System context; trust; quality; deployment/signing. |
| `STK-015` Private terms/evidence-store operator | PRIV-002, COR-002, REL-003 | Trust; source of truth; on/off-chain; quality. |
| `STK-016` Security reviewer | SEC-001–SEC-005, REL-001, REL-002, OPS-001, GOV-001, GOV-002 | Trust; authority; quality; deployment/governance. |
| `STK-017` Privacy reviewer | PRIV-001, PRIV-002, COR-001, GOV-001 | Trust; source of truth; on/off-chain; quality. |
| `STK-018` Future backend integrator | SEC-003, COR-001, COMP-001, COMP-002, GOV-001 | System context; trust; source of truth; quality; migration. |
| `STK-019` Project owner | BUS-001–BUS-003, SEC-003, REL-003, OPS-001, OPS-002, COMP-001, GOV-001, GOV-002 | Every AIP-2 view and AIP-2C acceptance. |
| `STK-020` Product-discovery participant | BUS-003, PRIV-001, PRIV-002, USE-001, USE-002, GOV-001 | Stakeholder view and quality scenarios. |

## 6. Accepted powers and explicit prohibitions

These context-level rules preserve accepted inputs without defining an
instruction interface:

- **Client:** MAY fund and exercise client confirmation rights. The client MUST
  NOT be the provider under the accepted address model. Exact timeout and
  refund permissions remain AIP-3 work.
- **Provider:** MAY create the proposed agreement and MAY equal the claim
  submitter. The provider MUST NOT approve its own bilateral claim, resolve its
  own challenged claim, or withdraw unearned principal.
- **Distinct claim submitter:** MAY propose eligible claim intent and MAY cancel
  eligible claim intent. It MUST NOT approve, reject, challenge, resolve,
  receive, or redirect principal, and MUST NOT obtain administrator powers.
- **Resolver:** has only later-specified challenged-claim authority. It MUST NOT
  choose an arbitrary amount or destination and MUST NOT be client, provider,
  claim submitter, or protocol administrator. Address separation does not prove
  neutrality.
- **Protocol administrator:** has no agreement-principal withdrawal power.
  Exact pause and default powers remain later decisions. It is neither resolver
  nor upgrade authority by implication.
- **Upgrade authority:** if retained, may potentially replace executable
  program logic. It is a critical unresolved superuser; custody and governance
  remain unresolved.
- **Permissionless finalizer:** MAY submit a later-defined eligible transition
  but MUST NOT choose its amount or destination and gains no policy authority
  from transaction submission.
- **Frontend, RPC, indexer, adapter, source platform, application database, and
  webhook:** MUST NEVER become authoritative for agreement funds.

Accepted address relationships are:

```text
client != provider

provider may equal claim_submitter

if claim_submitter differs from provider:
  claim_submitter may propose eligible claims
  claim_submitter may cancel eligible claims
  claim_submitter may not approve claims
  claim_submitter may not reject claims
  claim_submitter may not challenge claims
  claim_submitter may not resolve claims
  claim_submitter may not receive agreement principal
  claim_submitter may not redirect agreement principal
  claim_submitter may not obtain administrator powers

resolver != client
resolver != provider
resolver != claim_submitter
resolver != protocol_administrator

protocol_administrator != resolver
```

Exact signer, account, and instruction enforcement remains deferred to AIP-3.

## 7. Trust assumptions and limitations

- A signature proves control of a signing key for that transaction. It does not
  prove comprehension, beneficial ownership, independent human identity,
  neutrality, or absence of collusion or custodial control.
- Address inequality proves only that public keys differ.
- It does not prove separate beneficial ownership.
- It does not prove independent human control.
- It does not prevent collusion.
- It does not identify custodial control.
- It does not prove resolver neutrality.
- A resolver remains a trusted decision party for challenged claims even when
  address separation is enforced.
- An indexer record does not prove financial authority. An RPC response is an
  observation, and a frontend or application database is not settlement truth.
- An upgradeable program retains a critical upgrade-authority trust assumption.
  It MUST NOT be described as trustless while replacement authority remains.
- A fee payer or sponsor does not replace token-owner or wallet authorization.
- Public-chain metadata remains linkable. A hash or commitment is not
  confidentiality, encryption, anonymity, or deletion.
- The source platform is trusted for private service facts but MUST NOT be
  trusted for fund outcomes. Package Vault is proposed as authoritative for
  accepted settlement only and MUST NOT become private service truth.

## 8. Conflicting stakeholder objectives

| Conflict | Stakeholder objectives in tension | Required treatment now | Later decision owner |
| --- | --- | --- | --- |
| Provider payment certainty vs client non-delivery protection | STK-002 seeks liveness; STK-001 seeks bounded release and refund protection. | Keep both concerns explicit; do not select transitions here. | ADR-0004/0009/0010/0012 and AIP-3/AIP-4. |
| Client-safe resolver timeout vs provider payment liveness | STK-001 resists default payout; STK-002 resists indefinite lock. | Preserve as unresolved liveness risk. | ADR-0010 and AIP-3. |
| Incident containment vs permissionless exits | STK-005/016 may need containment; STK-001/002/007 need safe eligible exits. | Model administrator denial-of-service and no principal discretion. | ADR-0011/0017 and AIP-4. |
| Public auditability vs privacy | Reviewers need explainable public settlement; users/source operators need private service content minimized. | Keep settlement public and generic; retain private facts off chain. | AIP-2B.2, AIP-5. |
| Upgradeability vs minimized trust | STK-006 may enable fixes; users inherit logic-replacement risk. | Represent upgrade authority as a critical superuser; do not choose governance. | ADR-0017, AIP-4/AIP-6. |
| Simple v1 semantics vs throughput/parallelism | Owner/reviewers favor one narrow claim model; future integrators may seek concurrency. | Preserve one unresolved claim and avoid performance-driven redesign. | AIP-3 and later evidence. |
| Fast UX vs finalized reconciliation | STK-001/002/014 want immediate feedback; STK-013/016 require authoritative status. | Show lifecycle and freshness; durable effects await finalized reconciliation. | ADR-0016 and AIP-2B.4. |
| Source independence vs timely claim automation | STK-008 needs independent workflows; STK-002/009 may want automatic intent. | Future adapter remains asynchronous, non-authoritative, and separately authorized. | ADR-0006/0015 and AIP-5. |

No conflict assigned to a later ADR is resolved by this document.

## 9. Required architecture views

| View | Stakeholder questions it must answer | Stakeholders represented |
| --- | --- | --- |
| System context | Who interacts with BumpBox, Package Vault, source systems, wallets, Solana, RPC, and operational projections? | STK-001, STK-002, STK-004, STK-008, STK-010, STK-012, STK-014, STK-018, STK-019. |
| [Trust model](trust-model.md) | Which inputs, operators, signers, origins, providers, and future superusers are trusted, and for what? | STK-001–STK-019. |
| [Authority matrix](authority-matrix.md) | Which context-level actions are allowed, prohibited, future, or unresolved, without inventing instruction behavior? | STK-001–STK-009, STK-011, STK-013, STK-014, STK-016, STK-019. |
| [Source-of-truth matrix](source-of-truth-matrix.md) | Which system owns each private, public, derived, signing, version, and reconciliation fact? | STK-001–STK-004, STK-008, STK-009, STK-012, STK-013, STK-015, STK-017–STK-019. |
| [On-chain/off-chain boundary](onchain-offchain-boundary.md) | What remains public, private, secret, opaque, prohibited, or commitment-only? | STK-001–STK-004, STK-008–STK-010, STK-012–STK-017, STK-019, STK-020. |
| Quality scenarios | How will security, privacy, correctness, reliability, usability, compatibility, and recovery concerns become measurable? | All STK-001–STK-020. |
| Later state machine | What exact rights, transitions, time guards, resolver outcomes, and exits exist? | STK-001–STK-007, STK-016, STK-019. |
| Later deployment/governance view | Who deploys, upgrades, pauses, operates, observes, sponsors, and recovers each independently deployed element? | STK-005, STK-006, STK-010–STK-014, STK-016–STK-019. |

Every stakeholder in the catalogue appears in at least one mapping above and in
the stakeholder-to-concern matrix. Proposed responsibility-boundary reasoning
and its alternatives are recorded in
[ADR-0006](../decisions/ADR-0006-protocol-and-backend-boundary.md). Role-
separation rationale is recorded in proposed
[ADR-0007](../decisions/ADR-0007-role-separation.md). Both ADRs remain pending
AIP-2C and do not replace the linked trust or authority specifications.

## 10. Deferred questions

- **AIP-2B.2:** one authoritative source per fact, full data classification,
  reconciliation ownership, and the proposed policy/backend/source boundary.
- **AIP-2B.3:** detailed trust boundaries, complete actor/action authority
  matrix, privilege overlap, and proposed ADR-0007.
- **AIP-2B.4:** measurable quality-attribute scenarios for each material
  concern.
- **AIP-3:** exact state transitions, claim modes, deadline inequalities,
  timeout behavior, permissionless eligibility, signer/account checks, and
  resolver liveness.
- **AIP-4:** token/mint rules, custody, controlled-liability accounting,
  surplus, pause, account layouts, upgrade authority, and deployment governance.
- **AIP-5:** commitment semantics, adapter schema/idempotency, private evidence
  access, telemetry, linkage, and privacy threat model.
- **AIP-6:** toolchain, frameworks, filesystem/workspace topology, vendors,
  web stack, deployment, and operations.
- **Separate product discovery:** participant recruitment, interviews,
  evidence quality, validation threshold, and pilot decisions.

### Quality-scenario family routing

The concern codes remain authoritative in this document. Their proposed
measures and verification ownership are defined without duplication in the
[quality-attribute scenario specification](quality-attribute-scenarios.md):

| Existing concern family | Proposed scenario family |
|---|---|
| `BUS-*` | `BUS-QS-*` |
| `SEC-*` | `SEC-QS-*` |
| `PRIV-*` | `PRIV-QS-*` |
| `COR-*` | `COR-QS-*` |
| `REL-*` | `REL-QS-*` |
| `OPS-*` | `OPS-QS-*` |
| `USE-*` | `USE-QS-*` |
| `COMP-*` | `COMP-QS-*` |
| `GOV-*` | `GOV-QS-*` |

`PERF-QS-*` is an architecture-derived quality category classified as
`INFERENCE`; it does not rename or add a stakeholder concern ID.

## 11. AIP-2C acceptance criteria

AIP-2C may accept this document only when reviewers and the project owner
confirm that:

- all 20 stakeholders and every material concern are represented;
- every stakeholder owns or is affected by at least one asset and concern;
- every stakeholder maps to one or more required architecture views;
- accepted role relationships and prohibitions match the owner record;
- no address or signature is treated as proof of comprehension, identity,
  beneficial ownership, independence, or neutrality;
- resolver, administrator, and upgrade-authority risk is explicit;
- frontend, RPC, indexer, adapter, source platform, database, and webhook
  authority is bounded away from funds;
- LuKul isolation, public-ledger linkability, prototype limits, and absent
  market validation remain visible;
- unresolved instruction, state, liveness, custody, privacy, technology, and
  governance matters remain deferred; and
- acceptance would authorize architecture only, not implementation.

## 12. Source basis and decision dependencies

- [System context](system-context.md)
- [Product contract](../product/product-contract.md)
- [Target users and adoption](../product/target-users-and-adoption.md)
- [Owner decision record — 2026-08-27](../product/owner-decision-record-2026-08-27.md)
- [Terminology](../product/terminology.md)
- [ADR-0000: Project identity and positioning](../decisions/ADR-0000-project-identity-and-positioning.md)
- [ADR-0021: Reference-kernel strategy](../decisions/ADR-0021-reference-kernel-strategy.md)
- [Source-of-truth matrix](source-of-truth-matrix.md)
- [On-chain/off-chain boundary](onchain-offchain-boundary.md)
- [Trust model](trust-model.md)
- [Authority matrix](authority-matrix.md)
- [ADR-0006: Protocol and backend boundary](../decisions/ADR-0006-protocol-and-backend-boundary.md)
- [ADR-0007: Role separation](../decisions/ADR-0007-role-separation.md)
- [Open questions](../decisions/open-questions.md)
- [AIP-2 entry gate](aip-2-entry-gate.md)

No external source was accessed for this document. It derives stakeholder
definitions and concern boundaries independently from accepted repository
inputs and does not copy an external architecture model.
