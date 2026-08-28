Artifact class: Normative product requirements
Status: Accepted for architecture use
Owner acceptance: Granted on 2026-08-27
Delivery horizon: MVP
Assurance: Prototype only; security unreviewed; legally unreviewed; production blocked
Implementation authority: None
Last updated: 2026-08-28

# BumpBox Product Contract

Uppercase normative terms describe the accepted product input for AIP-2. They
constrain architecture documentation but do not authorize or prove an
implementation.

## Purpose and status

**Owner response:** `GATE-PRODUCT-001: ACCEPT`.

This document defines the normative product problem, promise, responsibility
boundary, workflow, requirements, invariants, and architecture-phase success
criteria for AIP-2. Accepted requirements may not be silently weakened; a
future change requires a reviewed amendment or superseding decision. Product
hypotheses remain unvalidated, and verification requirements remain
prospective. This acceptance authorizes no program, application, adapter,
indexer, deployment, manifest, tool installation, or other implementation work.
BumpBox is the accepted current name under
[ADR-0022](../decisions/ADR-0022-public-branding.md), and the acceptance record
is [owner decision record — 2026-08-27](owner-decision-record-2026-08-27.md).

No product-market validation, market demand, willingness to pay, legal fitness,
security assurance, or production fitness has been established. Legal and market
clearance for BumpBox remains incomplete, and Package Vault remains a
provisional component codename.

## Problem contract

Some prepaid human-service arrangements create asymmetric risk. Providers may
seek evidence that payment is reserved before delivering a finite package, while
clients may seek protection against payment for service that was not delivered.
Generic payment movement alone does not necessarily express the proposed
unit-level claim, challenge, resolution, and unused-liability workflow.

This is a bounded problem hypothesis, not a claim that every payment processor
lacks authorization, dispute, refund, milestone, or release mechanisms.
Blockchain settlement is justified only where the value of neutral settlement
exceeds wallet, privacy, operational, security, and legal costs. Whether any
candidate cohort reaches that threshold is `UNKNOWN`.

## Product promise

The accepted product promise would enable:

- a client to prepay a finite package of equally priced service units;
- a provider or separately authorized claim submitter to propose the number of
  delivered units without publishing the service content;
- a client to approve, reject, or challenge under the selected confirmation
  policy;
- an uncontested eligible claim to become permissionlessly finalizable;
- a dedicated resolver to decide only a challenged claim within bounded
  authority;
- a finalized claim to release exactly its controlled amount;
- unused controlled liability to remain refundable under owner-accepted
  agreement rules; and
- private service records, evidence, identities, and commercial terms to remain
  outside the public settlement program.

The promise is accepted as a product requirement for architecture use. Exact
roles, deadlines, timeout outcomes, accounts, token behavior, and exits require
later architecture decisions and remain unauthorized for implementation.

## Product boundary

### BumpBox layer

Accepted product-level responsibilities are:

- claim-policy orchestration;
- a privacy-minimized public settlement vocabulary;
- sanitized adapter boundaries;
- settlement-backend conformance rules;
- expectations for finalized reconciliation; and
- product-level transaction and read-model status semantics.

The BumpBox layer is not a service-record database and must not infer fund
movement from application state alone.

### Settlement backend

Accepted backend responsibilities are:

- custody of controlled principal;
- enforcement of settlement authorization and deadlines;
- exact releases and refunds;
- conservation of controlled value; and
- terminal settlement state.

Package Vault is the selected minimal reference backend for architecture under
[ADR-0021](../decisions/ADR-0021-reference-kernel-strategy.md). Its realization
has not started, it remains provisional, and it is not authorized for
implementation. A later conforming external backend may supersede it.

### Source platform

The source platform remains responsible for:

- authoritative private service records;
- private commercial terms and identities;
- correctness, revision, and withdrawal of source events;
- private evidence and dispute narratives; and
- service-domain workflows.

The source platform is not authoritative for fund settlement. The settlement
backend is not authoritative for service content. Neither may silently assume
the other's authority.

## Product actors and intended outcomes

| Actor | Product-level role | Intended outcome | Deliberately unresolved |
| --- | --- | --- | --- |
| Client | Reviews the proposed agreement, supplies controlled principal, and exercises client confirmation rights. | Understand what is reserved, what may release, and what remains refundable. | Exact signing mechanism, deadlines, recovery paths, and instruction enforcement; `client != provider` is accepted for AIP-2. |
| Provider | Proposes an agreement and receives value only through an eligible finalized settlement. | Obtain evidence of reserved principal and predictable claim treatment. | Provider may equal claim submitter; exact enforcement remains unresolved. |
| Claim submitter | Converts an authoritative private delivery fact into a sanitized claim proposal. | Propose units without gaining release authority. | May equal provider; if distinct, accepted address-level limits apply and exact revocation/enforcement remains unresolved. |
| Resolver | Decides a challenged claim within later-defined bounded authority. | Produce a terminal result without becoming a general administrator. | Address separation is accepted; selection, timeout, rotation, instruction enforcement, and real-world independence remain unresolved. |
| Integrator or source platform | Maintains private service truth and may submit sanitized asynchronous intent. | Remain independently usable during settlement outages. | Concrete adapter and idempotency contract. |
| Permissionless finalizer | Submits an eligible finalization transaction. | Advance an already determined transition without choosing amount or destination. | Incentive and fee-payer model. |
| Protocol operator | Performs only later-authorized configuration and safety operations. | Maintain prototype operability without discretionary access to principal. | Administration, pause, rotation, and upgrade boundaries. |
| Indexer or read-model operator | Derives searchable status and reconciles it against chain state. | Present explainable status without becoming authoritative for funds. | Provider, storage, cursor, and recovery design. |

## Accepted AIP-2 boundary assumptions

`GATE-LUKUL-001: ACCEPT` makes LuKul isolation binding: no LuKul access,
dependency, private data, signing origin, or fund authority is permitted in the
MVP. Any future integration requires a separately authorized, sanitized,
asynchronous, idempotent, reversible, reconciliation-based boundary. This
acceptance does not authorize LuKul access or an adapter.

`GATE-ROLE-001: ACCEPT_RECOMMENDED` establishes these address-level premises for
AIP-2:

```text
client != provider

provider may equal claim_submitter

if claim_submitter differs from provider:
  claim_submitter may propose eligible claims
  claim_submitter may cancel eligible claims
  claim_submitter may not approve, reject, challenge, finalize early,
  resolve, receive agreement principal, redirect principal, or receive
  administrator powers

resolver != client
resolver != provider
resolver != claim_submitter
resolver != protocol_administrator

protocol_administrator != resolver
```

Address inequality proves only that public keys differ. It does not prove
separate beneficial ownership, independent human control, absence of collusion,
absence of custodial control, or resolver neutrality. Exact signer, account, and
instruction enforcement remains an AIP-3 decision. Upgrade-authority separation
remains a later governance and deployment decision. No instruction
implementation is authorized.

## Product workflow

```text
private service agreement
→ proposed settlement agreement
→ client funding
→ private authoritative delivery event
→ sanitized claim proposal
→ approval / rejection / challenge / deadline / resolution
→ finalized settlement
→ finalized reconciliation
```

A delivery event may propose a claim. It cannot directly release funds. Every
fund-moving transition must remain subject to the selected settlement policy and
the authoritative settlement state.

## Product requirements

Each requirement below is accepted as a normative AIP-2 product input. Its
classification identifies its source basis; it does not claim validation,
implementation, or verification.

| ID | Requirement | Classification | Horizon | Verification | Blocking decisions |
| --- | --- | --- | --- | --- | --- |
| PRD-001 | The MVP MUST remain useful and reviewable without LuKul. | OWNER_DIRECTIVE | MVP | Demonstrate every MVP outcome with synthetic inputs and no LuKul dependency. | ADR-0000; product-contract owner gate |
| PRD-002 | A source platform MUST remain independently usable when BumpBox, Solana, an adapter, an indexer, or a settlement backend is unavailable. | OWNER_DIRECTIVE | MVP | Degraded-mode architecture scenario and later adapter contract test. | ADR-0006; ADR-0015; ADR-0016 |
| PRD-003 | Public settlement vocabulary MUST remain generic and MUST NOT import marketplace, employment, coaching, reputation, or source-platform semantics. | REPOSITORY_BASELINE | MVP | Vocabulary review and repository fitness scan. | ADR-0000; ADR-0006; ADR-0021 |
| PRD-004 | Identities, service descriptions, exact service content, private terms, evidence, dispute narratives, private source identifiers, and person-linked private timestamps MUST remain off chain. | OWNER_DIRECTIVE | MVP | Data-classification review and prohibited-field tests. | ADR-0013; ADR-0015; privacy architecture |
| PRD-005 | The proposed MVP MUST represent a package as fixed, equally priced service units. | OWNER_DIRECTIVE | MVP | Product scenarios show one unit price and integer claimed-unit counts. | ADR-0003; ADR-0004; owner acceptance |
| PRD-006 | All proposed MVP settlement quantities MUST use integer token base units and MUST NOT rely on fractional display arithmetic. | OWNER_DIRECTIVE | MVP | Boundary and accounting tests planned in the custody specification. | ADR-0003; ADR-0012 |
| PRD-007 | The proposed MVP MUST allow at most one unresolved claim per agreement. | OWNER_DIRECTIVE | MVP | State-model invariant and concurrency tests. | ADR-0008; ADR-0004 |
| PRD-008 | The proposed MVP MUST offer a bilateral confirmation policy in which client action determines claim approval or rejection. | OWNER_DIRECTIVE | MVP | Actor and transition scenarios, including unauthorized-action tests. | ADR-0004; ADR-0007; ADR-0009 |
| PRD-009 | The proposed MVP MUST offer an optimistic policy with a client challenge opportunity and an eligible uncontested finalization path. | OWNER_DIRECTIVE | MVP | Boundary, liveness, and permissionless-finalization scenarios. | ADR-0004; ADR-0009; ADR-0010 |
| PRD-010 | Attested confirmation MUST NOT be part of protocol v1. | OWNER_DIRECTIVE | MVP | Scope scan and absence from v1 transition specifications. | ADR-0004 |
| PRD-011 | A challenged claim MUST use a dedicated resolver whose exact authority and liveness duties remain subject to owner decision. | OWNER_DIRECTIVE | MVP | Later authority matrix, threat scenarios, and liveness tests. | ADR-0005; ADR-0007; ADR-0010 |
| PRD-012 | A finalized claim MUST release exactly the controlled amount established for that claim and MUST NOT release it twice. | ARCHITECTURAL_RECOMMENDATION | MVP | Conservation, replay, and double-release tests. | ADR-0004; ADR-0012 |
| PRD-013 | No protocol administrator MUST have a principal-withdrawal path. | OWNER_DIRECTIVE | MVP | Authority inventory and authorization-negative tests. | ADR-0007; ADR-0011; ADR-0017 |
| PRD-014 | No actor MUST be able to choose an arbitrary payout destination for controlled principal. | REPOSITORY_BASELINE | MVP | Destination-binding specification and account-substitution tests. | ADR-0007; ADR-0012 |
| PRD-015 | Unused controlled liability MUST remain refundable to the client under the later owner-accepted agreement and exit rules. | OWNER_DIRECTIVE | MVP | Conservation equations and every-terminal-path tests. | ADR-0009; ADR-0010; ADR-0011; ADR-0012 |
| PRD-016 | Every funded product state MUST have a documented bounded exit; the exact resolver-failure outcome remains unresolved. | ARCHITECTURAL_RECOMMENDATION | MVP | State/liveness matrix proves reachability of an exit from each funded state. | ADR-0009; ADR-0010; ADR-0011 |
| PRD-017 | Material settlement transitions MUST produce structured public events suitable for versioned interpretation. | ARCHITECTURAL_RECOMMENDATION | MVP | Event contract review and later event/version tests. | ADR-0014; ADR-0016 |
| PRD-018 | Durable downstream effects MUST wait for finalized settlement and explicit reconciliation, not merely a submitted, processed, confirmed, or indexed observation. | REPOSITORY_BASELINE | MVP | Transaction-lifecycle scenarios and reconciliation recovery tests. | ADR-0016 |
| PRD-019 | Authoritative chain state MUST determine settlement status and controlled-value outcomes. | ARCHITECTURAL_RECOMMENDATION | MVP | Source-of-truth matrix and account-state reconciliation tests. | ADR-0006; ADR-0016 |
| PRD-020 | Authoritative private source records MUST determine whether a service-delivery event exists and how it is corrected. | OWNER_DIRECTIVE | MVP | Source-of-truth matrix and adapter contract scenarios. | ADR-0006; ADR-0015 |
| PRD-021 | The first adapter demonstration MUST use synthetic records and synthetic identities. | OWNER_DIRECTIVE | MVP | Fixture review proves synthetic-only inputs. | ADR-0015; privacy architecture |
| PRD-022 | The MVP MUST NOT contain a live LuKul integration or depend on LuKul availability, data, identity, infrastructure, users, or workflows. | OWNER_DIRECTIVE | MVP | Repository and dependency scans; degraded-mode demonstration. | ADR-0000; future ADR-0015 |
| PRD-023 | An adapter or delivery event MAY propose claim intent but MUST NOT directly release funds or become authoritative for settlement. | OWNER_DIRECTIVE | MVP | Trust-boundary review and authorization-negative adapter tests. | ADR-0006; ADR-0015 |
| PRD-024 | The prototype MUST NOT use real funds, real stablecoins, production wallets, or customer assets. | OWNER_DIRECTIVE | MVP | Environment configuration scan and demo-data review. | ADR-0003; ADR-0020 |
| PRD-025 | The prototype MUST NOT connect to or deploy on mainnet. | OWNER_DIRECTIVE | MVP | Fail-closed environment guard and CI fitness check. | ADR-0020 |
| PRD-026 | Product communication MUST state that the prototype is security unreviewed, legally unreviewed, and production blocked. | REPOSITORY_BASELINE | MVP | Documentation and UI copy review. | Security review; legal review; ADR-0020 |
| PRD-027 | Product communication MUST NOT describe BumpBox as legally regulated escrow or make an unqualified legal-escrow claim. | REPOSITORY_BASELINE | MVP | Terminology and public-copy scan. | Legal review; ADR-0023 is accepted and implemented. Dependency-license and generated-artifact license verification remain later operational obligations, not AIP-2 blockers. |
| PRD-028 | Product communication MUST NOT claim anonymity, confidential execution, amount privacy, unlinkability, or protection through a TEE. | REPOSITORY_BASELINE | MVP | Privacy-copy review against public metadata disclosures. | ADR-0000; privacy architecture |
| PRD-029 | Product communication MUST NOT promise a walletless or frictionless wallet experience. | REPOSITORY_BASELINE | MVP | UX-copy review and user comprehension study. | OQ-PRODUCT-001; ADR-0018; ADR-0019 |
| PRD-030 | Every signing surface MUST explain the human-readable intent of the requested action. | ARCHITECTURAL_RECOMMENDATION | MVP | Signing comprehension scenario and accessibility review. | ADR-0018 |
| PRD-031 | Every signing surface MUST visibly identify the selected network. | ARCHITECTURAL_RECOMMENDATION | MVP | Wrong-network and mainnet-guard UI scenarios. | ADR-0018; ADR-0020 |
| PRD-032 | Every funding or settlement surface MUST visibly identify that the MVP mint is valueless and synthetic. | ARCHITECTURAL_RECOMMENDATION | MVP | UI copy and transaction-preview review. | ADR-0003; demo-token owner gate |
| PRD-033 | Before signing, the user MUST be shown the proposed financial consequence, including amount, direction, and affected agreement. | ARCHITECTURAL_RECOMMENDATION | MVP | Transaction-preview comprehension tests. | ADR-0018; transaction-lifecycle architecture |
| PRD-034 | Product status MUST distinguish submitted, processed, confirmed, finalized, indexed, and reconciled observations. | ARCHITECTURAL_RECOMMENDATION | MVP | State-label contract and stale-index scenarios. | ADR-0014; ADR-0016 |
| PRD-035 | Product explanations MUST describe the selected challenge and refund behavior without implying a guaranteed outcome. | ARCHITECTURAL_RECOMMENDATION | MVP | Scenario-based copy review at every relevant state. | ADR-0004; ADR-0009; ADR-0010; ADR-0012 |
| PRD-036 | Any accidental mainnet configuration MUST fail closed before a user can sign or value can move. | OWNER_DIRECTIVE | MVP | Configuration-negative test and release fitness check. | ADR-0018; ADR-0020 |
| PRD-037 | The prototype MUST NOT include private analytics or session-replay capture. | OWNER_DIRECTIVE | MVP | Dependency and runtime-request inspection. | Privacy architecture; repository topology decision |
| PRD-038 | A button click, local submission, or backend acknowledgement MUST NOT be presented as successful settlement. | ARCHITECTURAL_RECOMMENDATION | MVP | Transaction-expiry, rejection, and stale-state UI scenarios. | ADR-0016; transaction-lifecycle architecture |
| PRD-039 | Fee sponsorship, if later evaluated, MUST NOT be described as removing wallet authorization, custody, recovery, signing-origin, or public-ledger concerns. | REPOSITORY_BASELINE | future | Public-copy review and sponsored-transaction threat scenarios. | ADR-0018; ADR-0019 |
| PRD-040 | Status, challenge, refusal, expiry, and recovery explanations SHOULD be accessible in plain language and through assistive technology. | ARCHITECTURAL_RECOMMENDATION | MVP | Accessibility review with keyboard, screen-reader, and error-recovery scenarios. | UI architecture; OQ-PRODUCT-001 |
| PRD-041 | Protocol fee MUST be zero in the proposed v1 prototype. | OWNER_DIRECTIVE | MVP | Accounting specification and fee-leg absence tests. | ADR-0003; ADR-0012 |
| PRD-042 | The proposed v1 prototype MUST use only the standard SPL Token Program with one owner-selected valueless test mint. | OWNER_DIRECTIVE | MVP | Mint/program validation scenarios and environment review. | ADR-0003; mint-policy owner gate |
| PRD-043 | Token-2022 and real USDC MUST NOT be part of the proposed v1 prototype. | OWNER_DIRECTIVE | MVP | Dependency, configuration, and transaction-account scans. | ADR-0003 |
| PRD-044 | Human-readable service terms MUST NOT be required or stored on chain. | OWNER_DIRECTIVE | MVP | Account/event field review and prohibited-payload tests. | ADR-0013; privacy architecture |
| PRD-045 | Private evidence MUST remain off chain and MUST NOT be required for an on-chain transition. | OWNER_DIRECTIVE | MVP | Interface review and negative payload tests. | ADR-0005; ADR-0013; privacy architecture |
| PRD-046 | The source platform MUST NOT become authoritative for funds, and the settlement backend MUST NOT become authoritative for service content. | ARCHITECTURAL_RECOMMENDATION | MVP | Trust and source-of-truth matrices with conflict scenarios. | ADR-0006; ADR-0015; ADR-0016 |

### Traceability corrections

- **2026-08-28 — Non-substantive traceability correction:**
  OQ-LICENSE-001 was removed from PRD-027 because ADR-0023 and the Apache-2.0
  license realization are complete. No product requirement semantics changed.

## Product-level invariants

These invariants are accepted product constraints for architecture use, not
implementation proof:

- **PI-001:** A finalized claim cannot release controlled principal twice.
- **PI-002:** No actor can select an arbitrary payout destination.
- **PI-003:** No private service content is required on chain.
- **PI-004:** Settlement unavailability cannot make a source platform cease its
  independent service-record operation.
- **PI-005:** A public hash is never described as confidentiality, encryption,
  anonymity, or deletion.
- **PI-006:** An application database cannot reverse or redefine finalized
  settlement.
- **PI-007:** An indexer, webhook, or UI is never authoritative for funds.
- **PI-008:** Every funded product state has a documented exit before that state
  is eligible for implementation.
- **PI-009:** A future adapter cannot directly release funds.
- **PI-010:** LuKul remains independently usable and outside the MVP dependency
  graph.
- **PI-011:** Permissionless finalization cannot choose a claim amount or payout
  destination.
- **PI-012:** Raw vault balance cannot silently redefine controlled liability.

## Assumptions and hypotheses

| Statement | Classification | Consequence if false |
| --- | --- | --- |
| A wallet-tolerant service cohort may value neutral reserved settlement. | PRODUCT_HYPOTHESIS | Narrow to a technical demonstration, adapter-only work, or stop. |
| Resolver trust may be acceptable when authority and failure behavior are explicit. | PRODUCT_HYPOTHESIS | Change the model or stop custody work. |
| Challenge workflows may provide more protection than friction. | PRODUCT_HYPOTHESIS | Prefer bilateral-only, ordinary payments, or no product. |
| Providers may accept a bounded timeout-to-no-payout outcome. | PRODUCT_HYPOTHESIS | Revisit liveness or abandon the proposed resolver model. |
| Clients may accept repeated unit review or approval. | PRODUCT_HYPOTHESIS | Reduce interaction frequency or reject the unit-claim model. |
| Wallet creation, recovery, fees, token acquisition, and public linkability may block adoption. | REPOSITORY_BASELINE | Do not describe the product as validated or pilot-ready. |
| An existing conforming backend may later replace Package Vault. | REPOSITORY_BASELINE | Re-run conformance and prefer lower-risk integration. |
| Neutral settlement may not create enough value to exceed conventional-payment benefits. | PRODUCT_HYPOTHESIS | Pivot to adapter-only educational work or stop. |
| Whether a sufficiently large and willing product cohort exists remains unresolved. | UNKNOWN | Do not select or market a cohort without discovery evidence and owner review. |

## Architecture-phase success criteria

AIP product scoping succeeds when:

- the accepted product scope is clear and internally consistent;
- every material product requirement is traceable to a classification and owner
  gate;
- no unsupported novelty or market claim appears;
- no hidden LuKul dependency exists;
- product uncertainty and falsification paths are explicit;
- AIP-2 receives decision-ready inputs for actors, stakeholders, trust,
  authority, source-of-truth, and measurable quality scenarios; and
- implementation remains blocked until required owner decisions close.

These are architecture-phase criteria. They do not establish market success or
prototype completion.

## Dependencies and owner gates

The accepted product contract depends on:

- accepted ADR-0000 for positioning;
- accepted ADR-0021 for the reference-kernel strategy;
- the two-layer architecture audience recorded through OQ-PRODUCT-001;
- open OQ-VALIDATION-001 for minimum discovery evidence;
- future instruction-level role, confirmation, time, resolver, custody, privacy,
  reconciliation, upgrade, toolchain, and production-gate decisions; and
- a later bounded implementation authorization.

Accepted ADR-0022 governs only the current branding and historical-name
treatment; it does not satisfy any implementation gate in this list.

## Source basis and decision dependencies

- [ADR-0000](../decisions/ADR-0000-project-identity-and-positioning.md) supplies
  accepted positioning, privacy, and LuKul boundaries.
- [ADR-0021](../decisions/ADR-0021-reference-kernel-strategy.md) supplies the
  accepted reference-kernel strategy and genuine exit options.
- [ADR-0022](../decisions/ADR-0022-public-branding.md) supplies the accepted
  current project and repository name without accepting product requirements.
- [Prior-art register](../research/prior-art-register.md) establishes the
  comparable-system evidence boundary.
- [Settlement-backend conformance](../research/settlement-backend-conformance.md)
  establishes that no reviewed backend currently passes the complete candidate
  gate.
- [Differentiation analysis](../research/differentiation-analysis.md) supplies
  the constrained scope differentiation and wallet-friction limitation.
- [Open owner questions](../decisions/open-questions.md) remain authoritative for
  unresolved validation, naming-diligence, toolchain, protocol, and security
  gates and for realization limitations on resolved questions.

This product contract summarizes those sources in independently written product
language. Only the explicit owner decisions recorded on 2026-08-27 are accepted;
research inference and product hypotheses retain their classifications.
