Artifact class: Architecture specification
Status: Proposed
Owner acceptance: Pending AIP-2C
Delivery horizon: MVP architecture
Assurance: Prototype only; security unreviewed; legally unreviewed; production blocked
Implementation authority: None
Last updated: 2026-08-28

# BumpBox On-Chain/Off-Chain Boundary

Uppercase normative terms describe the proposed AIP-2 architecture.
They become accepted architecture only after explicit owner review in
AIP-2C.

## 1. Purpose and status

This specification proposes the field and data-flow boundary for the BumpBox
MVP architecture. When accepted, it will be authoritative for field
classifications, allowed and prohibited placement, context-level data flows,
public exposure, correlation risks, logging and telemetry rules, fixture rules,
and retention/deletion limitations.

Signer/controller trust, wallet and frontend trust, public authority-address
exposure, private-evidence access, and upgrade-key risk are routed to the
proposed [trust model](trust-model.md). Context-level role and action authority
is routed to the proposed [authority matrix](authority-matrix.md), and the
role-separation rationale is routed to proposed
[ADR-0007](../decisions/ADR-0007-role-separation.md). These bounded references
do not change any `DATA-*` or `FLOW-*` record or classification.

It is not authoritative for final field serialization, account layouts, exact
event schemas, commitment canonicalization, a selected hash, nonce generation,
transport, queues, retry algorithms, database schemas, or implementation
technology. The classifications and flows remain proposed until AIP-2C.

## 2. Classification vocabulary

Only these classifications are valid:

- `public_on_chain`: deliberately stored in or necessarily exposed by public
  chain state or transactions.
- `public_derived`: derived from public facts or published as a sanitized
  operational result; it is not chain authority by itself.
- `private_off_chain`: retained only in an authorized private system.
- `secret`: sensitive authorization or blinding material that is never public
  and must not enter logs, telemetry, fixtures, or repository content.
- `opaque_reference`: minimized, non-semantic, purpose-limited reference whose
  interpretation remains private.
- `commitment_only`: only a later-approved commitment may cross the public
  boundary; the committed content and nonce remain off-chain.
- `prohibited`: prohibited from BumpBox public payloads, on-chain data,
  repository fixtures, logs, and telemetry; a separately governed private
  source may hold it only for its independent purpose.

No classification implies encryption, anonymity, unlinkability, or a right to
delete public chain history.

## 3. Accepted privacy and minimization principles

1. Private source systems retain private agreements, terms, service records,
   human identity, and evidence.
2. Package Vault receives only public facts necessary for later-defined
   settlement enforcement.
3. BumpBox MUST minimize source-to-adapter data and MUST NOT become the
   authoritative service-record repository.
4. A delivery event or adapter event MAY propose intent and MUST NOT release
   funds.
5. Wallet addresses and standard SPL Token activity are public and potentially
   linkable.
6. A commitment is not confidentiality, and an opaque reference is not
   anonymity.
7. LuKul remains inaccessible and independent during the MVP.

## 4. Field inventory

Each record contains every field in the required field schema. `Allowed
systems` does not authorize implementation; it describes proposed placement.

### DATA-001 — Wallet addresses

- **Classification / Proposed authoritative source:** `public_on_chain` / finalized relevant chain state for participation; wallet for a signing interaction.
- **Allowed systems / Prohibited systems:** Wallet, Package Vault state, transaction, RPC, indexer, read model, and frontend / private systems MUST NOT enrich addresses with private identity in public outputs.
- **Public exposure / Persistence / Mutability:** Public and linkable / chain history persists / an address is fixed while role assignments may later change under unresolved rules.
- **Correlation risk / Validation requirement:** High relationship and activity linkage / validate network, program context, and later role constraints.
- **Logging rule / Telemetry rule / Fixture rule:** Log only when operationally necessary / no private enrichment / synthetic addresses with no person-linked history.
- **Retention/deletion limitation:** Off-chain mappings may be deleted under policy; public history cannot.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-012`, `FACT-013`, `FACT-029`, `FACT-031` / `FLOW-009`, `FLOW-010`, `FLOW-020` / ADR-0007, AIP-3, AIP-6 / `accepted` / `EXTERNAL_SOURCE_FACT`.

### DATA-002 — Program ID

- **Classification / Proposed authoritative source:** `public_on_chain` / future approved deployment registry verified against finalized deployment state.
- **Allowed systems / Prohibited systems:** Wallet, client, frontend, RPC, indexer, and documentation after approval / no system may invent a current value.
- **Public exposure / Persistence / Mutability:** Public / deployment history persists / current value unresolved and changes require later governance.
- **Correlation risk / Validation requirement:** Links all program activity / verify against approved network and finalized deployment evidence.
- **Logging rule / Telemetry rule / Fixture rule:** Public technical identifier may be logged / technical metrics only / synthetic or explicitly designated educational value later.
- **Retention/deletion limitation:** Public deployment history cannot be erased.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-012`, `FACT-031`, `FACT-032` / `FLOW-009`, `FLOW-010`, `FLOW-012` / AIP-6/AIP-7 / `unresolved` / `UNKNOWN`.

### DATA-003 — Agreement address

- **Classification / Proposed authoritative source:** `public_on_chain` / finalized future Package Vault agreement state.
- **Allowed systems / Prohibited systems:** Chain transaction/state, wallet, RPC, indexer, read model, and frontend / private identity enrichment in public outputs.
- **Public exposure / Persistence / Mutability:** Public and relationship-linkable / chain history persists / address stable once later created.
- **Correlation risk / Validation requirement:** High participant, amount, and timing correlation / validate program ownership and later account rules.
- **Logging rule / Telemetry rule / Fixture rule:** Operational public-address logging only / aggregate without private context / synthetic addresses.
- **Retention/deletion limitation:** Public history is not deletable.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-015`, `FACT-017` / `FLOW-009`, `FLOW-010`, `FLOW-012`, `FLOW-017` / AIP-3/AIP-4 / `proposed` / `PROPOSED_ARCHITECTURE`.

### DATA-004 — Claim address

- **Classification / Proposed authoritative source:** `public_on_chain` / finalized future Package Vault claim state.
- **Allowed systems / Prohibited systems:** Chain, wallet, RPC, indexer, read model, and frontend / private service content or identity association in public diagnostics.
- **Public exposure / Persistence / Mutability:** Public and linkable to agreement activity / chain history persists / address stable once later created.
- **Correlation risk / Validation requirement:** High relationship and timing correlation / validate program ownership and later agreement linkage.
- **Logging rule / Telemetry rule / Fixture rule:** Log only as public technical context / no private enrichment / synthetic addresses.
- **Retention/deletion limitation:** Public chain association cannot be erased.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-016` / `FLOW-009`, `FLOW-010`, `FLOW-012`, `FLOW-017` / AIP-3/AIP-4 / `proposed` / `PROPOSED_ARCHITECTURE`.

### DATA-005 — Mint

- **Classification / Proposed authoritative source:** `public_on_chain` / finalized Package Vault mint binding and finalized SPL Token state for token semantics.
- **Allowed systems / Prohibited systems:** Chain, wallet, RPC, indexer, read model, and frontend / no private source authority over mint policy.
- **Public exposure / Persistence / Mutability:** Public / history persists / agreement binding mutability unresolved.
- **Correlation risk / Validation requirement:** Links token activity / later validate mint and token-program policy.
- **Logging rule / Telemetry rule / Fixture rule:** Public technical value may be logged / aggregate by synthetic prototype context only / valueless synthetic test mint later.
- **Retention/deletion limitation:** Public activity cannot be deleted.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-017`, `FACT-018`, `FACT-019` / `FLOW-010`, `FLOW-011`, `FLOW-017` / AIP-4 / `accepted` / `ACCEPTED_REQUIREMENT`.

### DATA-006 — Unit price

- **Classification / Proposed authoritative source:** `public_on_chain` / finalized future Package Vault agreement state.
- **Allowed systems / Prohibited systems:** Chain, wallet preview, RPC, indexer, read model, and frontend / private source or frontend may not redefine it for settlement.
- **Public exposure / Persistence / Mutability:** Public amount / history persists / later financial mutability rules unresolved.
- **Correlation risk / Validation requirement:** Repeated amount may correlate service activity / validate exact integer value under later accounting rules.
- **Logging rule / Telemetry rule / Fixture rule:** Log only when necessary for signing or reconciliation / avoid activity profiling / synthetic amounts only.
- **Retention/deletion limitation:** Public amount history cannot be deleted.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-019`, `FACT-022`, `FACT-023` / `FLOW-009`, `FLOW-010`, `FLOW-017` / AIP-4 / `accepted` / `ACCEPTED_REQUIREMENT`.

### DATA-007 — Total units

- **Classification / Proposed authoritative source:** `public_on_chain` / finalized future Package Vault agreement state.
- **Allowed systems / Prohibited systems:** Chain and derived public views / private service detail or frontend override.
- **Public exposure / Persistence / Mutability:** Public quantity / persists / later mutability unresolved.
- **Correlation risk / Validation requirement:** Quantity can fingerprint agreement patterns / validate against later accepted bounds.
- **Logging rule / Telemetry rule / Fixture rule:** Public technical logging only / aggregate cautiously / synthetic values.
- **Retention/deletion limitation:** Public history persists.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-019`, `FACT-020`, `FACT-023` / `FLOW-010`, `FLOW-012`, `FLOW-017` / AIP-3/AIP-4 / `accepted` / `ACCEPTED_REQUIREMENT`.

### DATA-008 — Released units

- **Classification / Proposed authoritative source:** `public_on_chain` / finalized future Package Vault state.
- **Allowed systems / Prohibited systems:** Chain, RPC, indexer, read model, and frontend / source platform and derived systems may not redefine it.
- **Public exposure / Persistence / Mutability:** Public cumulative activity / persists / changes only under later accepted transitions.
- **Correlation risk / Validation requirement:** Reveals settlement cadence / reconcile to finalized state and amount effects.
- **Logging rule / Telemetry rule / Fixture rule:** Use only sanitized public context / avoid cross-source enrichment / synthetic sequences.
- **Retention/deletion limitation:** Chain history cannot be deleted.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-020`, `FACT-022`, `FACT-023` / `FLOW-010`, `FLOW-012`, `FLOW-017` / AIP-3/AIP-4 / `proposed` / `PROPOSED_ARCHITECTURE`.

### DATA-009 — Reserved units

- **Classification / Proposed authoritative source:** `public_on_chain` / finalized future Package Vault state.
- **Allowed systems / Prohibited systems:** Chain and derived public views / adapter, source, or application database as authority.
- **Public exposure / Persistence / Mutability:** Public claim activity / history persists / later transition rules unresolved.
- **Correlation risk / Validation requirement:** Signals active service claim cadence / validate against finalized agreement and claim state.
- **Logging rule / Telemetry rule / Fixture rule:** Sanitized public logging only / no private source correlation / synthetic values.
- **Retention/deletion limitation:** Public history persists.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-020`, `FACT-021`, `FACT-023` / `FLOW-010`, `FLOW-012`, `FLOW-017` / AIP-3/AIP-4 / `proposed` / `PROPOSED_ARCHITECTURE`.

### DATA-010 — Confirmation mode

- **Classification / Proposed authoritative source:** `public_on_chain` / finalized future Package Vault agreement state.
- **Allowed systems / Prohibited systems:** Chain, signing preview, RPC, indexer, read model, and frontend / private source may not alter settlement mode.
- **Public exposure / Persistence / Mutability:** Public policy metadata / history persists / exact mutability unresolved.
- **Correlation risk / Validation requirement:** Can classify participant behavior / validate against later accepted state policy.
- **Logging rule / Telemetry rule / Fixture rule:** Technical category only / aggregate without identities / synthetic mode values after AIP-3.
- **Retention/deletion limitation:** Public metadata cannot be erased.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-015`, `FACT-016` / `FLOW-009`, `FLOW-010`, `FLOW-017` / AIP-3 / `accepted` / `ACCEPTED_REQUIREMENT`.

### DATA-011 — Public deadlines

- **Classification / Proposed authoritative source:** `public_on_chain` / finalized future Package Vault state.
- **Allowed systems / Prohibited systems:** Chain, wallet preview, RPC, indexer, read model, and frontend / private exact service timestamps or frontend-defined deadlines.
- **Public exposure / Persistence / Mutability:** Public timing metadata / history persists / exact rules unresolved.
- **Correlation risk / Validation requirement:** High timing correlation / later validate clock use and inequalities without defining them here.
- **Logging rule / Telemetry rule / Fixture rule:** Public technical value only / avoid linking to private events / synthetic timestamps unrelated to real service activity.
- **Retention/deletion limitation:** Public time history cannot be deleted.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-015`, `FACT-016` / `FLOW-009`, `FLOW-010`, `FLOW-012` / AIP-3 / `proposed` / `ACCEPTED_REQUIREMENT`.

### DATA-012 — Public agreement state

- **Classification / Proposed authoritative source:** `public_on_chain` / finalized future Package Vault agreement state.
- **Allowed systems / Prohibited systems:** Chain and derived public views / no frontend, indexer, RPC, or source override.
- **Public exposure / Persistence / Mutability:** Public lifecycle metadata / history persists / exact values and transitions unresolved.
- **Correlation risk / Validation requirement:** Reveals lifecycle and activity / reconcile to finalized program state.
- **Logging rule / Telemetry rule / Fixture rule:** Sanitized public state only / qualified by freshness / synthetic later-defined values.
- **Retention/deletion limitation:** Public history persists.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-015`, `FACT-027`, `FACT-028` / `FLOW-012`, `FLOW-013`, `FLOW-015`, `FLOW-016`, `FLOW-017` / AIP-3 / `proposed` / `PROPOSED_ARCHITECTURE`.

### DATA-013 — Public claim state

- **Classification / Proposed authoritative source:** `public_on_chain` / finalized future Package Vault claim state.
- **Allowed systems / Prohibited systems:** Chain and derived public views / no adapter, source, frontend, indexer, or RPC override.
- **Public exposure / Persistence / Mutability:** Public lifecycle metadata / history persists / exact values and transitions unresolved.
- **Correlation risk / Validation requirement:** Reveals dispute or claim cadence / reconcile to finalized program state.
- **Logging rule / Telemetry rule / Fixture rule:** Sanitized public state only / freshness required / synthetic later-defined values.
- **Retention/deletion limitation:** Public history persists.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-016`, `FACT-021`, `FACT-027`, `FACT-028` / `FLOW-012`, `FLOW-013`, `FLOW-015`, `FLOW-016`, `FLOW-017` / AIP-3 / `proposed` / `PROPOSED_ARCHITECTURE`.

### DATA-014 — Terms commitment

- **Classification / Proposed authoritative source:** `commitment_only` / later-defined commitment artifact; private terms remain authoritative in the source or terms store.
- **Allowed systems / Prohibited systems:** A later approved public settlement field and authorized private verification / plaintext terms, nonce, or private identifiers on-chain.
- **Public exposure / Persistence / Mutability:** Commitment may be public and equality-linkable / persists / mutability and versioning unresolved.
- **Correlation risk / Validation requirement:** Equality and dictionary attacks on low-entropy inputs / validate only under a later canonical commitment contract.
- **Logging rule / Telemetry rule / Fixture rule:** Commitment may be technical public context; nonce and inputs never logged / no private enrichment / synthetic terms and nonce only.
- **Retention/deletion limitation:** Deleting private terms or nonce cannot delete a public commitment and may prevent verification.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-005` / `FLOW-001`, `FLOW-008`, `FLOW-009`, `FLOW-010` / AIP-5 / `unresolved` / `ACCEPTED_REQUIREMENT`.

### DATA-015 — Delivery or evidence commitment

- **Classification / Proposed authoritative source:** `commitment_only` / later-defined commitment artifact; private delivery/evidence source remains authoritative for content.
- **Allowed systems / Prohibited systems:** Later approved public field and authorized private verifier / raw evidence, narrative, source ID, or nonce on-chain.
- **Public exposure / Persistence / Mutability:** Commitment may be public and linkable / persists / exact lifecycle unresolved.
- **Correlation risk / Validation requirement:** Equality, timing, and low-entropy guessing / later canonicalization and nonce policy required.
- **Logging rule / Telemetry rule / Fixture rule:** Public commitment only; inputs and nonce never logged / no private enrichment / synthetic evidence only.
- **Retention/deletion limitation:** Public commitment persists; nonce loss can make verification impossible.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-007`, `FACT-030` / `FLOW-003`, `FLOW-005`, `FLOW-006`, `FLOW-007` / AIP-5 / `unresolved` / `ACCEPTED_REQUIREMENT`.

### DATA-016 — Transaction signature

- **Classification / Proposed authoritative source:** `public_on_chain` / finalized transaction history for landed transactions; signed artifact before landing.
- **Allowed systems / Prohibited systems:** Wallet, RPC, indexer, read model, frontend, and public diagnostics / no private identity assertion from the signature.
- **Public exposure / Persistence / Mutability:** Public identifier and activity link / persists / immutable for the signed transaction.
- **Correlation risk / Validation requirement:** High participant, amount, program, and timing linkability / validate network and qualified status.
- **Logging rule / Telemetry rule / Fixture rule:** May be logged as public technical context / avoid person-linked analytics / synthetic or local educational signatures only.
- **Retention/deletion limitation:** Public transaction history cannot be deleted.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-013`, `FACT-014`, `FACT-022`, `FACT-025`, `FACT-026` / `FLOW-009`, `FLOW-010`, `FLOW-012`, `FLOW-013`, `FLOW-017` / later ADR-0016/AIP-6 / `accepted` / `EXTERNAL_SOURCE_FACT`.

### DATA-017 — Slot

- **Classification / Proposed authoritative source:** `public_on_chain` / Solana consensus context.
- **Allowed systems / Prohibited systems:** RPC, indexer, read model, reconciliation, and public status / no use as private service timestamp authority.
- **Public exposure / Persistence / Mutability:** Public observation context / historical contexts persist / fixed for an observation.
- **Correlation risk / Validation requirement:** Timing and sequence correlation / always pair with cluster and commitment.
- **Logging rule / Telemetry rule / Fixture rule:** Public technical logging permitted / no private event correlation / synthetic or local observation context.
- **Retention/deletion limitation:** Public chain timing remains accessible.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-018`, `FACT-025`, `FACT-026`, `FACT-027`, `FACT-028` / `FLOW-012`, `FLOW-013`, `FLOW-014`, `FLOW-017` / later ADR-0016/AIP-6 / `accepted` / `EXTERNAL_SOURCE_FACT`.

### DATA-018 — Commitment level

- **Classification / Proposed authoritative source:** `public_derived` / Solana consensus semantics observed through a named RPC response.
- **Allowed systems / Prohibited systems:** RPC, indexer, read model, reconciliation, and frontend / no provider may redefine consensus meaning.
- **Public exposure / Persistence / Mutability:** Public status context / observations retained as needed / may advance or roll back before finalized.
- **Correlation risk / Validation requirement:** Low alone, higher with transaction timing / always qualify status and cluster.
- **Logging rule / Telemetry rule / Fixture rule:** Technical category allowed / aggregate without private activity / synthetic status sequences.
- **Retention/deletion limitation:** Derived observations may be deleted; authoritative chain history remains.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-014`, `FACT-018`, `FACT-025`, `FACT-027`, `FACT-028` / `FLOW-012`, `FLOW-013`, `FLOW-017` / later ADR-0016 / `accepted` / `EXTERNAL_SOURCE_FACT`.

### DATA-019 — Service description

- **Classification / Proposed authoritative source:** `private_off_chain` / private source platform or private terms store.
- **Allowed systems / Prohibited systems:** Authorized private source/evidence surfaces / chain, public payloads, repository fixtures, logs, and telemetry.
- **Public exposure / Persistence / Mutability:** None by default / private retention / mutable under private-source rules.
- **Correlation risk / Validation requirement:** Direct disclosure and re-identification / enforce minimization at adapter boundary.
- **Logging rule / Telemetry rule / Fixture rule:** Never log / never emit / synthetic generic text only if a private demo needs it.
- **Retention/deletion limitation:** Private policy applies; any derived public metadata cannot be erased from chain.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-004`, `FACT-006` / `FLOW-001`, `FLOW-002`, `FLOW-003`, `FLOW-005` / AIP-5 / `accepted` / `ACCEPTED_REQUIREMENT`.

### DATA-020 — Human identity

- **Classification / Proposed authoritative source:** `private_off_chain` / authorized private identity or source system.
- **Allowed systems / Prohibited systems:** Purpose-limited private systems / chain, public BumpBox surfaces, repository fixtures, logs, and telemetry.
- **Public exposure / Persistence / Mutability:** None intended / private retention / mutable under identity-source rules.
- **Correlation risk / Validation requirement:** Direct re-identification / never infer from a wallet address.
- **Logging rule / Telemetry rule / Fixture rule:** Never log or meter / no identity enrichment / fictional synthetic personas only if needed.
- **Retention/deletion limitation:** Private deletion rights may apply; wallet history remains separately public.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-029` / `FLOW-001`, `FLOW-002`, `FLOW-003`, `FLOW-005` / AIP-5/AIP-7 / `accepted` / `ACCEPTED_REQUIREMENT`.

### DATA-021 — Client name

- **Classification / Proposed authoritative source:** `private_off_chain` / authorized private identity/source system.
- **Allowed systems / Prohibited systems:** Purpose-limited private source and evidence views / chain, public payloads, repository fixtures, logs, and telemetry.
- **Public exposure / Persistence / Mutability:** None intended / private retention / mutable under source policy.
- **Correlation risk / Validation requirement:** Direct wallet-to-person linkage / exclude from adapter output.
- **Logging rule / Telemetry rule / Fixture rule:** Never log or meter / no public analytics / fictional synthetic name only.
- **Retention/deletion limitation:** Private policy applies; public wallet history persists independently.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-029` / `FLOW-001`, `FLOW-005` / AIP-5 / `accepted` / `ACCEPTED_REQUIREMENT`.

### DATA-022 — Provider name

- **Classification / Proposed authoritative source:** `private_off_chain` / authorized private identity/source system.
- **Allowed systems / Prohibited systems:** Purpose-limited private source and evidence views / chain, public payloads, repository fixtures, logs, and telemetry.
- **Public exposure / Persistence / Mutability:** None intended / private retention / mutable under source policy.
- **Correlation risk / Validation requirement:** Direct wallet-to-person linkage / exclude from adapter output.
- **Logging rule / Telemetry rule / Fixture rule:** Never log or meter / no public analytics / fictional synthetic name only.
- **Retention/deletion limitation:** Private policy applies; public wallet history persists independently.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-029` / `FLOW-001`, `FLOW-005` / AIP-5 / `accepted` / `ACCEPTED_REQUIREMENT`.

### DATA-023 — Email

- **Classification / Proposed authoritative source:** `prohibited` / a private source only if independently required; no BumpBox authority.
- **Allowed systems / Prohibited systems:** Separately governed private source only / BumpBox public payloads, repository fixtures, logs, telemetry, adapters, chain, indexer, and read model.
- **Public exposure / Persistence / Mutability:** Prohibited / private-source policy only / mutable privately.
- **Correlation risk / Validation requirement:** Direct identification / reject at adapter and public-boundary validation.
- **Logging rule / Telemetry rule / Fixture rule:** Never log / never emit / never use a real value; synthetic invalid examples only for negative privacy tests.
- **Retention/deletion limitation:** Private-source policy applies; BumpBox must not retain it.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-029` / `FLOW-005`, `FLOW-006`, `FLOW-018` / AIP-5 / `accepted` / `ACCEPTED_REQUIREMENT`.

### DATA-024 — Phone number

- **Classification / Proposed authoritative source:** `prohibited` / a private source only if independently required; no BumpBox authority.
- **Allowed systems / Prohibited systems:** Separately governed private source only / BumpBox public payloads, repository fixtures, logs, telemetry, adapters, chain, indexer, and read model.
- **Public exposure / Persistence / Mutability:** Prohibited / private-source policy only / mutable privately.
- **Correlation risk / Validation requirement:** Direct identification / reject at adapter and public-boundary validation.
- **Logging rule / Telemetry rule / Fixture rule:** Never log / never emit / synthetic invalid examples only for negative privacy tests.
- **Retention/deletion limitation:** BumpBox must not retain it.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-029` / `FLOW-005`, `FLOW-006`, `FLOW-018` / AIP-5 / `accepted` / `ACCEPTED_REQUIREMENT`.

### DATA-025 — Health, fitness, nutrition, readiness, injury, medical, or biometric data

- **Classification / Proposed authoritative source:** `prohibited` / a private source only if independently required; no BumpBox authority.
- **Allowed systems / Prohibited systems:** Separately governed private source only / all BumpBox payloads, adapters, chain, repository content, logs, telemetry, indexers, and read models.
- **Public exposure / Persistence / Mutability:** Prohibited / private-source policy only / private rules only.
- **Correlation risk / Validation requirement:** Severe sensitive-data harm / reject without logging the value.
- **Logging rule / Telemetry rule / Fixture rule:** Never log / never emit / synthetic invalid category markers only, never realistic records.
- **Retention/deletion limitation:** BumpBox must not retain it; private-source obligations remain separate.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-006`, `FACT-007`, `FACT-030` / `FLOW-005`, `FLOW-006`, `FLOW-018` / AIP-5 privacy threat model / `accepted` / `ACCEPTED_REQUIREMENT`.

### DATA-026 — Raw source-system ID

- **Classification / Proposed authoritative source:** `prohibited` / private source system only.
- **Allowed systems / Prohibited systems:** Private source internals / adapter output, BumpBox stores, public payloads, repository fixtures, logs, telemetry, chain, indexer, and read model.
- **Public exposure / Persistence / Mutability:** Prohibited / source-private retention / source-defined.
- **Correlation risk / Validation requirement:** Direct cross-system linkage and enumeration / reject at minimization boundary.
- **Logging rule / Telemetry rule / Fixture rule:** Never log / never emit / do not copy production-shaped values.
- **Retention/deletion limitation:** BumpBox must not retain it.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-006`, `FACT-007`, `FACT-008` / `FLOW-005`, `FLOW-006`, `FLOW-018` / AIP-5 / `accepted` / `ACCEPTED_REQUIREMENT`.

### DATA-027 — Raw UUID

- **Classification / Proposed authoritative source:** `prohibited` / private source system only.
- **Allowed systems / Prohibited systems:** Private source internals / adapter output, BumpBox stores, public payloads, repository fixtures, logs, telemetry, chain, indexer, and read model.
- **Public exposure / Persistence / Mutability:** Prohibited / source-private retention / source-defined.
- **Correlation risk / Validation requirement:** Equality, enumeration, and direct source correlation / reject at minimization boundary.
- **Logging rule / Telemetry rule / Fixture rule:** Never log / never emit / do not copy production values or realistic private-source values.
- **Retention/deletion limitation:** BumpBox must not retain it.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-006`, `FACT-007`, `FACT-008` / `FLOW-005`, `FLOW-006`, `FLOW-018` / AIP-5 / `accepted` / `ACCEPTED_REQUIREMENT`.

### DATA-028 — Opaque private source reference

- **Classification / Proposed authoritative source:** `opaque_reference` / future adapter contract or private mapping for the reference itself.
- **Allowed systems / Prohibited systems:** Purpose-limited adapter and private BumpBox mapping / public payload, chain, logs, telemetry, and human-readable semantics.
- **Public exposure / Persistence / Mutability:** Private by default / purpose-limited retention / supersession rules deferred.
- **Correlation risk / Validation requirement:** Equality or enumeration if poorly designed / later require non-semantic, non-enumerable, purpose-limited validation.
- **Logging rule / Telemetry rule / Fixture rule:** Never log the value / category counts only / synthetic non-production references.
- **Retention/deletion limitation:** Delete private mapping under later policy; any public derivative remains.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-004`, `FACT-009`, `FACT-011` / `FLOW-005`, `FLOW-006`, `FLOW-007`, `FLOW-019` / AIP-5 / `proposed` / `PROPOSED_ARCHITECTURE`.

### DATA-029 — Exact private service timestamp

- **Classification / Proposed authoritative source:** `private_off_chain` / private source platform.
- **Allowed systems / Prohibited systems:** Private source and purpose-limited adapter validation / chain, public payloads, logs, telemetry, repository fixtures, indexer, and read model.
- **Public exposure / Persistence / Mutability:** None intended / private-source retention / may be corrected through source revisions.
- **Correlation risk / Validation requirement:** Severe timing correlation to public transactions / strip before public intent.
- **Logging rule / Telemetry rule / Fixture rule:** Never log / never emit / synthetic times not derived from real activity.
- **Retention/deletion limitation:** Private policy applies; public transaction timing cannot be deleted.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-006`, `FACT-007` / `FLOW-002`, `FLOW-003`, `FLOW-005`, `FLOW-006` / AIP-5 / `accepted` / `ACCEPTED_REQUIREMENT`.

### DATA-030 — Coarse private time bucket

- **Classification / Proposed authoritative source:** `private_off_chain` / private source or future adapter record.
- **Allowed systems / Prohibited systems:** Purpose-limited private processing / public use until AIP-5 accepts a leakage analysis.
- **Public exposure / Persistence / Mutability:** Private; public use unresolved / purpose-limited / source revision may change it.
- **Correlation risk / Validation requirement:** Still permits timing correlation / later measure entropy and linkage before any public use.
- **Logging rule / Telemetry rule / Fixture rule:** Do not log exact value / aggregate only after review / synthetic buckets unrelated to real events.
- **Retention/deletion limitation:** Private retention; no promise to erase related public chain timing.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-007`, `FACT-009` / `FLOW-005`, `FLOW-006`, `FLOW-007` / AIP-5 / `unresolved` / `UNKNOWN`.

### DATA-031 — Evidence document

- **Classification / Proposed authoritative source:** `private_off_chain` / authorized private evidence store.
- **Allowed systems / Prohibited systems:** Authorized private parties and evidence store / chain, public payloads, repository fixtures, logs, telemetry, indexer, and read model.
- **Public exposure / Persistence / Mutability:** None intended / private retention / exact evidence lifecycle unresolved.
- **Correlation risk / Validation requirement:** Direct sensitive disclosure / validate access and minimize any later commitment input.
- **Logging rule / Telemetry rule / Fixture rule:** Never log / never emit / synthetic generic evidence only.
- **Retention/deletion limitation:** AIP-5 access and retention policy; a public commitment, if used, persists.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-030` / `FLOW-003`, `FLOW-005`, `FLOW-006` / AIP-5 / `proposed` / `PROPOSED_ARCHITECTURE`.

### DATA-032 — Dispute narrative

- **Classification / Proposed authoritative source:** `private_off_chain` / authorized private evidence store.
- **Allowed systems / Prohibited systems:** Authorized private dispute participants / chain, public payloads, repository fixtures, logs, telemetry, indexer, and read model.
- **Public exposure / Persistence / Mutability:** None intended / private retention / later dispute policy.
- **Correlation risk / Validation requirement:** Identity, service, and allegation disclosure / keep entirely off-chain.
- **Logging rule / Telemetry rule / Fixture rule:** Never log / never emit / synthetic non-sensitive placeholder only.
- **Retention/deletion limitation:** Later private retention rules; no public narrative.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-030` / `FLOW-003`, `FLOW-005`, `FLOW-006` / AIP-5 / `proposed` / `ACCEPTED_REQUIREMENT`.

### DATA-033 — Terms document

- **Classification / Proposed authoritative source:** `private_off_chain` / private source platform or terms store.
- **Allowed systems / Prohibited systems:** Authorized private parties and terms store / chain, public payloads, repository fixtures, logs, telemetry, indexer, and read model.
- **Public exposure / Persistence / Mutability:** None intended / private retention / source revision rules.
- **Correlation risk / Validation requirement:** Service and identity disclosure / exclude from public boundary.
- **Logging rule / Telemetry rule / Fixture rule:** Never log / never emit / synthetic generic terms only.
- **Retention/deletion limitation:** Private policy applies; a later public commitment persists independently.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-004`, `FACT-005` / `FLOW-001`, `FLOW-005`, `FLOW-006` / AIP-5 / `accepted` / `ACCEPTED_REQUIREMENT`.

### DATA-034 — Commitment nonce

- **Classification / Proposed authoritative source:** `secret` / future authorized private commitment process.
- **Allowed systems / Prohibited systems:** Authorized private commitment creation and verification only / chain plaintext, public payloads, repository, logs, telemetry, fixtures, indexer, and read model.
- **Public exposure / Persistence / Mutability:** None / retained only as needed for later verification / generation and rotation unresolved.
- **Correlation risk / Validation requirement:** Disclosure may assist guessing or equality analysis; loss may prevent verification / later entropy, custody, and binding checks.
- **Logging rule / Telemetry rule / Fixture rule:** Never log / never emit / synthetic non-secret placeholder only for negative tests; no production-like nonce.
- **Retention/deletion limitation:** Loss can make verification impossible; deletion cannot erase public commitment.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-005`, `FACT-030` / `FLOW-001`, `FLOW-003`, `FLOW-006` / AIP-5 / `unresolved` / `UNKNOWN`.

### DATA-035 — Idempotency key

- **Classification / Proposed authoritative source:** `private_off_chain` / future adapter-contract state for the key record.
- **Allowed systems / Prohibited systems:** Adapter and purpose-limited BumpBox processing / chain, public payloads, repository fixtures, logs, telemetry, indexer, and financial authority.
- **Public exposure / Persistence / Mutability:** None / later replay-window retention / algorithm unresolved.
- **Correlation risk / Validation requirement:** Cross-event linkage and replay disclosure / later scoped, non-semantic validation.
- **Logging rule / Telemetry rule / Fixture rule:** Never log value / count outcomes only / synthetic invalid values for negative tests.
- **Retention/deletion limitation:** Later AIP-5 policy; deletion cannot alter settlement.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-010`, `FACT-011` / `FLOW-005`, `FLOW-006`, `FLOW-007` / AIP-5 / `unresolved` / `UNKNOWN`.

### DATA-036 — Adapter revision

- **Classification / Proposed authoritative source:** `opaque_reference` / future adapter release or contract registry.
- **Allowed systems / Prohibited systems:** Adapter, BumpBox, reconciliation, and sanitized diagnostics / private semantics or secrets embedded in value.
- **Public exposure / Persistence / Mutability:** Private or sanitized technical identifier / version history retained / append through revisions.
- **Correlation risk / Validation requirement:** Low if non-semantic; may fingerprint deployments / validate against supported revisions.
- **Logging rule / Telemetry rule / Fixture rule:** Sanitized schema/version identifier permitted / aggregate compatibility only / synthetic revision identifiers.
- **Retention/deletion limitation:** Compatibility history may need retention; no private content.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-009`, `FACT-011` / `FLOW-005`, `FLOW-006`, `FLOW-007` / AIP-5/AIP-6 / `unresolved` / `UNKNOWN`.

### DATA-037 — Source-event revision

- **Classification / Proposed authoritative source:** `opaque_reference` / private source revision history.
- **Allowed systems / Prohibited systems:** Private source, adapter, and purpose-limited BumpBox provenance / chain, public logs, telemetry, and semantic identifiers.
- **Public exposure / Persistence / Mutability:** Private / source and reconciliation retention / new revisions supersede without erasing provenance.
- **Correlation risk / Validation requirement:** Equality and source linkage / later ordering and scope validation.
- **Logging rule / Telemetry rule / Fixture rule:** Never log raw value / aggregate revision outcomes only / synthetic revision tokens.
- **Retention/deletion limitation:** Later source/adapter policy; removal must not rewrite settlement.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-007`, `FACT-008`, `FACT-009` / `FLOW-004`, `FLOW-005`, `FLOW-006`, `FLOW-007` / AIP-5 / `proposed` / `PROPOSED_ARCHITECTURE`.

### DATA-038 — Chain receipt

- **Classification / Proposed authoritative source:** `public_derived` / BumpBox or wallet record of public submission and observation context.
- **Allowed systems / Prohibited systems:** Wallet, frontend, RPC, indexer, read model, and reconciliation / no claim that receipt equals success or settlement.
- **Public exposure / Persistence / Mutability:** Public-derived / operational retention / status may advance with observations.
- **Correlation risk / Validation requirement:** Links wallet, program, timing, and transaction / always qualify status and source.
- **Logging rule / Telemetry rule / Fixture rule:** Public technical context permitted / no private enrichment / synthetic local receipts.
- **Retention/deletion limitation:** Derived record may be removed; public transaction history may persist.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-014`, `FACT-025` / `FLOW-010`, `FLOW-012`, `FLOW-013`, `FLOW-017` / later ADR-0016/AIP-6 / `proposed` / `EXTERNAL_SOURCE_FACT`.

### DATA-039 — RPC credential

- **Classification / Proposed authoritative source:** `secret` / future authorized secrets manager.
- **Allowed systems / Prohibited systems:** Only the runtime component needing it / repository, chain, browser output, logs, telemetry, fixtures, read model, and public diagnostics.
- **Public exposure / Persistence / Mutability:** None / shortest operational retention / rotatable.
- **Correlation risk / Validation requirement:** Credential abuse and activity profiling / later secret handling and rotation controls.
- **Logging rule / Telemetry rule / Fixture rule:** Never log / never emit / fake non-secret sentinel only.
- **Retention/deletion limitation:** Revoke and delete under later operations policy; leaked public copies cannot be recalled.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-014`, `FACT-025` / `FLOW-012`, `FLOW-013`, `FLOW-014` / AIP-6/AIP-7 / `unresolved` / `UNKNOWN`.

### DATA-040 — Webhook secret

- **Classification / Proposed authoritative source:** `secret` / future authorized secrets manager.
- **Allowed systems / Prohibited systems:** Future verified endpoint and sender only / repository, chain, logs, telemetry, fixtures, frontend, and read model.
- **Public exposure / Persistence / Mutability:** None / shortest operational retention / rotatable.
- **Correlation risk / Validation requirement:** Forgery and event injection / later authentication and rotation controls.
- **Logging rule / Telemetry rule / Fixture rule:** Never log / never emit / fake non-secret sentinel only.
- **Retention/deletion limitation:** Revoke and delete under later operations policy.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-009`, `FACT-027` / `FLOW-005`, `FLOW-013`, `FLOW-014` / AIP-5/AIP-6/AIP-7 / `unresolved` / `UNKNOWN`.

### DATA-041 — Wallet secret

- **Classification / Proposed authoritative source:** `secret` / user-controlled wallet or separately governed custody system; never BumpBox.
- **Allowed systems / Prohibited systems:** Wallet only / BumpBox repository, frontend storage, backend, chain, logs, telemetry, fixtures, and operators.
- **Public exposure / Persistence / Mutability:** None / wallet policy / rotation or recovery outside this phase.
- **Correlation risk / Validation requirement:** Total signing compromise / BumpBox never requests or handles it.
- **Logging rule / Telemetry rule / Fixture rule:** Never log / never emit / never create real key material; use non-secret placeholders only.
- **Retention/deletion limitation:** Wallet-specific; repository must contain none.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-013`, `FACT-031` / `FLOW-009`, `FLOW-010` / ADR-0007/AIP-6 / `accepted` / `ACCEPTED_REQUIREMENT`.

### DATA-042 — Upgrade key material

- **Classification / Proposed authoritative source:** `secret` / future approved custody system, if an upgrade authority is retained.
- **Allowed systems / Prohibited systems:** Future approved custody boundary only / repository, application systems, chain plaintext, logs, telemetry, fixtures, and ordinary operators.
- **Public exposure / Persistence / Mutability:** None; public address is separate / future governance retention / rotation unresolved.
- **Correlation risk / Validation requirement:** Program-replacement compromise / later custody, quorum, and revocation controls.
- **Logging rule / Telemetry rule / Fixture rule:** Never log / never emit / never generate or store real key material here.
- **Retention/deletion limitation:** Future governance; public authority-address history persists.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-034` / `FLOW-021` / AIP-4/AIP-6/AIP-7 / `unresolved` / `UNKNOWN`.

### DATA-043 — Read-model status

- **Classification / Proposed authoritative source:** `public_derived` / read model for its own stored projection status.
- **Allowed systems / Prohibited systems:** Indexer, read model, frontend, and sanitized operations / no financial authority or private enrichment.
- **Public exposure / Persistence / Mutability:** Public-derived / rebuildable / changes with projection and freshness.
- **Correlation risk / Validation requirement:** Can amplify public activity / require source slot, commitment, freshness, and reconciliation state.
- **Logging rule / Telemetry rule / Fixture rule:** Sanitized public status only / coarse operational metrics / synthetic projections.
- **Retention/deletion limitation:** May be deleted and rebuilt; authoritative public history persists.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-027`, `FACT-037`, `FACT-038` / `FLOW-015`, `FLOW-016`, `FLOW-017` / AIP-5/AIP-6 / `proposed` / `PROPOSED_ARCHITECTURE`.

### DATA-044 — Sanitized reconciliation alert

- **Classification / Proposed authoritative source:** `public_derived` / reconciliation service for its own sanitized comparison result.
- **Allowed systems / Prohibited systems:** Reconciliation, read model, frontend, and sanitized operations / private diagnostic detail, prohibited fields, or secrets in public alert.
- **Public exposure / Persistence / Mutability:** Sanitized alert may be public / operational retention / superseded by later comparisons.
- **Correlation risk / Validation requirement:** May amplify public metadata / include only necessary public technical context and provenance.
- **Logging rule / Telemetry rule / Fixture rule:** Sanitized category and public references only / coarse metrics / synthetic discrepancies.
- **Retention/deletion limitation:** Public alert may persist; private diagnostics follow separate private policy.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-024`, `FACT-028`, `FACT-037`, `FACT-038` / `FLOW-017`, `FLOW-018` / AIP-5/AIP-7 / `proposed` / `PROPOSED_ARCHITECTURE`.

### DATA-045 — Program version

- **Classification / Proposed authoritative source:** `public_derived` / future approved release/deployment registry verified against finalized deployment evidence.
- **Allowed systems / Prohibited systems:** Clients, indexer, read model, frontend, and operational registry / no speculative decoder or invented current version.
- **Public exposure / Persistence / Mutability:** Public technical metadata / release history retained / advances through later governance.
- **Correlation risk / Validation requirement:** Low privacy risk; high compatibility risk / fail closed on unsupported version.
- **Logging rule / Telemetry rule / Fixture rule:** Technical identifier permitted / compatibility metrics only / synthetic versions.
- **Retention/deletion limitation:** Migration history retained.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-033` / `FLOW-013`, `FLOW-014`, `FLOW-017`, `FLOW-021` / AIP-4/AIP-6 / `unresolved` / `UNKNOWN`.

### DATA-046 — Upgrade-authority address

- **Classification / Proposed authoritative source:** `public_on_chain` / finalized applicable loader or program-data state.
- **Allowed systems / Prohibited systems:** RPC, indexer, governance view, deployment registry, and frontend assurance display / no inference of beneficial controller from address alone.
- **Public exposure / Persistence / Mutability:** Public critical authority / history may persist / rotation or revocation later governed.
- **Correlation risk / Validation requirement:** Links governance actions / verify at finalized state and distinguish address from real-world custody.
- **Logging rule / Telemetry rule / Fixture rule:** Public technical value permitted / change alerts without secret context / synthetic addresses.
- **Retention/deletion limitation:** Public authority history cannot be erased.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-034` / `FLOW-012`, `FLOW-013`, `FLOW-021` / AIP-4/AIP-6/AIP-7 / `proposed` / `EXTERNAL_SOURCE_FACT`.

### DATA-047 — Protocol-administrator address

- **Classification / Proposed authoritative source:** `public_on_chain` / future finalized Package Vault configuration.
- **Allowed systems / Prohibited systems:** Future chain state, signing preview, RPC, indexer, read model, and governance view / no invented value or implied upgrade authority.
- **Public exposure / Persistence / Mutability:** Public critical role / history persists / rotation unresolved.
- **Correlation risk / Validation requirement:** Links governance actions and availability risk / later validate separation and rotation.
- **Logging rule / Telemetry rule / Fixture rule:** Public technical value permitted / sanitized role-change metrics / synthetic addresses.
- **Retention/deletion limitation:** Public history persists.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-035` / `FLOW-009`, `FLOW-010`, `FLOW-012` / ADR-0007/AIP-3/AIP-4 / `unresolved` / `UNKNOWN`.

### DATA-048 — Resolver address

- **Classification / Proposed authoritative source:** `public_on_chain` / future finalized Package Vault agreement state.
- **Allowed systems / Prohibited systems:** Chain, signing preview, RPC, indexer, read model, and frontend / no identity or neutrality claim from address.
- **Public exposure / Persistence / Mutability:** Public relationship metadata / history persists / exact mutability unresolved.
- **Correlation risk / Validation requirement:** Links disputes and relationships / later validate address separation and agreement binding.
- **Logging rule / Telemetry rule / Fixture rule:** Public technical value permitted / no private dispute enrichment / synthetic addresses.
- **Retention/deletion limitation:** Public role history cannot be erased.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-036` / `FLOW-009`, `FLOW-010`, `FLOW-012` / ADR-0007/AIP-3 / `unresolved` / `UNKNOWN`.

### DATA-049 — Public license identifier

- **Classification / Proposed authoritative source:** `public_derived` / root `LICENSE` for realized text and ADR-0023 for decision history.
- **Allowed systems / Prohibited systems:** Repository, documentation, package metadata if later authorized, and public presentation / no claim of legal review or third-party coverage beyond applicable terms.
- **Public exposure / Persistence / Mutability:** Public / repository and distribution history retained / changes require owner-authorized decision and artifact update.
- **Correlation risk / Validation requirement:** No material privacy risk / verify identifier against root artifact and ADR.
- **Logging rule / Telemetry rule / Fixture rule:** Public identifier permitted / no special telemetry need / synthetic fixture use `not_applicable`.
- **Retention/deletion limitation:** License and history retained as legal provenance.
- **Related `FACT-*` IDs / Related `FLOW-*` IDs / Later owning specification / Current status / Evidence classification:** `FACT-003` / `not_applicable` / root `LICENSE` and ADR-0023 / `accepted` / `ACCEPTED_DECISION`.

## 5. Data-flow inventory

Every flow names an authoritative side and a durable-effect threshold. No flow
selects transport, queue, schema, cursor, event key, retry interval, backoff,
database, or vendor.

### FLOW-001 — Private agreement creation

- **Source / Destination / Trigger:** Authorized private participants / private source platform or terms store / private agreement is formed.
- **Payload category / Data classification / Synchronous/asynchronous:** Private agreement and terms / `private_off_chain` / private-source-defined, not prescribed here.
- **Authentication expectation / Authorization expectation / Authoritative side:** Private-source authentication / authorized participants / private source platform.
- **Replay/idempotency expectation / Ordering expectation:** Private source governs duplicates / source revision order.
- **Durable-effect threshold / Failure behavior / Retry/recovery owner:** Accepted private-source record; no chain effect / agreement remains uncreated or unavailable / private source operator.
- **Privacy risk / MVP/future status / Related `FACT-*` IDs / Related `DATA-*` IDs / Later owning specification:** Direct service and identity disclosure / synthetic MVP boundary, real source future / `FACT-004`, `FACT-005` / `DATA-014`, `DATA-019`, `DATA-020`, `DATA-021`, `DATA-022`, `DATA-033`, `DATA-034` / private-source contract and AIP-5.

### FLOW-002 — Private service-record creation

- **Source / Destination / Trigger:** Private service workflow / private source platform / service record is created.
- **Payload category / Data classification / Synchronous/asynchronous:** Private service record / `private_off_chain` / private-source-defined.
- **Authentication expectation / Authorization expectation / Authoritative side:** Private-source authentication / authorized workflow / private source platform.
- **Replay/idempotency expectation / Ordering expectation:** Source-controlled / source revision history.
- **Durable-effect threshold / Failure behavior / Retry/recovery owner:** Accepted source record / no record is fabricated / private source operator.
- **Privacy risk / MVP/future status / Related `FACT-*` IDs / Related `DATA-*` IDs / Later owning specification:** Service, identity, and timing disclosure / synthetic MVP boundary / `FACT-006` / `DATA-019`, `DATA-020`, `DATA-029` / private-source contract.

### FLOW-003 — Private delivery-event creation

- **Source / Destination / Trigger:** Private service workflow / private source platform / delivery is recorded.
- **Payload category / Data classification / Synchronous/asynchronous:** Delivery fact and optional private evidence / `private_off_chain` / private-source-defined.
- **Authentication expectation / Authorization expectation / Authoritative side:** Private-source authentication / authorized workflow / private source platform.
- **Replay/idempotency expectation / Ordering expectation:** Source-controlled / named revision sequence.
- **Durable-effect threshold / Failure behavior / Retry/recovery owner:** Accepted source event; no financial effect / delivery remains unrecorded or unknown / private source operator.
- **Privacy risk / MVP/future status / Related `FACT-*` IDs / Related `DATA-*` IDs / Later owning specification:** Timing, evidence, and service disclosure / synthetic MVP boundary / `FACT-007`, `FACT-030` / `DATA-015`, `DATA-025`, `DATA-029`, `DATA-031`, `DATA-032`, `DATA-034` / AIP-5.

### FLOW-004 — Source correction or revision

- **Source / Destination / Trigger:** Authorized source workflow / private source revision history / prior service fact is corrected.
- **Payload category / Data classification / Synchronous/asynchronous:** Private corrected fact and revision / `private_off_chain`, `opaque_reference` / asynchronous relative to settlement.
- **Authentication expectation / Authorization expectation / Authoritative side:** Private-source authentication / authorized correction / private source platform.
- **Replay/idempotency expectation / Ordering expectation:** Later contract prevents duplicate logical revision / source revision order preserved.
- **Durable-effect threshold / Failure behavior / Retry/recovery owner:** Accepted source revision only; no automatic chain rewrite / divergence remains visible / private source and future adapter operators.
- **Privacy risk / MVP/future status / Related `FACT-*` IDs / Related `DATA-*` IDs / Later owning specification:** Correction content and timing leakage / future real integration / `FACT-007`, `FACT-008` / `DATA-029`, `DATA-037` / AIP-5.

### FLOW-005 — Private source platform to adapter

- **Source / Destination / Trigger:** Private source platform / source adapter / eligible source event is emitted.
- **Payload category / Data classification / Synchronous/asynchronous:** Purpose-limited service event / `private_off_chain`, `opaque_reference` / MUST be asynchronous.
- **Authentication expectation / Authorization expectation / Authoritative side:** Future source-to-adapter authentication / authorized event scope / source platform for service fact; adapter only for receipt.
- **Replay/idempotency expectation / Ordering expectation:** Required but algorithm deferred / source revision context required.
- **Durable-effect threshold / Failure behavior / Retry/recovery owner:** No financial durable effect / quarantine, retry conceptually, or remain unavailable / future adapter operator.
- **Privacy risk / MVP/future status / Related `FACT-*` IDs / Related `DATA-*` IDs / Later owning specification:** Prohibited-field and source-identity leakage / synthetic MVP, real adapters future / `FACT-006`, `FACT-007`, `FACT-008`, `FACT-009` / `DATA-019` through `DATA-037` as applicable / AIP-5.

### FLOW-006 — Adapter validation and minimization

- **Source / Destination / Trigger:** Adapter ingress / adapter validated output / source event received.
- **Payload category / Data classification / Synchronous/asynchronous:** Validation result and minimized event / `opaque_reference`; prohibited values rejected / internal processing, technology deferred.
- **Authentication expectation / Authorization expectation / Authoritative side:** Authenticated source provenance / policy-limited adapter / adapter for its validation result, source for service truth.
- **Replay/idempotency expectation / Ordering expectation:** Required later / source and adapter revision context preserved.
- **Durable-effect threshold / Failure behavior / Retry/recovery owner:** Valid minimized output only; still no financial effect / reject or quarantine without logging prohibited values / adapter operator.
- **Privacy risk / MVP/future status / Related `FACT-*` IDs / Related `DATA-*` IDs / Later owning specification:** Boundary failure could expose all prohibited categories / synthetic MVP / `FACT-008`, `FACT-009`, `FACT-010` / `DATA-014`, `DATA-015`, `DATA-023` through `DATA-037` / AIP-5.

### FLOW-007 — Adapter to off-chain claim proposal

- **Source / Destination / Trigger:** Validated adapter output / BumpBox proposal boundary / eligible minimized event.
- **Payload category / Data classification / Synchronous/asynchronous:** Claim intent and provenance / `opaque_reference`, `private_off_chain` / asynchronous.
- **Authentication expectation / Authorization expectation / Authoritative side:** Adapter identity and provenance / later claim-submitter policy / BumpBox for proposal record; source for service fact.
- **Replay/idempotency expectation / Ordering expectation:** Required later / source revision checked before proposal.
- **Durable-effect threshold / Failure behavior / Retry/recovery owner:** Off-chain proposal only / reject, quarantine, or show stale; never release funds / BumpBox and adapter operators.
- **Privacy risk / MVP/future status / Related `FACT-*` IDs / Related `DATA-*` IDs / Later owning specification:** Reference and timing linkage / synthetic MVP / `FACT-009`, `FACT-010`, `FACT-011` / `DATA-028`, `DATA-030`, `DATA-035`, `DATA-036`, `DATA-037` / AIP-3/AIP-5.

### FLOW-008 — Off-chain claim proposal to signing intent

- **Source / Destination / Trigger:** BumpBox proposal record / transaction-intent coordinator / user selects a later-eligible action.
- **Payload category / Data classification / Synchronous/asynchronous:** Public transaction fields plus private proposal provenance / mixed `private_off_chain`, `public_on_chain`, and possible `commitment_only` / interactive.
- **Authentication expectation / Authorization expectation / Authoritative side:** Authenticated application session / later role policy / BumpBox intent record only; no settlement authority.
- **Replay/idempotency expectation / Ordering expectation:** Prevent stale proposal reuse under later rules / source and proposal revision context required.
- **Durable-effect threshold / Failure behavior / Retry/recovery owner:** Intent creation only / show stale or invalid intent / BumpBox coordinator.
- **Privacy risk / MVP/future status / Related `FACT-*` IDs / Related `DATA-*` IDs / Later owning specification:** Private-to-public boundary leakage / MVP / `FACT-011`, `FACT-012` / `DATA-001` through `DATA-015` as later applicable / AIP-3/AIP-5/AIP-6.

### FLOW-009 — Frontend or SDK to wallet

- **Source / Destination / Trigger:** Frontend/SDK/client / wallet / user requests review and signing.
- **Payload category / Data classification / Synchronous/asynchronous:** Transaction intent and signing preview / public transaction fields with private presentation context / interactive.
- **Authentication expectation / Authorization expectation / Authoritative side:** Wallet connection / required wallet keys and later roles / wallet for interaction and signature; intent remains non-financial.
- **Replay/idempotency expectation / Ordering expectation:** Signing request bound to current intent / preview before signature.
- **Durable-effect threshold / Failure behavior / Retry/recovery owner:** Signed bytes only; still no settlement / refuse or cancel on mismatch or unavailability / user, wallet, and frontend operators.
- **Privacy risk / MVP/future status / Related `FACT-*` IDs / Related `DATA-*` IDs / Later owning specification:** Hostile origin, misleading preview, wallet linkage / MVP / `FACT-012`, `FACT-013`, `FACT-031` / `DATA-001` through `DATA-018`, `DATA-041`, `DATA-047`, `DATA-048` as applicable / ADR-0007/AIP-3/AIP-6.

### FLOW-010 — Wallet to Solana

- **Source / Destination / Trigger:** Wallet or authorized submitter / Solana through RPC / signed transaction submitted.
- **Payload category / Data classification / Synchronous/asynchronous:** Signed transaction / `public_on_chain` after landing / submission request followed by asynchronous consensus.
- **Authentication expectation / Authorization expectation / Authoritative side:** Cryptographic signatures / later program and token-owner checks / signed artifact for key authorization; Solana and Package Vault for execution and settlement.
- **Replay/idempotency expectation / Ordering expectation:** Platform and later application handling required / transaction and chain ordering semantics apply without a selected algorithm.
- **Durable-effect threshold / Failure behavior / Retry/recovery owner:** Finalized relevant state plus explicit reconciliation / submitted, unknown, rolled back, or failed remains qualified / submitter and reconciler.
- **Privacy risk / MVP/future status / Related `FACT-*` IDs / Related `DATA-*` IDs / Later owning specification:** Public address, amount, timing, and relationship linkage / MVP / `FACT-013` through `FACT-025` / `DATA-001` through `DATA-018` as applicable / AIP-3/AIP-4/later ADR-0016.

### FLOW-011 — Package Vault to standard SPL Token Program

- **Source / Destination / Trigger:** Package Vault execution / standard SPL Token Program / later accepted financial transition.
- **Payload category / Data classification / Synchronous/asynchronous:** Public token operation / `public_on_chain` / transaction-atomic platform execution.
- **Authentication expectation / Authorization expectation / Authoritative side:** Solana runtime invocation and later valid authority / later Package Vault policy and token authority / Package Vault for settlement semantics; Token Program for raw token state.
- **Replay/idempotency expectation / Ordering expectation:** Enforced by later program design and platform transaction semantics / atomic instruction ordering.
- **Durable-effect threshold / Failure behavior / Retry/recovery owner:** Finalized Package Vault and token state plus reconciliation / whole transaction outcome observed; no partial application claim / later submitter and reconciler.
- **Privacy risk / MVP/future status / Related `FACT-*` IDs / Related `DATA-*` IDs / Later owning specification:** Public transfer and participant linkage / MVP / `FACT-017` through `FACT-024` / `DATA-001`, `DATA-003`, `DATA-004`, `DATA-005`, `DATA-006`, `DATA-016`, `DATA-017` / AIP-4.

### FLOW-012 — Solana state to RPC observation

- **Source / Destination / Trigger:** Solana consensus state / RPC provider / query, subscription, or status request.
- **Payload category / Data classification / Synchronous/asynchronous:** Public accounts, transactions, logs, slots, and commitment / `public_on_chain`, `public_derived` / query or asynchronous subscription.
- **Authentication expectation / Authorization expectation / Authoritative side:** Provider access where required / public read access / Solana for state; RPC for its response only.
- **Replay/idempotency expectation / Ordering expectation:** Queries repeatable; subscriptions incomplete / slot and commitment context required.
- **Durable-effect threshold / Failure behavior / Retry/recovery owner:** Observation only / stale, absent, or contradictory remains unknown / RPC and reconciliation operators.
- **Privacy risk / MVP/future status / Related `FACT-*` IDs / Related `DATA-*` IDs / Later owning specification:** Query-interest leakage and public metadata amplification / MVP / `FACT-014` through `FACT-028`, `FACT-032` through `FACT-036` / `DATA-001` through `DATA-018`, `DATA-038`, `DATA-045` through `DATA-048` / AIP-6/later ADR-0016.

### FLOW-013 — RPC observation to indexer

- **Source / Destination / Trigger:** RPC provider / indexer / polling, subscription, or recovery observation.
- **Payload category / Data classification / Synchronous/asynchronous:** Public state and status / `public_derived` / both patterns possible; technology deferred.
- **Authentication expectation / Authorization expectation / Authoritative side:** RPC access / indexer read permission / RPC for response; chain for underlying truth; indexer for projection.
- **Replay/idempotency expectation / Ordering expectation:** Restart-safe behavior required later / slot, commitment, and version context preserved.
- **Durable-effect threshold / Failure behavior / Retry/recovery owner:** No product durable effect until finalized reconciliation / stale or missing observations mark projection incomplete / indexer operator.
- **Privacy risk / MVP/future status / Related `FACT-*` IDs / Related `DATA-*` IDs / Later owning specification:** Indexer amplifies public data / MVP / `FACT-025`, `FACT-026`, `FACT-027`, `FACT-028`, `FACT-033` / `DATA-016`, `DATA-017`, `DATA-018`, `DATA-038`, `DATA-043`, `DATA-045` / AIP-5/AIP-6.

### FLOW-014 — Program event or log to indexer

- **Source / Destination / Trigger:** Finalized transaction/log history via observation / indexer / event or log observed.
- **Payload category / Data classification / Synchronous/asynchronous:** Public event history / `public_on_chain`, `public_derived` / asynchronous observation.
- **Authentication expectation / Authorization expectation / Authoritative side:** Chain provenance verification / public read / finalized history for event fact; current account remains settlement authority.
- **Replay/idempotency expectation / Ordering expectation:** Restart-safe later contract / slot and transaction context preserved.
- **Durable-effect threshold / Failure behavior / Retry/recovery owner:** Event accelerates indexing only; finalized current-state reconciliation required / missing or duplicate event does not fabricate state / indexer operator.
- **Privacy risk / MVP/future status / Related `FACT-*` IDs / Related `DATA-*` IDs / Later owning specification:** Public event metadata amplification / MVP / `FACT-026`, `FACT-027`, `FACT-028`, `FACT-033` / `DATA-016`, `DATA-017`, `DATA-038`, `DATA-043`, `DATA-045` / AIP-4/AIP-5/AIP-6.

### FLOW-015 — Indexer to read model

- **Source / Destination / Trigger:** Indexer/reconciler / read-model database / projection update or rebuild.
- **Payload category / Data classification / Synchronous/asynchronous:** Qualified public projection / `public_derived` / asynchronous.
- **Authentication expectation / Authorization expectation / Authoritative side:** Service authentication / write-limited indexer / indexer for projection; neither for funds.
- **Replay/idempotency expectation / Ordering expectation:** Rebuildable updates required / source context and version preserved.
- **Durable-effect threshold / Failure behavior / Retry/recovery owner:** Derived storage only / stale or unavailable read model / indexer/read-model operator.
- **Privacy risk / MVP/future status / Related `FACT-*` IDs / Related `DATA-*` IDs / Later owning specification:** Persistent amplification and accidental private enrichment / MVP / `FACT-027`, `FACT-028` / `DATA-043`, `DATA-044`, `DATA-045` / AIP-5/AIP-6.

### FLOW-016 — Read model to frontend

- **Source / Destination / Trigger:** Read-model query surface / frontend / user requests status.
- **Payload category / Data classification / Synchronous/asynchronous:** Qualified projection, freshness, and reconciliation / `public_derived` / request/response.
- **Authentication expectation / Authorization expectation / Authoritative side:** Later application access policy / read-only presentation / read model for returned projection only; authoritative domain sources remain elsewhere.
- **Replay/idempotency expectation / Ordering expectation:** Repeatable read / display named source context.
- **Durable-effect threshold / Failure behavior / Retry/recovery owner:** No financial effect / show stale, unavailable, or contradictory status / frontend and read-model operators.
- **Privacy risk / MVP/future status / Related `FACT-*` IDs / Related `DATA-*` IDs / Later owning specification:** Cross-context correlation / MVP / `FACT-027`, `FACT-028`, `FACT-038` / `DATA-012`, `DATA-013`, `DATA-043`, `DATA-044` / AIP-2B.4/AIP-6.

### FLOW-017 — Finalized-state reconciliation

- **Source / Destination / Trigger:** Finalized Package Vault and SPL Token observations / reconciliation service / new finalized context, restart, or discrepancy.
- **Payload category / Data classification / Synchronous/asynchronous:** Public authoritative state and derived comparison / `public_on_chain`, `public_derived` / asynchronous.
- **Authentication expectation / Authorization expectation / Authoritative side:** Verified network/program context / read-only reconciliation / Package Vault and Token Program for their facts; reconciler for comparison result.
- **Replay/idempotency expectation / Ordering expectation:** Repeatable from source history/current state / named slot, commitment, and supported version.
- **Durable-effect threshold / Failure behavior / Retry/recovery owner:** Successful comparison against finalized relevant state / mark unknown or unreconciled; fail closed / reconciliation operator.
- **Privacy risk / MVP/future status / Related `FACT-*` IDs / Related `DATA-*` IDs / Later owning specification:** Public metadata aggregation / MVP / `FACT-015` through `FACT-028` / `DATA-003` through `DATA-018`, `DATA-038`, `DATA-043`, `DATA-044`, `DATA-045` / AIP-5/AIP-6.

### FLOW-018 — Reconciliation alert

- **Source / Destination / Trigger:** Reconciliation service / operator and qualified frontend/read model / conflict detected.
- **Payload category / Data classification / Synchronous/asynchronous:** Sanitized discrepancy category and public provenance / `public_derived`; private diagnostics remain `private_off_chain` or `prohibited` / asynchronous.
- **Authentication expectation / Authorization expectation / Authoritative side:** Service provenance / role-appropriate visibility / reconciler for its alert, not underlying facts.
- **Replay/idempotency expectation / Ordering expectation:** Repeated alerts coalesce under later policy / latest source context shown.
- **Durable-effect threshold / Failure behavior / Retry/recovery owner:** Alert has no financial effect / alert may be stale; underlying conflict persists / reconciliation operator.
- **Privacy risk / MVP/future status / Related `FACT-*` IDs / Related `DATA-*` IDs / Later owning specification:** Diagnostic leakage / MVP / `FACT-024`, `FACT-028`, `FACT-037`, `FACT-038` / `DATA-023` through `DATA-027`, `DATA-043`, `DATA-044` / AIP-5/AIP-7.

### FLOW-019 — Future read-only source-platform status consumption

- **Source / Destination / Trigger:** BumpBox qualified public status / future private source platform / separately authorized status request or update.
- **Payload category / Data classification / Synchronous/asynchronous:** Sanitized finalized/reconciled status / `public_derived`, possibly `opaque_reference` privately / MUST remain asynchronous or read-only.
- **Authentication expectation / Authorization expectation / Authoritative side:** Future separate integration authentication / read-only purpose limitation / chain governs funds; source platform governs private records.
- **Replay/idempotency expectation / Ordering expectation:** Later integration contract / finalized and reconciliation context preserved.
- **Durable-effect threshold / Failure behavior / Retry/recovery owner:** No source or financial rewrite / stale status shown as stale / future integration operator.
- **Privacy risk / MVP/future status / Related `FACT-*` IDs / Related `DATA-*` IDs / Later owning specification:** Cross-domain linkage / future only / `FACT-027`, `FACT-028` / `DATA-028`, `DATA-043`, `DATA-044` / future owner-authorized integration phase.

### FLOW-020 — Future transaction-fee sponsorship

- **Source / Destination / Trigger:** User transaction flow and sponsor / Solana transaction / later sponsorship eligibility.
- **Payload category / Data classification / Synchronous/asynchronous:** Fee-payer contribution and public transaction / `public_on_chain`, `public_derived` / interactive or service-mediated, technology deferred.
- **Authentication expectation / Authorization expectation / Authoritative side:** Sponsor and required wallet signatures / sponsor policy plus unchanged token-owner/role checks / sponsor for fee decision only.
- **Replay/idempotency expectation / Ordering expectation:** Abuse controls deferred / transaction signing and submission order retained.
- **Durable-effect threshold / Failure behavior / Retry/recovery owner:** Same finalized/reconciled threshold as unsponsored flow / sponsorship refusal does not imply transaction failure / sponsor and user.
- **Privacy risk / MVP/future status / Related `FACT-*` IDs / Related `DATA-*` IDs / Later owning specification:** Sponsor can correlate users and activity / future / `FACT-012`, `FACT-013`, `FACT-014` / `DATA-001`, `DATA-016`, `DATA-038` / AIP-6/AIP-7.

### FLOW-021 — Future settlement-backend replacement or migration

- **Source / Destination / Trigger:** Approved Package Vault deployment or backend / future approved replacement / owner-approved replacement decision.
- **Payload category / Data classification / Synchronous/asynchronous:** Public settlement authority and migration evidence / `public_on_chain`, `public_derived` / planned migration, mechanism deferred.
- **Authentication expectation / Authorization expectation / Authoritative side:** Future governance authorization / explicit owner gate and later technical controls / old authority until a named transfer event; new authority afterward.
- **Replay/idempotency expectation / Ordering expectation:** Migration replay safety deferred / explicit cutover and lifecycle authority order required.
- **Durable-effect threshold / Failure behavior / Retry/recovery owner:** Finalized, reconciled authority-transfer evidence / fail closed and preserve old/new status without guessing / future governance and deployment operators.
- **Privacy risk / MVP/future status / Related `FACT-*` IDs / Related `DATA-*` IDs / Later owning specification:** Public linkage across versions or backends / future, no second MVP backend / `FACT-015` through `FACT-028`, `FACT-032` through `FACT-034` / `DATA-002`, `DATA-003`, `DATA-004`, `DATA-016`, `DATA-045`, `DATA-046` / ADR-0006, AIP-4, AIP-6, AIP-7.

## 6. Public-ledger and correlation analysis

Wallet, agreement, claim, mint, amount, signature, slot, state, and timing
metadata can be linked. Standard SPL Token transfers remain public. Indexers
amplify accessibility, searchability, and discoverability of that metadata.
Repeated amounts may correlate private service activity with public settlement,
and time proximity may correlate private events with public transactions.

Deleting an off-chain mapping does not delete public chain history. Chain
history MUST NOT be described as erasable or anonymous. BumpBox makes no
confidential-transfer assumption for the MVP and does not claim that standard
public settlement hides counterparties, amounts, timing, or relationships.

## 7. Commitment limitations

Equal commitments may reveal equality. Low-entropy committed inputs remain
vulnerable to dictionary attacks. A nonce does not make public chain activity
confidential. Nonce disclosure can assist guessing or equality analysis, while
nonce loss can make later verification impossible. Neither a hash, commitment,
nor opaque reference is encryption.

The final commitment format, canonicalization, hash selection, nonce creation,
nonce retention, and verification contract remain AIP-5 decisions. This sprint
selects none of them.

## 8. Logging and telemetry rules

Logs and telemetry MUST NOT contain names, emails, phone numbers, raw UUIDs,
raw source identifiers, service descriptions, exact private timestamps,
health or service content, evidence, dispute narratives, private terms,
commitment nonces, idempotency keys, wallet secrets, RPC credentials, webhook
secrets, or upgrade key material.

Permitted logging is limited to sanitized public addresses when operationally
necessary, transaction signatures, program IDs, technical categories,
schema/version identifiers, sanitized public state, and coarse operational
metrics that do not enrich public-chain data with private context. No telemetry
vendor is selected.

## 9. Synthetic-fixture rules

All fixtures MUST be synthetic. They MUST NOT use real people, person-linked
wallet histories, live LuKul-shaped identifiers, production UUIDs copied from
a private source, real service content, real health information, real
credentials, or real private timestamps. Deliberately invalid synthetic values
MAY be used for negative privacy tests, provided they cannot be mistaken for
real data or authorization material.

## 10. Retention and deletion rules

1. Public chain state and history cannot be promised deletion.
2. Private source systems retain and delete their own facts under separate
   policy; BumpBox does not inherit authority over those records.
3. Derived public projections MAY be deleted and rebuilt, but deletion does
   not erase their authoritative public inputs.
4. Private mappings and adapter records MUST be purpose-limited and may be
   removed under later AIP-5 policy without rewriting settlement.
5. Secrets MUST use later-defined minimal retention and rotation controls.
6. A commitment may outlive its source content; loss or deletion of required
   private verification material can make verification impossible.

## 11. Boundary validation rules

Before any later implementation phase, validation MUST establish that:

- only the seven classifications in this specification are used;
- every public payload excludes prohibited and secret fields;
- source identifiers and exact private timestamps do not cross the adapter
  boundary;
- every derived record carries provenance, freshness, finality, and
  reconciliation context;
- no adapter, frontend, RPC provider, indexer, read model, webhook, application
  database, or source platform is treated as authority for funds;
- public-chain linkability is represented in user and operator views;
- fixtures remain synthetic; and
- implementation mechanisms remain owned by their later gates.

## 12. LuKul and private-source boundary

- No LuKul access occurs in the MVP.
- No LuKul private field enters this repository.
- LuKul remains independently operable.
- LuKul is not authoritative for funds.
- Any future integration requires a separate owner-authorized phase,
  sanitized asynchronous input, a separate security review, and independent
  signing and failure boundaries.
- Any future event MAY propose intent only.
- No future LuKul event or adapter directly releases funds.
- Future status consumption is read-only.
- No concrete LuKul adapter is designed in AIP-2B.2B.

## 13. Later-phase deferrals

- **AIP-2B.3/ADR-0007:** detailed actor authority and wallet/frontend trust.
- **AIP-2B.4:** measurable privacy, security, reliability, and usability
  scenarios.
- **AIP-3:** exact states, transitions, deadlines, signer requirements,
  resolver liveness, and instruction authority.
- **AIP-4:** mint and token validation realization, vault/accounts, accounting,
  surplus, closure, pause, upgrade governance, and versioning.
- **AIP-5:** commitment and nonce design, schemas, identifiers, revisions,
  idempotency, detailed reconciliation, retention, and privacy threats.
- **AIP-6:** framework, toolchain, clients, storage and indexer technology, RPC,
  signing, transport, and deployment architecture.
- **AIP-7:** operations, incident response, production gates, and
  implementation authorization.

### Quality traceability routing

The [quality-attribute scenario specification](quality-attribute-scenarios.md)
owns measures and later-verification routing for this data inventory:

- prohibited/private data rules route to `PRIV-QS-001` through `PRIV-QS-003`,
  `PRIV-QS-009`, `FIT-018`, `FIT-021`, and `FIT-033`;
- commitment and nonce risks route to `PRIV-QS-004`, `PRIV-QS-005`,
  `FIT-020`, and `FIT-034`;
- public correlation and persistent history route to `PRIV-QS-006` through
  `PRIV-QS-008`, `FIT-019`, and `FIT-040`;
- flow reliability routes to `REL-QS-005`, `REL-QS-007`, `REL-QS-008`, and
  `FIT-038`; and
- adapter compatibility routes to `COMP-QS-004` and `FIT-033`.

These links do not alter a `DATA-*` or `FLOW-*` record or classification.

## 14. AIP-2C review and acceptance criteria

AIP-2C may accept or amend this proposal only after confirming that all 49
fields have one classification and one proposed authority, all 21 flows keep
authority and observation distinct, prohibited and secret data cannot enter
public or repository surfaces, correlation and deletion limits are explicit,
reconciliation requires finalized authoritative state, LuKul remains isolated,
and every implementation mechanism remains deferred.

## 15. Source basis and references

- [Product contract](../product/product-contract.md)
- [MVP and non-goals](../product/mvp-and-non-goals.md)
- [Terminology](../product/terminology.md)
- [Owner decision record](../product/owner-decision-record-2026-08-27.md)
- [System context](system-context.md)
- [Stakeholders and concerns](stakeholders-and-concerns.md)
- [Source-of-truth matrix](source-of-truth-matrix.md)
- [Proposed trust model](trust-model.md)
- [Proposed authority matrix](authority-matrix.md)
- [Proposed ADR-0006](../decisions/ADR-0006-protocol-and-backend-boundary.md)
- [Proposed ADR-0007](../decisions/ADR-0007-role-separation.md)
- EXT-002, [Transactions](https://solana.com/docs/core/transactions), Solana Foundation.
- EXT-006, [Token accounts](https://solana.com/docs/tokens/basics/create-token-account), Solana Foundation.
- EXT-008, [RPC and commitment](https://solana.com/docs/rpc), Solana Foundation.
- EXT-009, [sendTransaction](https://solana.com/docs/rpc/http/sendtransaction), Solana Foundation.
- EXT-011, [getAccountInfo](https://solana.com/docs/rpc/http/getaccountinfo), Solana Foundation.
- EXT-012, [accountSubscribe](https://solana.com/docs/rpc/websocket/accountsubscribe), Solana Foundation.
- EXT-013, [logsSubscribe](https://solana.com/docs/rpc/websocket/logssubscribe), Solana Foundation.
- EXT-015, [Privacy on Solana](https://solana.com/docs/finance/privacy), Solana Foundation.
- EXT-016, [Fee abstraction](https://solana.com/docs/payments/send-payments/payment-processing/fee-abstraction), Solana Foundation.
- EXT-017, [Wallet Standard at `4b6a165dc8fdedc28a59af05a72a0f91cefffc0d`](https://github.com/anza-xyz/wallet-standard/tree/4b6a165dc8fdedc28a59af05a72a0f91cefffc0d), Anza.

These official sources support platform facts only. They do not establish an
implemented BumpBox control. No external source was re-accessed during
AIP-2B.2B.
