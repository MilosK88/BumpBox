---
id: ADR-0006
title: Define the BumpBox policy, settlement-backend, and source-platform boundary
decision_status: proposed
realization_status: not_started
delivery_horizon: mvp
assurance_status: prototype_only
date: 2026-08-28
deciders:
  - project-owner
---

# ADR-0006 — Define the BumpBox policy, settlement-backend, and source-platform boundary

## Decision summary

No decision has been accepted. This ADR recommends `OPTION_2`, a layered
responsibility boundary, for explicit project-owner review in AIP-2C.

If accepted, BumpBox would own claim-policy orchestration, minimized public
vocabulary, adapter contracts, transaction-intent coordination, and derived
reconciliation/presentation. Package Vault would own accepted settlement state
and constrained financial movement. Private source platforms would own private
agreements, terms, service records, delivery facts, evidence, and corrections.
Supporting frontends, wallets, RPC providers, adapters, indexers, read models,
webhooks, and application databases would remain observational or derived and
non-authoritative for funds.

Evidence classification: `RECOMMENDATION`. Owner acceptance is pending.

## Context

ADR-0000 positions BumpBox as a privacy-minimizing service-delivery claim and
settlement-policy layer rather than a generic escrow primitive. ADR-0021
accepts one independently authored Package Vault reference settlement kernel
for localnet/devnet and keeps replacement conceptually possible without adding
a second MVP backend. The accepted product contract requires independent
private source workflows, no private service content on-chain, and explicit
separation between source truth and settlement truth.

The proposed [system context](../architecture/system-context.md) identifies
BumpBox, Package Vault, private source systems, adapters, wallets, Solana, RPC,
indexing, read models, and the frontend as distinct elements. The proposed
[source-of-truth matrix](../architecture/source-of-truth-matrix.md) and
[on-chain/off-chain boundary](../architecture/onchain-offchain-boundary.md)
make the responsibility allocation decision-ready. Neither proposal is
owner-accepted yet.

Without an explicit decision, implementers could couple private source
availability to settlement, allow derived systems to become de facto financial
authority, place private source content in public state, or build a premature
multi-backend abstraction.

## Decision question

> Which responsibilities, authoritative facts, data flows, failure
> guarantees, and replacement boundaries belong to BumpBox, Package Vault,
> and private source platforms, and which supporting surfaces remain derived
> or backend-neutral?

## Scope

This ADR covers:

- BumpBox claim-policy responsibilities;
- Package Vault settlement responsibilities;
- private source-platform responsibilities;
- adapter responsibility;
- frontend and SDK responsibility;
- indexer and read-model responsibility;
- authoritative and derived facts;
- context-level data-flow boundaries;
- failure independence;
- backend replacement boundaries;
- source-platform independence;
- LuKul isolation; and
- the MVP abstraction limit.

## Out of scope

This ADR does not decide exact agreement or claim states, transitions,
deadlines, resolver timeout, signer constraints, instruction accounts, PDA
seeds, account layouts, token CPI behavior, accounting equations, commitment
encoding, adapter schemas, idempotency algorithms, event identities,
database/indexer/RPC technology, framework, toolchain, or deployment.

## Architectural drivers

- Protect controlled principal by minimizing the financial-authority boundary.
- Preserve a single authority for each material fact and lifecycle point.
- Keep private service truth separate from public settlement truth.
- Keep source-platform workflows independently usable during BumpBox, Solana,
  RPC, or indexer failure.
- Make RPC, indexing, read models, webhooks, and frontends rebuildable or
  replaceable rather than authoritative.
- Support one reference backend in the MVP without pretending that a
  production-grade generic abstraction already exists.
- Preserve a conceptual replacement and migration boundary.
- Keep LuKul outside the MVP dependency and signing graph.
- Keep public-chain metadata and correlation risk explicit.

## Binding constraints

Any accepted option MUST preserve:

- ADR-0000 and ADR-0021;
- the accepted product contract;
- LuKul isolation;
- private/public data separation;
- Package Vault authority for accepted settlement facts;
- source-platform authority for private service facts;
- one reference backend in the MVP and no second backend implementation;
- no private service content required on-chain;
- no direct adapter fund release;
- no frontend, RPC provider, indexer, read model, webhook, or application
  database authority for funds; and
- independent source and settlement failure behavior.

## Assumptions

- Package Vault remains unimplemented and provisional as a component name.
- The proposed AIP-2 specifications remain pending AIP-2C owner review.
- Standard Solana and SPL Token behavior supplies public execution and token
  facts but does not assign BumpBox responsibilities.
- A signature proves control of a signing key for signed bytes, not
  comprehension, beneficial ownership, service truth, or neutrality.
- Durable downstream effects require finalized settlement and explicit
  reconciliation.
- Program implementation remains unauthorized.

## Credible options

Exactly five options are in scope.

### OPTION_1 — Coupled product and settlement system

BumpBox, Package Vault, and the private source platform are treated as one
coupled operational and authority system.

### OPTION_2 — Layered responsibility boundary

BumpBox owns claim-policy orchestration, minimized public vocabulary, adapter
contracts, transaction-intent coordination, and derived reconciliation and
presentation. Package Vault owns accepted settlement state, constrained
financial movement, and settlement terminality under later accepted rules.
Private source platforms own private agreements, terms, service records,
delivery events, evidence, and corrections. Frontends, RPC providers,
adapters, indexers, read models, webhooks, and application databases remain
derived or observational and non-authoritative for funds.

### OPTION_3 — Package Vault treated as a wholly external backend

BumpBox owns policy and integration contracts while treating Package Vault as
a wholly external settlement service.

### OPTION_4 — Fully generic multi-backend abstraction now

BumpBox defines a production-grade multi-backend abstraction before a second
real backend requirement exists.

### OPTION_5 — Adapter-only, no-custody boundary

BumpBox stops at sanitized claim intent and includes no settlement custody
boundary.

## Evaluation criteria

Options are evaluated against accepted position and requirements, authority
clarity, financial-security concentration, privacy minimization, failure
independence, replacement and migration, MVP scope, verification surface,
operability, maintainability, and reversibility before implementation.

No option receives implementation credit; no program exists.

## Option analysis

### OPTION_1 analysis

- **Source independence:** Poor. A coupled system makes private workflows
  vulnerable to settlement or BumpBox outages.
- **Privacy:** Poor. Authority coupling encourages unnecessary private-to-public
  data flow and duplicated private records.
- **Failure coupling:** High. One outage or operator compromise can affect
  otherwise independent domains.
- **Replacement difficulty:** High. Backend and source replacement become
  product-wide migrations.
- **Financial-authority ambiguity:** Critical. Product, source, and settlement
  operators could be mistaken for interchangeable authorities.
- **Constraint fit:** Conflicts with accepted source independence and the
  one-authority-per-domain requirement.

### OPTION_2 analysis

- **Source independence:** Strong. Private source workflows remain independent.
- **Privacy:** Strongest compatible option. Only minimized public facts cross
  into settlement.
- **Failure coupling:** Bounded. Each domain exposes degraded status without
  rewriting the other.
- **Replacement difficulty:** Moderate. The backend is explicit, and the
  authority-transfer boundary is visible without implementing a generic
  abstraction.
- **Financial-authority clarity:** Strong. Package Vault is the smallest
  financial-authority boundary; supporting systems remain non-authoritative.
- **Constraint fit:** Matches ADR-0000, conceptually realizes ADR-0021 without
  code, and preserves the accepted product contract.
- **Evidence classification:** `RECOMMENDATION`.

### OPTION_3 analysis

- **Source independence:** Strong.
- **Privacy:** Compatible if integration remains minimized.
- **Failure coupling:** Bounded, but operational responsibility can become
  underspecified.
- **Replacement difficulty:** Presents a useful future replacement posture.
- **Financial-authority clarity:** Package Vault remains authority, but calling
  it wholly external understates its selected MVP architectural role and the
  verification BumpBox must own around it.
- **Constraint fit:** Partly compatible but too detached for the accepted
  reference-kernel strategy.

### OPTION_4 analysis

- **Source independence:** Potentially strong, but unrelated to the immediate
  source boundary.
- **Privacy:** Risks a lowest-common-denominator schema and expanded public
  vocabulary.
- **Failure coupling:** Adds more modes before they can be validated.
- **Replacement difficulty:** Appears low but shifts cost into premature
  abstraction and migration contracts.
- **Financial-authority clarity:** Multiple backend semantics expand the
  verification surface.
- **Constraint fit:** Conflicts with the one-backend MVP and adds a second-
  backend design without evidence.

### OPTION_5 analysis

- **Source independence:** Strong.
- **Privacy:** Strong because only minimized intent crosses the boundary.
- **Failure coupling:** Low for source workflows.
- **Replacement difficulty:** Low because no custody backend is part of the
  product.
- **Financial-authority clarity:** Clear, but removes the accepted reference
  settlement responsibility from BumpBox's architecture.
- **Constraint fit:** A genuine future pivot, but adopting it now would reopen
  ADR-0021 and the accepted product contract rather than implement this ADR.

## Decision

No option is accepted in this sprint. `OPTION_2` is recommended because it:

- matches ADR-0000;
- realizes ADR-0021 conceptually without authorizing code;
- assigns one authority per domain;
- preserves source independence;
- concentrates financial authority in the smallest backend boundary;
- preserves conceptual backend replacement;
- avoids premature multi-backend implementation; and
- keeps supporting systems non-authoritative.

The recommendation MUST NOT be represented as an owner decision before the
gate below receives an explicit response.

Question:

Should ADR-0006 accept OPTION_2, establishing the layered BumpBox,
Package Vault, private-source, adapter, and derived-system responsibility
boundary described by the reviewed AIP-2 specifications?

Response syntax:

```text
GATE-ADR0006-001: ACCEPT_OPTION_2
GATE-ADR0006-001: REJECT
GATE-ADR0006-001: DEFER
GATE-ADR0006-001: AMEND: <complete replacement boundary>
```

Current gate status:

Pending owner response

## Normative consequences

Only if `OPTION_2` is later accepted:

1. The [system context](../architecture/system-context.md) governs the logical
   context boundary.
2. The [stakeholder specification](../architecture/stakeholders-and-concerns.md)
   governs stakeholder concerns.
3. The [source-of-truth matrix](../architecture/source-of-truth-matrix.md)
   governs material facts, lifecycle authority, responsibility, and
   reconciliation principles.
4. The [on-chain/off-chain boundary](../architecture/onchain-offchain-boundary.md)
   governs field placement and data flows.
5. Package Vault remains the only MVP reference backend and financial
   authority for accepted settlement state.
6. Private source platforms remain authoritative for private service facts and
   independently operable.
7. Adapters may emit intent but never release funds.
8. Frontends, SDKs, RPC providers, indexers, read models, webhooks, and
   application databases remain non-authoritative for funds.
9. Backend replacement requires explicit authority transfer, migration,
   reconciliation, and owner review.

## Positive consequences

- One fact-specific authority per domain reduces ambiguity.
- The fund-critical boundary remains smaller than the full BumpBox product.
- Private service content does not become a Package Vault concern.
- Source failures and settlement failures have independent recovery sources.
- Indexers and read models can be rebuilt and replaced.
- The architecture permits later backend replacement without building an
  unneeded second backend now.
- SDK, frontend, and adapter responsibilities remain testable against explicit
  boundaries.

## Negative consequences and accepted trade-offs

If accepted, the option introduces cross-domain coordination and explicit
reconciliation work. Users may see qualified states such as unknown, stale,
finalized-but-unreconciled, or source-unavailable. Package Vault remains a
fund-critical implementation and assurance burden. Backend replacement is
possible but not free: persistent public state, clients, indexers, and
integrations can lower reversibility. Public-chain privacy limitations remain.

The option deliberately rejects both convenience coupling and a generic
multi-backend surface. It therefore requires disciplined links between
specifications and later migration decisions.

## Security and privacy impact

### Security impact

- Financial authority is concentrated in Package Vault rather than spread
  across adapters, frontend, RPC, indexer, or source platform.
- A compromised adapter can propose malicious intent but MUST NOT directly
  move funds; later signer and instruction enforcement remains essential.
- A compromised frontend can mislead users but MUST NOT change authoritative
  settlement rules; signing-preview and origin controls remain later work.
- A retained upgrade authority can replace executable logic and remains a
  critical unresolved superuser boundary.
- Reconciliation detects but does not automatically repair financial
  divergence.

### Privacy impact

- Private agreements, identities, terms, service records, evidence, and
  narratives remain off-chain and source-owned.
- Wallets, amounts, timing, program relationships, and standard token activity
  remain public and linkable.
- Indexers amplify public metadata and MUST NOT enrich it with private source
  context.
- Commitments and opaque references do not provide confidentiality.
- LuKul private data remains inaccessible and outside the repository.

## Operational impact

BumpBox operations own qualified transaction coordination, indexer/reconciler
health, freshness, and discrepancy presentation. Package Vault and Solana own
settlement execution and public state under their separate boundaries. Private
source operators own their records and availability. Every outage must present
which domain is unavailable rather than fabricating a unified status.

The indexer and read model must be rebuildable. RPC, PubSub, and webhook data
remain observations or hints. Queue, retry, storage, provider, and failover
choices remain AIP-6/AIP-7 work.

## Compatibility and migration

Package Vault is the only MVP backend considered for realization. BumpBox may
use backend-neutral product concepts only where justified by accepted product
semantics; it MUST NOT implement a generic second-backend contract now.

A future replacement requires a separate decision that identifies old and new
authorities, cutover evidence, persistent-state treatment, client and decoder
compatibility, public-history continuity, reconciliation, rollback limits, and
operational ownership. Finalized history from the old authority cannot be
silently reinterpreted by the replacement.

## Reversibility and exit strategy

Before implementation, this proposed boundary is highly reversible through
AIP-2C amendment. After accounts, deployments, public transactions, client
interfaces, or external integrations exist, reversibility decreases.

Exit options after later implementation may include replacing Package Vault
through a new ADR and migration, retiring the settlement path while retaining
read-only history, or returning to an adapter-only product. None is selected
here. AIP-7 must block production use until migration and rollback limits are
explicit.

## Verification and fitness functions

AIP-2C review must verify that:

- every material fact has one lifecycle-specific authority;
- source and settlement truth cannot overwrite one another;
- Package Vault is non-authoritative for private service content;
- source systems and all supporting systems are non-authoritative for funds;
- raw token balance and controlled liability remain distinct;
- finalized, indexed, and reconciled status remain distinct;
- all required conflict and failure cases have explicit non-fabrication rules;
- no second backend is proposed for MVP implementation;
- LuKul remains isolated; and
- later-phase implementation questions remain deferred.

Later verification families must include authority-negative tests, privacy
boundary tests, finalized reconciliation tests, degraded-mode scenarios,
version/decoder failure tests, and upgrade/governance review. This ADR claims
none currently pass.

Evidence required for the owner gate consists of the proposed source-of-truth
matrix, on-chain/off-chain boundary, responsibility and conflict inventories,
official Solana authority/finality evidence, and owner review.

## Residual risks

- Exact fund-moving instruction authority is unresolved.
- State machines, deadlines, resolver liveness, and terminality are unresolved.
- Token custody, accounts, accounting, surplus, closure, and pause are
  unresolved.
- Upgrade governance and real-world key control are unresolved.
- Commitment, adapter, revision, and detailed reconciliation mechanisms are
  unresolved.
- Indexer, wallet, signing-origin, RPC, and deployment technologies are
  unresolved.
- Public-chain linkability cannot be removed by this boundary.
- ADR-0006 and the supporting specifications remain unaccepted.
- Program implementation remains unauthorized.

## Deferred decisions

- **AIP-2B.3/ADR-0007:** detailed actor powers, trust boundaries, privilege
  overlap, address limitations, and frontend/wallet controls.
- **AIP-2B.4:** measurable quality-attribute scenarios.
- **AIP-3:** states, transitions, deadlines, resolver liveness, exact role and
  signer enforcement, cancellation, permissionless eligibility, and
  terminality.
- **AIP-4:** mint, token validation, vault/accounts, accounting, surplus, rent,
  closure, financial pause, upgrade governance, and versioning.
- **AIP-5:** commitments, canonicalization, nonce policy, adapter schemas,
  event/source identity, revisions, idempotency, detailed reconciliation, and
  privacy threats.
- **AIP-6:** framework, toolchain, repository topology, generated clients,
  storage/indexer/RPC technology, signing, and deployment.
- **AIP-7:** operations, incident response, production gates, final
  traceability, and implementation authorization.

ADR-0006 does not decide states, transitions, deadlines, resolver liveness,
exact role enforcement, signer checks, account/PDA structure, token CPI,
token-account validation, accounting equations, surplus policy, commitment
format, adapter schema, idempotency algorithm, event identity, cursor format,
technology, toolchain, or deployment.

## Review triggers

Review this ADR when:

- AIP-2C accepts, rejects, defers, or amends the owner gate;
- accepted product requirements or ADR-0021 change;
- a second real settlement backend becomes evidence-backed;
- a backend replacement or migration is proposed;
- implementation exposes an authority ambiguity;
- public/private data assumptions change;
- upgrade or deployment governance changes; or
- a separately authorized LuKul integration proposes a material change to
  data access, signing origin, authentication, shared infrastructure, failure
  coupling, status synchronization, or operational ownership.

A separate LuKul ADR is not created in AIP-2. The accepted owner decision and
product contract remain authoritative for current isolation. A future ADR is
justified only by a separately authorized material integration change.

## References

- [ADR-0000 — Project identity and positioning](ADR-0000-project-identity-and-positioning.md)
- [ADR-0021 — Reference-kernel strategy](ADR-0021-reference-kernel-strategy.md)
- [Accepted product contract](../product/product-contract.md)
- [MVP and non-goals](../product/mvp-and-non-goals.md)
- [Owner decision record](../product/owner-decision-record-2026-08-27.md)
- [System context](../architecture/system-context.md)
- [Stakeholders and concerns](../architecture/stakeholders-and-concerns.md)
- [Source-of-truth matrix](../architecture/source-of-truth-matrix.md)
- [On-chain/off-chain boundary](../architecture/onchain-offchain-boundary.md)
- [AIP-2 entry gate](../architecture/aip-2-entry-gate.md)
- [Settlement-backend conformance](../research/settlement-backend-conformance.md)
- [Open questions](open-questions.md)

Official platform evidence uses the bounded AIP-2B.2A registry (EXT-001
through EXT-017). It supports Solana account, transaction, finality,
observability, upgrade-authority, public-visibility, fee-payer, and wallet-
interface facts only. No external source was re-accessed in AIP-2B.2B, and no
external fact is treated as an implemented BumpBox control.
