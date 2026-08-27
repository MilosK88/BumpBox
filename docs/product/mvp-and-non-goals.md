Artifact class: Product scope boundary
Status: Accepted for architecture use
Owner acceptance: Granted on 2026-08-27
Delivery horizon: MVP
Assurance: Prototype only; security unreviewed; legally unreviewed; production blocked
Implementation authority: None
Last updated: 2026-08-27

# MVP and Non-Goals

Uppercase normative terms describe the accepted product scope for AIP-2. They
do not authorize implementation.

## Purpose and status

This document separates the accepted architecture scope for the eventual
educational MVP from its first bounded implementation slice, explicit
non-goals, stretch work, and future work. Acceptance defines AIP-2 product scope;
no listed outcome is implemented or authorized for implementation by this
document.

BumpBox is the accepted current project name under
[ADR-0022](../decisions/ADR-0022-public-branding.md). Scope acceptance is
recorded by `GATE-PRODUCT-001: ACCEPT` in the
[owner decision record](owner-decision-record-2026-08-27.md). Neither decision
authorizes implementation, completes legal name clearance, or finalizes the
Package Vault component codename.

## Accepted complete MVP scope for architecture

The eventual educational prototype is scoped to demonstrate, using only
synthetic data and valueless tokens:

- a provider-created settlement-agreement proposal;
- client review and exact valueless-token funding;
- a finite package of fixed, equally priced service units;
- authorized claim submission;
- bilateral approval;
- bilateral rejection;
- eligible claim cancellation;
- optimistic challenge;
- permissionless finalization of an eligible uncontested claim;
- challenged-claim resolution within bounded authority;
- a bounded resolver-timeout exit;
- exact controlled-value release;
- refund of unused controlled liability under the owner-accepted exit rules;
- agreement completion;
- structured public settlement events;
- finalized read-model reconciliation;
- conversion of a synthetic delivery event into a sanitized claim proposal; and
- a clear prototype signing and status interface with no live LuKul connection.

These are product outcomes, not accepted instruction names, account structures,
deadline inequalities, resolver powers, token-account designs, or implementation
authorization.

## First implementation slice

The first behavioral implementation milestone MUST remain no broader than:

```text
provider creates proposal
→ client funds valueless test-token vault
→ state, authorization, and accounting tests pass
```

No claim behavior belongs in that slice.

### First-slice exclusions

The first slice explicitly excludes:

- a claim account or other claim-state representation;
- claim submission;
- bilateral confirmation;
- optimistic confirmation;
- a resolver or resolver authority;
- challenged claims;
- agreement expiry or refund behavior;
- account closure;
- a generated application SDK;
- a web application;
- an indexer;
- an adapter implementation;
- devnet deployment; and
- any real-value behavior.

The first slice remains unchanged and unauthorized. Claim behavior remains
excluded. A separate bounded implementation authorization is required after all
governing architecture decisions close.

## MVP architecture constraints

| Constraint | Status basis | Product boundary |
| --- | --- | --- |
| Localnet/devnet only | `OWNER_DIRECTIVE` | Mainnet is prohibited. Devnet still requires separate deployment authorization. |
| Valueless standard SPL token | `OWNER_DIRECTIVE` | No real USDC, production asset, native-value promise, or Token-2022 behavior. |
| Zero protocol fee | `OWNER_DIRECTIVE` | Protocol v1 has no fee leg or dormant treasury economics. |
| One unresolved claim | `OWNER_DIRECTIVE` | One agreement cannot have concurrent unresolved claims in the proposed MVP. |
| Bilateral and optimistic modes only | `OWNER_DIRECTIVE` | Attested confirmation is excluded from v1. |
| Dedicated resolver | `OWNER_DIRECTIVE` | Selection, overlap, power, rotation, timeout, and liveness remain unresolved architecture. |
| Synthetic identities and private terms | `OWNER_DIRECTIVE` | No real person, service, customer, or private source-system record. |
| Synthetic evidence only | `OWNER_DIRECTIVE` | Evidence remains off chain and carries no customer or LuKul content. |
| No live source-platform integration | `OWNER_DIRECTIVE` | The first adapter is synthetic; LuKul remains inaccessible. |
| Prototype-only assurance | `REPOSITORY_BASELINE` | No security, legal, audit, production, fairness, or privacy guarantee. |

The product-level constraints above are accepted for architecture use. They must
not be translated into account, instruction, timing, or custody mechanics until
their governing ADRs receive owner disposition and implementation is separately
authorized. Localnet/devnet and valueless-token restrictions remain binding.

## Non-goals

The proposed MVP is not intended to be any of the following:

- a marketplace or discovery platform;
- a coaching application or LuKul replacement;
- a subscription-billing platform;
- payroll or an employment marketplace;
- a token, NFT, DAO, staking, yield, lending, or insurance product;
- decentralized arbitration;
- automatic on-chain judgment of service quality;
- legally regulated escrow;
- a KYC system;
- an on-ramp or off-ramp;
- a mainnet deployment;
- real-value custody;
- a private evidence repository;
- a confidential-transfer system or confidential-execution environment;
- a multi-backend runtime in the MVP;
- Token-2022 support;
- a production LuKul bridge;
- an invisible-wallet or walletless experience;
- a guaranteed-refund mechanism;
- a guaranteed-fairness mechanism;
- a production financial service; or
- a replacement for a normal private database holding service records.

## Stretch and future work

The classifications below are planning labels, not authorization.

| Item | Classification | Preconditions and limitation |
| --- | --- | --- |
| Attested confirmation | stretch | Requires a separate trust, evidence, privacy, and failure-model decision after bilateral and optimistic evidence exists. |
| Kora fee sponsorship | stretch | Requires measured wallet-friction evidence and ADR-0019; it cannot remove authorization or public-ledger concerns. |
| Embedded wallets | future | Requires separate provider, custody, recovery, security, privacy, legal, and support review. |
| Solana Subscriptions and Allowances | future | May be reconsidered as an adjacent billing primitive; it is not prepaid claim settlement. |
| Second settlement backend | future | Requires full conformance, ADR-0021 reassessment, and a concrete backend-boundary decision. |
| Token-2022 compatibility | future | Requires an extension-risk policy and separate token/accounting review. |
| Multisig or timelock controls | stretch for devnet study; future for production posture | Requires authority, recovery, and operational decisions; labels do not establish safety. |
| Production RPC or indexer providers | future | Requires provider neutrality, retention, recovery, incident, and reconciliation architecture. |
| Live LuKul adapter | future | Requires a separate owner-authorized integration phase, sanitized interface, security and legal review, and independent LuKul operation. |
| Mainnet | future; production blocked | Requires all production gates and a later explicit owner authorization. |
| Real assets | future; production blocked | Requires security, legal, operational, custody, and product evidence not present here. |
| Production customer use | future; production blocked | Requires validated product evidence and all independent assurance and operating gates. |

## Product-level definition of done

The eventual educational MVP would be product-complete only when all of the
following have later been demonstrated:

- every owner-accepted MVP flow runs with synthetic data;
- no real funds, private data, customer data, or production credentials are
  used;
- state, authorization, and controlled-liability outcomes are visible and
  explainable;
- every claimed behavior traces to executable tests and retained evidence;
- known limitations, failure modes, public metadata, and unresolved risks are
  explicit;
- no unsupported novelty, audit, legal, privacy, fairness, or production claim
  appears;
- LuKul remains independent and absent from the MVP dependency graph;
- a normal private database remains identified as the superior authority for
  private service records; and
- owner review is complete at every required product, architecture, security,
  legal, toolchain, and deployment gate.

None of these completion conditions is currently met merely because this scope
document exists.

## Source basis and decision dependencies

- [Product contract](product-contract.md) defines the accepted normative product
  requirements and invariants for AIP-2.
- [ADR-0000](../decisions/ADR-0000-project-identity-and-positioning.md) records
  accepted positioning and the prototype/LuKul boundary.
- [ADR-0021](../decisions/ADR-0021-reference-kernel-strategy.md) selects the
  reference-kernel strategy while preserving adapter-only, integration, and
  abandonment paths for reassessment.
- [ADR-0022](../decisions/ADR-0022-public-branding.md) records BumpBox as the
  accepted current name; the owner decision record separately accepts this MVP
  scope for architecture use.
- [Prior-art register](../research/prior-art-register.md),
  [settlement-backend conformance](../research/settlement-backend-conformance.md),
  and [differentiation analysis](../research/differentiation-analysis.md) provide
  linked research context without being restated as product fact.
- [Open owner questions](../decisions/open-questions.md) tracks unresolved
  validation, naming-diligence, toolchain, protocol, and security gates and the
  realization limits of resolved choices.
