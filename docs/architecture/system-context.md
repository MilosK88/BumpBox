Artifact class: Architecture specification
Status: Proposed
Owner acceptance: Pending AIP-2C
Delivery horizon: MVP architecture
Assurance: Prototype only; security unreviewed; legally unreviewed; production blocked
Implementation authority: None
Last updated: 2026-08-28

# BumpBox System Context

Uppercase normative terms describe the proposed AIP-2 architecture.
They become accepted architecture only after explicit owner review in
AIP-2C.

## 1. Purpose and status

This document proposes the logical context for BumpBox without defining
program behavior or implementation technology. When accepted, it will be the
authoritative source for:

- the logical system boundary;
- systems and people in the C4 context;
- high-level responsibility allocation;
- context-level data flows;
- context-level failure independence; and
- candidate container disposition.

It is not authoritative for exact role permissions, state transitions,
deadlines, instruction accounts, PDA seeds, token custody, commitment encoding,
or deployment technology. Those decisions remain with the later artifacts and
owner gates identified in this document.

Detailed role/action permissions and negative authorities are routed to the
proposed [authority matrix](authority-matrix.md). Protected assets, trust zones,
boundaries, superusers, and abuse cases are routed to the proposed
[trust model](trust-model.md). The role-separation rationale is routed to
proposed [ADR-0007](../decisions/ADR-0007-role-separation.md); this context does
not duplicate those inventories.

The classifications, relationships, and requirements below are proposed. They
do not assert that any application, program, adapter, indexer, or database
exists, and they grant no implementation authority.

## 2. Accepted architecture inputs

This proposal is constrained by the following accepted inputs:

- BumpBox is a privacy-minimizing service-delivery claim and settlement-policy
  layer for recurring prepaid services. It is not a novel generic escrow
  primitive, marketplace, subscription system, legal escrow service,
  confidential blockchain, trusted execution environment, or production
  financial service.
- Package Vault is the selected one-backend reference strategy for MVP
  architecture. It remains an independently authored, unrealized,
  localnet/devnet-only reference kernel with a provisional component name. It
  is not the product moat and no second backend belongs in the MVP.
- The technical and educational audience comprises Solana developers,
  architecture reviewers, security and privacy reviewers, and service-platform
  integrators. The product-discovery audience comprises wallet-tolerant service
  providers and clients already using prepaid packages, credits, blocks, or
  retainers. This is an architecture assumption, not product validation.
- LuKul is inaccessible, is not an MVP dependency or primary cohort, and MUST
  remain independently operational. No current or future-looking statement in
  this document authorizes LuKul access or an adapter.
- The accepted address-level role relationships constrain later trust and
  authority work. Exact signer and instruction enforcement remains deferred to
  AIP-3.
- Address inequality proves only that public keys differ. It does not prove
  separate beneficial ownership. It does not prove independent human control.
  It does not prevent collusion. It does not identify custodial control. It
  does not prove resolver neutrality.
- The accepted product contract, MVP/non-goals, terminology, and owner decision
  record are the normative product inputs. Dated research remains informative
  evidence and is not the authority for current decision status.

## 3. System of interest

`SYS-001 BumpBox claim and policy layer` is the system of interest. It frames
private delivery facts as sanitized claim intent, coordinates human review and
wallet authorization, presents settlement status, and reconciles derived views
with accepted settlement state. It MUST NOT become a private service-record
authority or a financial authority.

BumpBox is logically distinct from `SYS-002 Package Vault reference settlement
backend`. Package Vault is the proposed settlement authority for accepted
settlement state only. The private source platform retains private service
truth, while wallets, Solana, the standard SPL Token Program, and RPC
infrastructure remain external dependencies.

The logical product boundary may include operational elements that have no
settlement authority. In particular, a frontend and indexer can belong to the
BumpBox product while remaining outside the settlement trust boundary.

## 4. Logical system boundary

The proposed classification vocabulary is:

| Classification | Meaning |
| --- | --- |
| `inside_bumpbox` | Part of the logical BumpBox product or its MVP operational support, but not automatically financially authoritative. |
| `inside_package_vault` | Part of the separately bounded Package Vault settlement backend. |
| `private_source_system` | Private system authoritative for service facts and private records, outside BumpBox financial authority. |
| `external_dependency` | Independently operated dependency that BumpBox observes or invokes but does not control as product truth. |
| `future_boundary` | Explicitly excluded from the current MVP dependency graph and subject to a later owner-authorized phase. |

The proposed boundary allocation is:

- `inside_bumpbox`: the claim and policy layer, web frontend,
  indexer/reconciliation service, rebuildable read-model database, and synthetic
  adapter used only with generated non-customer inputs;
- `inside_package_vault`: the one proposed Package Vault program boundary;
- `private_source_system`: the private source platform and its private
  terms/evidence store;
- `external_dependency`: wallet, Solana cluster, standard SPL Token Program,
  and RPC infrastructure; and
- `future_boundary`: any real source-platform adapter, including any separately
  authorized future LuKul boundary.

Package Vault MUST be authoritative for accepted settlement state only and
MUST NOT be authoritative for private service records. The private source
platform MUST be authoritative for private service facts and MUST NOT be
authoritative for funds. A delivery event MAY propose claim intent; it MUST NOT
directly release funds.

The frontend, indexer, RPC provider, adapter, application database, webhook, and
source platform MUST NOT be authoritative for funds. Finalized Package Vault
state remains the settlement reference proposed for downstream reconciliation.

## 5. People and external systems

### People

| ID | Person | Context definition |
| --- | --- | --- |
| `ACT-001` | Client | Reviews a proposal, authorizes funding through a wallet, and later exercises only owner-accepted client rights. Exact transitions remain deferred. |
| `ACT-002` | Provider | Proposes an agreement and may also be the claim submitter. It receives value only through eligible accepted settlement. |
| `ACT-003` | Resolver | Separately addressed party for later-defined challenged-claim decisions. Address separation does not prove neutrality. |
| `ACT-004` | Integrator/source-platform operator | Operates an independent private source system and may, in a future phase, emit sanitized asynchronous intent through an adapter boundary. |

The detailed stakeholder set, including operational and governance roles, is
defined in [Stakeholders and Concerns](stakeholders-and-concerns.md).

### External systems

- `SRC-001 Private source platform` owns private service truth and continues its
  core workflow without BumpBox.
- `EXT-001 Wallet` is the user authorization boundary. BumpBox cannot sign
  independently.
- `EXT-002 Solana cluster` executes submitted transactions and holds public
  account and transaction state.
- `EXT-003 Standard SPL Token Program` is the external token-program boundary
  accepted at product level; exact custody interaction is deferred.
- `EXT-004 RPC infrastructure` observes and submits to Solana but does not
  determine financial truth.
- `FUT-001 Future source-adapter boundary` is excluded from the MVP and may
  exist only after separate authorization.

## 6. C4 system-context view

The diagram is C4-semantic but uses standard GitHub-supported Mermaid flowchart
syntax. Solid arrows are current MVP architecture relationships. Dotted arrows
are future-only relationships. The diagram does not select a technology,
instruction, account, PDA, or state model.

```mermaid
flowchart LR
  ACT001["ACT-001 Client"]
  ACT002["ACT-002 Provider"]
  ACT003["ACT-003 Resolver"]
  ACT004["ACT-004 Integrator / source-platform operator"]

  subgraph BB["BumpBox logical product boundary"]
    SYS001["SYS-001 Claim and policy layer"]
    SYS003["SYS-003 Web frontend"]
    SYS004["SYS-004 Indexer / reconciliation service"]
    SYS005["SYS-005 Read-model database"]
    SYS006["SYS-006 Synthetic adapter"]
  end

  SYS002["SYS-002 Package Vault reference backend"]
  SRC001["SRC-001 Private source platform"]
  SRC002["SRC-002 Private terms / evidence store"]
  EXT001["EXT-001 Wallet"]
  EXT002["EXT-002 Solana cluster"]
  EXT003["EXT-003 Standard SPL Token Program"]
  EXT004["EXT-004 RPC infrastructure"]
  FUT001["FUT-001 Future source-adapter boundary"]

  ACT001 -->|"CTX-REL-001 review and intent"| SYS003
  ACT002 -->|"CTX-REL-002 proposal and intent"| SYS003
  ACT003 -->|"CTX-REL-003 later bounded resolution intent"| SYS003
  ACT004 -->|"CTX-REL-004 private workflow operation"| SRC001
  SYS003 -->|"CTX-REL-005 transaction intent"| EXT001
  EXT001 -->|"CTX-REL-006 authorized transaction submission"| EXT002
  SYS003 -->|"CTX-REL-007 public reads and submission relay"| EXT004
  EXT002 -->|"CTX-REL-008 public observations"| EXT004
  EXT004 -->|"CTX-REL-009 observed chain data"| SYS004
  SYS004 -->|"CTX-REL-010 derived reconciled projection"| SYS005
  SYS005 -->|"CTX-REL-011 status projection"| SYS003
  SYS006 -->|"CTX-REL-012 synthetic sanitized intent"| SYS001
  SYS001 -->|"CTX-REL-013 settlement intent and reads"| SYS002
  SYS002 -->|"CTX-REL-014 program execution and public state"| EXT002
  SYS002 -->|"CTX-REL-015 conceptual token-program invocation"| EXT003
  EXT003 -->|"CTX-REL-016 token execution and public state"| EXT002
  SRC001 -->|"CTX-REL-017 private record access"| SRC002
  SRC001 -.->|"CTX-REL-018 future sanitized event"| FUT001
  FUT001 -.->|"CTX-REL-019 future claim intent"| SYS001
```

**Legend:** solid arrow = MVP context relationship; dotted arrow = future-only
relationship. Boundary placement expresses logical ownership, not deployment
technology or financial authority.

## 7. Relationship catalogue

Every arrow in the context diagram has exactly one catalogue entry below.
Authentication and authorization are expectations for later architecture, not
implemented controls.

| ID | Source → destination | Purpose and direction | Data exchanged / classification | Sync style | Authentication / authorization expectation | Authoritative side | Failure behavior | Horizon | Later owner |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `CTX-REL-001` | `ACT-001` → `SYS-003` | Client reviews status and expresses intent. | Human-readable intent plus public/derived status; no private evidence. | Interactive | Frontend session is not financial authentication; wallet authorization is separate. | Neither for funds; client owns its intent. | Show unavailable or stale, never fabricate settlement. | MVP | AIP-2B.3 and ADR-0018 |
| `CTX-REL-002` | `ACT-002` → `SYS-003` | Provider proposes agreement or later claim intent. | Sanitized proposal and public/derived status. | Interactive | Identity presentation must not substitute for later wallet authorization. | Provider owns expressed intent; Package Vault owns settlement. | Preserve draft locally only as non-authoritative or report failure. | MVP | AIP-2B.3 and AIP-3 |
| `CTX-REL-003` | `ACT-003` → `SYS-003` | Resolver presents later-bounded resolution intent. | Sanitized resolution intent and public status. | Interactive | Later wallet signature and role checks required; address difference is not neutrality. | Package Vault after accepted execution. | No inferred or default resolution from frontend failure. | MVP architecture | ADR-0007 and AIP-3 |
| `CTX-REL-004` | `ACT-004` → `SRC-001` | Operate private service workflows. | Private service records, terms, identities, and evidence. | Source-defined | Private source-system controls; no BumpBox authority. | `SRC-001` for private service facts. | Private workflows continue without BumpBox. | MVP boundary | Future source-platform architecture |
| `CTX-REL-005` | `SYS-003` → `EXT-001` | Ask the wallet to review and authorize transaction intent. | Public transaction intent, network, amount, direction, and affected agreement. | Interactive | Wallet obtains user authorization; frontend cannot sign independently. | Wallet/user for signing intent; chain for result. | Refusal or wallet outage stops submission and is shown honestly. | MVP | ADR-0018 and AIP-3 |
| `CTX-REL-006` | `EXT-001` → `EXT-002` | Submit a user-authorized transaction. | Signed public transaction and fee information. | Interactive submission | Valid signatures authorize only the submitted transaction; program rules still govern. | Solana/Package Vault state after execution and accepted finality. | Failure, expiry, or non-finality remains unsettled. | MVP | AIP-2B.4 and later transaction lifecycle |
| `CTX-REL-007` | `SYS-003` → `EXT-004` | Request public observations or relay a signed transaction. | Public account/transaction queries and signed public payloads. | Request/response | RPC credentials, if any, grant service access, not fund authority. | Solana/Package Vault, not RPC. | Mark unavailable or stale; do not convert acknowledgement into settlement. | MVP | ADR-0016 and ADR-0018 |
| `CTX-REL-008` | `EXT-002` → `EXT-004` | Make public chain observations available. | Public account, transaction, commitment, and slot observations. | Observation stream or request/response | Provider access control does not create chain authority. | `EXT-002`; RPC is an observation interface. | Data may lag, omit, duplicate, or reflect a weaker commitment. | MVP | ADR-0016 |
| `CTX-REL-009` | `EXT-004` → `SYS-004` | Supply observed chain data for indexing and reconciliation. | Public observed state and event data. | Asynchronous or polling | Provider/service authentication only; indexer validates identity and finality later. | Chain/Package Vault, never RPC or indexer. | Retry/reconcile later; expose gaps and freshness. | MVP | AIP-2B.2 and ADR-0016 |
| `CTX-REL-010` | `SYS-004` → `SYS-005` | Store a searchable derived projection and reconciliation status. | Public-derived projection, cursor/freshness, and reconciliation metadata. | Asynchronous | Operational write authority only; no financial authority. | Package Vault for settlement; indexer for its own processing status. | Projection remains rebuildable and may be discarded/recreated later. | MVP | AIP-2B.2 and ADR-0016 |
| `CTX-REL-011` | `SYS-005` → `SYS-003` | Present searchable status with freshness and reconciliation labels. | Public-derived status. | Request/response | Read access does not grant settlement authority. | Package Vault finalized state for funds. | Show stale/unavailable; never present an unverified projection as financial truth. | MVP | AIP-2B.4 and ADR-0016 |
| `CTX-REL-012` | `SYS-006` → `SYS-001` | Demonstrate sanitized claim-intent ingestion using generated records. | Synthetic, sanitized, non-customer claim intent. | Asynchronous logical boundary | Contract-level validation later; no direct fund authority. | Synthetic source for generated event; Package Vault for funds. | Duplicate, missing, or invalid intent must not fabricate settlement. | MVP | AIP-2B.2 and future ADR-0015 |
| `CTX-REL-013` | `SYS-001` → `SYS-002` | Coordinate settlement intent and read accepted settlement state. | Sanitized public settlement intent and public state queries. | Interactive plus observation | Wallet authorization and Package Vault rules govern any transaction. | `SYS-002` for accepted settlement state. | Policy layer reports failure or uncertainty and cannot manufacture success. | MVP | ADR-0006 and AIP-3 |
| `CTX-REL-014` | `SYS-002` → `EXT-002` | Exist as submitted program execution and public account state on Solana. | Public program/account/transaction state. | Transactional observation | Solana transaction/signature rules plus later program authorization. | Finalized Package Vault state on Solana. | Chain unavailability stops new authoritative changes; prior finalized state is not rewritten by applications. | MVP | AIP-3, AIP-4, ADR-0016 |
| `CTX-REL-015` | `SYS-002` → `EXT-003` | Conceptually request standard-token behavior subject to later design. | Public token-account intent; exact accounts and calls deferred. | Transactional | Later program authority and token-program checks; nothing is selected here. | Standard SPL Token Program for token-account effects. | A failed request MUST remain an unsuccessful settlement attempt; no off-chain substitute may fabricate success. | MVP architecture | AIP-4 |
| `CTX-REL-016` | `EXT-003` → `EXT-002` | Execute standard token behavior within Solana transactions. | Public token state and transaction effects. | Transactional | Solana and token-program authorization rules. | Solana token account state. | BumpBox MUST NOT present an unsuccessful token operation as an accepted financial outcome; exact transaction behavior remains later work. | MVP architecture | AIP-4 |
| `CTX-REL-017` | `SRC-001` → `SRC-002` | Read and maintain private terms and evidence. | Private service content, identities, timestamps, and evidence. | Source-defined | Private source-system policy only. | `SRC-001`/`SRC-002` for private service facts. | Source platform defines recovery; BumpBox must not fabricate missing facts. | MVP boundary | Future private-source architecture |
| `CTX-REL-018` | `SRC-001` → `FUT-001` | Future emission of a sanitized authoritative event. | Minimal, versioned, opaque intent data; exact schema deferred. | Asynchronous | Future adapter contract, origin authentication, and idempotency. | Source platform for the private event, not funds. | Queue/retry behavior is future work; source workflow continues independently. | Future | ADR-0015 |
| `CTX-REL-019` | `FUT-001` → `SYS-001` | Future conversion of sanitized event into claim intent. | Sanitized claim intent; no release command. | Asynchronous | Future adapter authorization may propose only; Package Vault still enforces settlement. | Package Vault for funds. | Reject, defer, or reconcile; never directly release funds. | Future | ADR-0006 and ADR-0015 |

## 8. System and boundary inventory

Every system element in the diagram has one stable definition. The listed
trust level is a modelling posture, not a security assurance.

| ID | Name / classification | Responsibility and authoritative facts | Inputs / outputs | Trust and failure behavior | Data classifications / synchronization | Status / later owner |
| --- | --- | --- | --- | --- | --- | --- |
| `SYS-001` | BumpBox claim and policy layer / `inside_bumpbox` | Coordinates product policy and sanitized intent. Authoritative only for its own non-financial orchestration records, never funds or private service truth. | In: human/synthetic intent and public settlement observations. Out: reviewable transaction intent and status. | Treat inputs as untrusted; on failure, stop orchestration and preserve source/settlement independence. | Sanitized intent and public-derived state; interactive plus asynchronous. | MVP architecture; ADR-0006, AIP-2B.2/B.3. |
| `SYS-002` | Package Vault reference settlement backend / `inside_package_vault` | Proposed authority for accepted settlement state and controlled-value outcomes only. | In: later-authorized signed transaction intent. Out: public state/events. | Fund-critical trust boundary; unavailable means no new authoritative transition. | Public on-chain metadata; transactional. | MVP architecture, not implemented; ADR-0006, AIP-3/AIP-4. |
| `SYS-003` | Web frontend / `inside_bumpbox` | Presents intent and derived status; authoritative for neither funds nor private service truth. | In: user input and read-model/RPC observations. Out: wallet requests and status display. | Hostile/compromised presentation is possible; wallet and program rules must remain independent. | Public/derived status and sanitized intent; interactive. | Candidate MVP container; AIP-2B.3, ADR-0018. |
| `SYS-004` | Indexer and reconciliation service / `inside_bumpbox` | Observes public chain data, derives searchable state, and records freshness/reconciliation. Never authoritative for funds. | In: RPC observations. Out: derived projections and alerts. | Untrusted with respect to financial truth; restart or gaps require reconstruction/reconciliation. | Public-derived data; asynchronous. | Candidate MVP container; AIP-2B.2, ADR-0016. |
| `SYS-005` | Read-model database / `inside_bumpbox` | Stores rebuildable derived public projections. Authoritative only for its own processing metadata. | In: indexed/reconciled projections. Out: query results. | Loss must not change funds; stale/unavailable status must be visible. | Public-derived data; asynchronous writes and synchronous reads. | Candidate MVP container; AIP-2B.2/B.4. |
| `SYS-006` | Synthetic adapter / `inside_bumpbox` | Converts generated non-customer events into sanitized claim intent for the educational MVP. | In: synthetic events. Out: sanitized intent. | No financial authority; failure must not create or imply settlement. | Synthetic private-like input and sanitized output; asynchronous. | Conditional MVP container; ADR-0006/ADR-0015 boundary. |
| `SRC-001` | Private source platform / `private_source_system` | Authoritative for private service records, event correctness, revision, and withdrawal. Never authoritative for funds. | In/out: private service workflow; future sanitized events only. | Independent trust domain; continues when BumpBox or settlement is unavailable. | Private off-chain data; source-defined plus future asynchronous export. | External MVP context; future adapter phase. |
| `SRC-002` | Private terms/evidence store / `private_source_system` | Holds human-readable terms, identity, service records, and evidence under source-platform control. | In/out: private source records and authorized private reads. | BumpBox must not assume access or fabricate missing data. | Private off-chain and potentially sensitive; source-defined. | External MVP context; future private-source architecture. |
| `EXT-001` | Wallet / `external_dependency` | Presents transaction intent and produces user-authorized signatures. It is authoritative for neither policy comprehension nor settlement outcome. | In: transaction intent. Out: approval/refusal and signed transaction. | Critical user authorization boundary; outage or refusal stops submission. | Public transaction data plus secret key material that MUST remain inside the wallet boundary; interactive. | MVP external dependency; ADR-0018. |
| `EXT-002` | Solana cluster / `external_dependency` | Executes submitted transactions and stores public account/transaction state. | In: signed transactions. Out: public observations and commitment state. | External availability/finality boundary; applications cannot rewrite finalized history. | Public on-chain data; transactional and observable. | MVP external dependency; AIP-2B.4 and later deployment work. |
| `EXT-003` | Standard SPL Token Program / `external_dependency` | Governs standard token-account effects at a conceptual level. Exact custody design is absent. | In/out: later token instructions and public token state. | External program boundary; Package Vault cannot replace token-program rules. | Public on-chain token metadata; transactional. | MVP architecture; AIP-4. |
| `EXT-004` | RPC infrastructure / `external_dependency` | Submits transactions and exposes observations. It is never authoritative for funds. | In: queries/signed payloads. Out: responses, subscriptions, acknowledgements. | May be stale, incomplete, unavailable, or divergent; consumers must reconcile. | Public observations and operational credentials; request/response or stream. | MVP external dependency; ADR-0016 and later operations. |
| `FUT-001` | Future source-adapter boundary / `future_boundary` | May later carry sanitized asynchronous intent from an independently usable source platform. | In: minimal future event. Out: proposed claim intent or rejection. | No direct fund authority; failure cannot block source workflows or rewrite finalized settlement. | Future opaque/sanitized data; asynchronous. | Future only; ADR-0006 and ADR-0015. |

## 9. Operational boundary versus settlement trust boundary

The logical BumpBox product boundary is wider than the settlement trust
boundary:

- The frontend is proposed inside the logical BumpBox boundary because it
  coordinates wallets and presents intent. It is outside the settlement trust
  boundary: it cannot sign independently, determine financial truth, or change
  authoritative rules. Its compromise can mislead a user, so signing intent and
  authoritative enforcement must remain independently visible.
- The indexer and read-model database are proposed inside the BumpBox
  operational boundary. They are outside financial authority. The database is
  rebuildable, the service may explain and search public state, and it MUST
  expose freshness and reconciliation status. Finalized Package Vault state
  remains authoritative.
- Package Vault has a separate settlement trust boundary. It MUST NOT absorb
  frontend, indexer, adapter, or private source-platform authority.
- Private terms and evidence remain owned by the private source platform. They
  are outside Package Vault and outside BumpBox financial authority. A
  synthetic store MAY emulate that boundary for a demonstration, but BumpBox
  MUST NOT become the authoritative service-record repository.
- SDKs and generated clients are code artifacts/components, not independently
  deployed C4 containers. They have no independent authority and belong in a
  later component or code view.

## 10. Candidate container disposition

This table proposes C4 disposition only; it selects no framework, database,
RPC/indexer vendor, queue, host, package manager, or deployment topology.

| Candidate | C4 container | Horizon | Responsibility | Allowed dependencies | Prohibited dependencies | Authoritative / derived data | Deployment independence / trust boundary | Later sprint |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Web application | Yes | MVP | Present intent, coordinate wallet, show qualified status. | Wallet, RPC, read model. | Private LuKul data; independent signing; financial truth. | No authoritative financial data; public-derived display. | Independently deployable presentation; outside settlement trust. | AIP-2B.3, ADR-0018, AIP-6 |
| Package Vault program | Yes | MVP architecture | Enforce later-accepted settlement behavior. | Solana and standard SPL Token Program. | Private service content; source-system authority; second backend. | Proposed authoritative settlement state; public data. | Independent settlement trust boundary; not implemented. | ADR-0006, AIP-3/AIP-4 |
| Indexer/reconciliation service | Yes | MVP | Observe, derive, reconcile, and expose freshness. | RPC and Package Vault public state. | Fund authority; private service truth. | Derived public projection and processing status. | Independently restartable/rebuildable operational boundary. | AIP-2B.2/B.4, ADR-0016 |
| Read-model database | Yes | MVP | Store searchable rebuildable projections. | Indexer only at the conceptual write boundary. | Becoming a settlement or private-service authority. | Derived data only. | Independently replaceable storage boundary. | AIP-2B.2 and AIP-6 |
| Synthetic adapter | Conditional | MVP demonstration | Turn generated events into sanitized intent. | Synthetic input contract and BumpBox policy layer. | Live LuKul, real customer data, direct fund movement. | Synthetic event status only; no financial truth. | Separate test/demo process if useful; no authority. | ADR-0006 and future ADR-0015 |
| BumpBox SDK | No | MVP/future artifact | Provide handwritten product-facing API after authorization. | Later generated client and public contracts. | Independent authority or hidden financial rules. | None; code artifact. | Not independently operational. | Later component/code view and AIP-6 |
| Generated protocol client | No | Future artifact | Encode a later authoritative public interface. | Authoritative future IDL/specification. | Handwritten policy authority or private data. | None; generated code artifact. | Not independently operational. | AIP-3/AIP-6 |
| Adapter-contract library | No | Future artifact | Describe a future sanitized boundary contract. | Accepted ADR-0006/ADR-0015. | Live source access or fund authority. | None; contract/code artifact. | Not independently operational. | ADR-0015 and AIP-6 |
| Private terms/evidence store | No inside BumpBox; external system | MVP context / future demo substitute | Hold private service facts under source-platform control. | Private source platform. | Package Vault or BumpBox financial authority. | Authoritative private service data externally; never settlement state. | Independent private trust/deployment boundary. | Future source-platform architecture |

## 11. Failure independence and degraded operation

No row below defines a retry algorithm. A component MUST NOT fabricate an
event, status, resolution, or settlement to mask failure.

| Failure | Continues | Stops | Read-only / queued or retried | Must never be fabricated | Authoritative recovery source | User-visible status |
| --- | --- | --- | --- | --- | --- | --- |
| BumpBox unavailable | Private source workflows and already-finalized chain state. | BumpBox orchestration and presentation. | Future sanitized events may remain at the source boundary; policy is not inferred. | Claim intent or settlement success. | Private source records and finalized Package Vault state. | BumpBox unavailable; source workflow independent. |
| Package Vault unavailable through chain/RPC failure | Private source workflows and local review of known data. | New authoritative settlement transitions. | Previously reconciled data is read-only and labelled stale; later submission/reconciliation may retry. | Payout, refund, finality, or chain status. | Finalized Package Vault state when observation returns. | Settlement unavailable or status unknown. |
| Source platform unavailable | Finalized settlement remains queryable if chain/RPC is available. | New authoritative delivery facts and corrections. | Existing public settlement is read-only; no adapter event is invented. | Delivery event or private evidence. | Private source platform after recovery. | Source records unavailable; settlement status separate. |
| Wallet unavailable | Public reads and private source work. | User-authorized transaction submission. | Draft intent may remain non-authoritative. | Signature, approval, or refusal. | Wallet/user action. | Wallet unavailable; no transaction submitted. |
| RPC unavailable | Private source workflows and finalized state already retained elsewhere. | Observation/submission through that provider. | Read model is marked stale; alternate-provider choice is later work. | Current commitment or success. | Solana/Package Vault via restored observation. | RPC unavailable; freshness unknown. |
| Indexer unavailable | Chain settlement and source workflows. | New searchable projections and reconciliation markers. | Existing projection is read-only/stale; indexer later rebuilds from authoritative public state. | Reconciled status. | Finalized Package Vault state. | Index delayed; chain status may be queried separately. |
| Read-model unavailable | Chain settlement, source workflows, and indexer observation if independently possible. | Search/status queries backed by the projection. | Rebuild from reconciled public observations later. | Derived status or history. | Finalized Package Vault state plus indexer replay evidence. | Read model unavailable. |
| Frontend unavailable | Wallet/chain interaction through separately authorized clients, source workflows, and chain state. | This presentation and signing-coordination surface. | No frontend-specific queue is authoritative. | User comprehension, submission, or settlement. | Wallet, Package Vault, and source platform within their scopes. | Frontend unavailable. |
| Synthetic adapter unavailable | Manual architecture review, source independence, and chain status. | Synthetic claim-intent demonstration. | Synthetic event may be retried later without implying settlement. | Delivery or claim intent. | Synthetic fixture source and Package Vault state. | Demo adapter unavailable; no financial effect. |

BumpBox failure MUST NOT block private source-platform workflows.
Source-platform failure MUST NOT rewrite finalized settlement. LuKul remains
outside the MVP dependency graph and MUST remain operational during BumpBox,
Solana, RPC, or indexer failure.

## 12. Context-level data classification

This section sets only context-level boundaries. The proposed detailed
classification and data-flow authority is the
[on-chain/off-chain boundary](onchain-offchain-boundary.md).

| Context class | Examples | Boundary rule |
| --- | --- | --- |
| Public settlement data | Wallet addresses, mint, amounts, timing, transaction relationships, and accepted Package Vault state. | Remains public and potentially linkable; MUST NOT be described as confidential or anonymous. |
| Public-derived operational data | Indexed projections, freshness, reconciliation status, and explanatory read models. | May amplify public metadata and is never authoritative for funds. |
| Sanitized intent | Minimal claim intent with private service content removed. | May propose a later-authorized action but cannot release funds. |
| Private service data | Identities, service descriptions, private terms, exact service timestamps, source identifiers, evidence, and dispute narratives. | Remains in the private source system and MUST NOT be required on chain. |
| Secret material | Wallet secrets, credentials, signing material, and private infrastructure secrets. | MUST NOT enter repository content, public payloads, telemetry, fixtures, or BumpBox-controlled logs. |
| Future opaque reference | A later versioned reference that discloses no private service meaning by itself. | Exact schema and privacy analysis are deferred; opacity is not confidentiality. |

Public ledger data cannot be deleted by BumpBox and may be correlated by
wallet, amount, timing, mint, and relationship. A commitment or opaque value is
not encryption and does not eliminate guessing, equality, or linkage risk.

## 13. Explicit non-responsibilities

BumpBox and Package Vault do not:

- judge service quality automatically;
- store human-readable private service terms on chain;
- store identity or health data on chain;
- provide confidentiality for wallet, amount, timing, or relationship data;
- provide legal escrow status;
- make LuKul dependent on Solana;
- guarantee availability;
- guarantee resolver neutrality;
- eliminate wallet authorization; or
- implement multiple settlement backends in the MVP.

They also do not provide a marketplace, subscription engine, production
financial service, audit assurance, or product-market validation.

## 14. Deferred decisions

- **AIP-2B.2:** proposed [source-of-truth matrix](source-of-truth-matrix.md),
  [on-chain/off-chain boundary](onchain-offchain-boundary.md), and
  [ADR-0006 boundary decision](../decisions/ADR-0006-protocol-and-backend-boundary.md),
  all pending AIP-2C owner review.
- **AIP-2B.3:** detailed trust boundaries, actor authority matrix, and proposed
  ADR-0007.
- **AIP-2B.4:** proposed measurable quality-attribute scenarios and
  architecture fitness functions in the
  [quality-attribute scenario specification](quality-attribute-scenarios.md),
  pending AIP-2C and not executed as verification.
- **AIP-3:** state machines, deadlines, resolver liveness, and instruction
  permissions.
- **AIP-4:** token, vault, accounting, accounts, and upgrades.
- **AIP-5:** commitments, adapter schemas, and privacy threats.
- **AIP-6:** technology, toolchain, repository topology, and deployment.

No reference to a deferred item is an acceptance or implementation
authorization.

Context-level quality measures and failure scenarios are governed by the
[quality-attribute scenario specification](quality-attribute-scenarios.md).
This cross-link does not change the context diagram, relationship catalogue,
system inventory, candidate containers, failure cases, or authority assignments.

## 15. Review and acceptance criteria

AIP-2C may accept this document only when the owner and reviewers confirm that:

- every C4 element and relationship has one stable textual definition;
- BumpBox, Package Vault, private source systems, and external dependencies have
  non-overlapping authoritative responsibilities;
- no frontend, indexer, RPC provider, adapter, webhook, application database,
  or source platform is authoritative for funds;
- Package Vault is not authoritative for private service content;
- LuKul and the private source platform remain independently usable;
- public-ledger linkability and prototype limitations are explicit;
- failure handling never fabricates settlement or private source facts;
- the one-backend MVP boundary and Package Vault's provisional status remain
  visible;
- deferred decisions remain deferred; and
- acceptance would authorize architecture only, not implementation.

Any contradiction with an accepted product requirement or owner decision MUST
stop acceptance until a reviewed amendment identifies the authoritative source.

## 16. Source basis and decision dependencies

- [Product contract](../product/product-contract.md)
- [MVP and non-goals](../product/mvp-and-non-goals.md)
- [Terminology](../product/terminology.md)
- [Owner decision record — 2026-08-27](../product/owner-decision-record-2026-08-27.md)
- [ADR-0000: Project identity and positioning](../decisions/ADR-0000-project-identity-and-positioning.md)
- [ADR-0021: Reference-kernel strategy](../decisions/ADR-0021-reference-kernel-strategy.md)
- [ADR-0022: Public branding](../decisions/ADR-0022-public-branding.md)
- [Differentiation analysis](../research/differentiation-analysis.md)
- [Settlement-backend conformance](../research/settlement-backend-conformance.md)
- [AIP-2 entry gate](aip-2-entry-gate.md)
- [Source-of-truth matrix](source-of-truth-matrix.md)
- [On-chain/off-chain boundary](onchain-offchain-boundary.md)
- [Trust model](trust-model.md)
- [Authority matrix](authority-matrix.md)
- [ADR-0006: Protocol and backend boundary](../decisions/ADR-0006-protocol-and-backend-boundary.md)
- [ADR-0007: Role separation](../decisions/ADR-0007-role-separation.md)

No new external source was required or accessed for this document. Platform
facts are stated only at the context level accepted by repository inputs; later
technical specifications must cite official primary evidence where necessary.
