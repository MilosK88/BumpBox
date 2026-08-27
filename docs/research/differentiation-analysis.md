# Differentiation Analysis

## Purpose

This document identifies which BumpEnclave scope choices remain distinguishable
after the AIP-1B.1 prior-art and conformance review. It does not claim novelty,
select a target market, accept Package Vault, finalize either working name, or
authorize implementation.

## Evidence boundary

The evidence base is the [prior-art register](prior-art-register.md) and the
[settlement-backend conformance matrix](settlement-backend-conformance.md), both
researched on 2026-08-27. External facts, publisher claims, chain observations,
inference, and recommendation remain separate. No competitor implementation
source was inspected.

## What is established prior art

The reviewed systems establish public prior art for:

- PDA- or program-controlled token custody;
- arbitrary fixed-price and milestone agreements;
- partial release and multi-recipient allocation;
- per-job and per-invoice state;
- bilateral completion/approval;
- optimistic challenge windows and permissionless finalization;
- platform, multisig, roster, or designated resolver models;
- resolver splits and bonds;
- cancellation, timeout, and refund paths;
- recurring pull allowances and subscription plans;
- public commitments and evidence locators;
- generated clients, SDKs, APIs, webhooks, and indexers; and
- marketplace adapters and externally usable settlement interfaces.

These findings make a broad “new escrow protocol” position unsupported.

## What BumpEnclave must not claim

BumpEnclave must not claim invention of escrow, PDA custody, milestone
settlement, partial release, optimistic settlement, challenge windows,
resolver-backed disputes, permissionless finalization, commitments, generated
clients, or adapters.

It must also avoid:

- “first,” “unique,” or equivalent priority language without a later reviewed
  evidence record;
- implying that a hash makes a private service identifier anonymous;
- implying that an upgradeable program removes operator trust;
- treating local tests as an independent assessment;
- calling a publicly visible but unlicensed repository open source;
- implying confidential execution, TEE behavior, amount privacy, or unlinkable
  wallets; and
- describing an educational prototype as legal escrow or production-ready.

## Defensible scope differentiation

The candidate differentiation is a deliberate combination of restrictions:

1. **Recurring interchangeable equal-price service units.** One agreement has a
   fixed price per unit and claims integer unit counts rather than arbitrary
   milestone amounts.
2. **Narrow claim-policy semantics.** Bilateral and optimistic confirmation are
   explicit modes; at most one claim is unresolved; a challenged claim is
   resolved only as the submitted amount or no payout.
3. **Strict public/private vocabulary separation.** The settlement program knows
   generic agreements, units, claims, parties, amounts, deadlines, and
   commitments—not identities, service descriptions, evidence, or source-system
   identifiers.
4. **Sanitized authoritative-event ingestion.** A future adapter may propose a
   claim from a versioned, data-minimized event without making that event or the
   source platform authoritative for funds.
5. **Source-system independence.** A service-record platform remains usable when
   Solana, BumpEnclave, an adapter, an indexer, or a backend is unavailable.
6. **Explicit finalized reconciliation.** Off-chain status must distinguish
   submitted, landed, confirmed, finalized, indexed, and reconciled states; an
   indexer or webhook is never authoritative for principal.
7. **A backend boundary without source-platform custody authority.** The
   service-record system supplies sanitized claim intent but cannot bypass the
   settlement program's signer, state, amount, and time rules.

These are scope statements and candidate architectural constraints. They are
not novelty claims and have not been owner-accepted.

## Product moat versus implementation machinery

### Not the moat

- Custody is not the moat.
- PDAs are not the moat.
- Challenge windows are not the moat.
- A resolver is not the moat.
- Generated clients are not the moat.
- Adapters in the abstract are not the moat.

Those mechanisms are common implementation machinery and may be replaced.

### Candidate product value

If evidence later supports a product, the value would be a carefully bounded
service-delivery claim contract: predictable equal-unit accounting, minimized
public vocabulary, constrained resolver discretion, explicit liveness, and
reconciliation that respects an independent private source system. The value is
the coherent policy and boundary, not ownership of generic custody code.

No product-market fit, willingness to pay, or adoption has been established in
this mini-sprint.

## Target-user hypothesis

The target cohort remains an owner decision for AIP-1B.2. A defensible working
hypothesis is a wallet-capable service provider and client who already accept
devnet-style signing friction and want a transparent claim/settlement demo for
repeat, interchangeable service units. This is a hypothesis, not a selected
market or validated demand.

The architecture must not assume that ordinary service customers will adopt a
wallet merely because fees are sponsored or a wallet is embedded. Signing,
recovery, public metadata, token funding, and failure handling remain adoption
friction.

## LuKul adoption constraint

The owner estimates that fewer than 10% of current LuKul users would likely
accept wallet friction, perhaps about two users. This is **founder-supplied
product evidence**, not a representative study, validated market demand, or a
claim about all service businesses.

Consequences for the candidate MVP remain:

- current LuKul users are not the initial adoption cohort;
- LuKul cannot justify a custody kernel;
- no LuKul source, database, production system, origin, secret, customer record,
  private identifier, or private service data may be accessed;
- any future bridge requires a separately authorized phase, sanitized
  asynchronous interface, separate security review, and read-only status
  consumption; and
- LuKul must remain independently usable when BumpEnclave or Solana is
  unavailable.

## Reference-kernel rationale

The conformance gate found no current backend with every critical criterion
marked `PASS`. Worqen is the closest Solana overlap but permits global platform
authority, early approval, funded cancellation, arbitrary split, provider-
favoring dispute timeout, arbitrary amounts, concurrent invoices, identifier
hashes, and residue sweep. Covenant supplies clean optimistic inequalities but
lacks bilateral approval, dedicated binary resolution, dispute timeout, equal
units, privacy-compatible state, and clear licensing/deployment governance.

An independently authored kernel is therefore a credible **reference** option
only if it remains:

- limited to the owner-accepted BumpEnclave semantics;
- localnet/devnet and valueless-token only;
- independently specified before code;
- derived solely from BumpEnclave requirements;
- small enough for complete state, authority, accounting, and threat review;
- replaceable through a conceptual backend boundary; and
- prohibited from becoming a generic marketplace or escrow platform.

This rationale does not prove that building is safer than integrating. It says
only that current integration candidates do not enforce the candidate semantics.

## Build-versus-integrate outcomes

| Outcome | Evidence fit | What improves | What worsens | Current recommendation status |
| --- | --- | --- | --- | --- |
| Existing backend | No candidate passes the complete critical gate. | Less new custody code if a qualifying backend appears. | Current candidates import wrong authority, amount, privacy, fee, liveness, or product semantics. | Not recommended on current evidence. |
| Narrow independent reference kernel | Can encode only owner-accepted semantics. | Direct invariant verification; no marketplace dependency; educational value. | New custody attack surface, maintenance burden, audit cost, and upgrade risk. | Recommended for localnet/devnet evaluation only; not accepted. |
| Claim-policy/adapter layer only | Avoids program custody. | Lowest on-chain security burden; tests sanitized event orchestration. | Does not demonstrate settlement semantics or controlled-liability invariants. | Credible fallback. |
| Immediate multi-backend architecture | No second conforming backend exists. | Could demonstrate portability later. | Premature abstraction, duplicate tests, weakest-common-denominator policy. | Defer. |
| Pivot or abandon | Appropriate if the thesis or safety case fails. | Avoids sunk-cost bias and unnecessary custody risk. | Ends or narrows the educational/product experiment. | Must remain a real option. |

## Pivot thresholds

Recommend integration instead of an independent kernel if a maintained backend:

1. passes every critical conformance row through a published interface;
2. does not depend on UI/backend convention for a fund-critical invariant;
3. has an immutable current IDL/release and sufficiently established network,
   source, upgrade, and license evidence;
4. permits a valueless standard-SPL prototype with zero protocol fee;
5. does not require marketplace or private source identifiers; and
6. supports source-system independence and finalized reconciliation.

Recommend the adapter-only, no-custody prototype if:

- the owner does not accept the kernel's security/maintenance cost;
- exact authority, timing, surplus, or exit semantics remain unresolved before
  implementation authorization;
- the toolchain spike fails without a safe fallback; or
- product evidence supports orchestration learning but not on-chain custody.

## Abandonment thresholds

Recommend pivoting away from the kernel and potentially the project if:

- a maintained near-identical backend passes the gate and integration is lower
  risk;
- equal-unit recurring claim policy does not matter to a plausible cohort;
- wallet/public-metadata friction defeats the target-user hypothesis;
- bounded resolver failure cannot be made both safe and live;
- complete conservation and safe-exit invariants cannot be specified and tested;
- the minimum program remains too broad for credible independent review;
- legal or security review identifies a blocking issue; or
- the project would need real customer data, production LuKul access, mainnet,
  or speculative economics to demonstrate value.

Past planning effort and educational interest are not reasons to ignore these
thresholds.

## Open evidence needs

- Owner disposition of ADR-0021 and the target cohort.
- AIP-1B.2 product contract and measurable problem evidence.
- Current Worqen immutable v1.5-or-later interface/build mapping and authority
  proof.
- Covenant license clarification and resolver-timeout behavior.
- Black-box conformance tests if any backend is reconsidered.
- Accepted role, deadline, liveness, custody, surplus, pause, and upgrade ADRs.
- Toolchain compatibility evidence before any program skeleton.
- Threat-model and quality-scenario evidence before implementation.

Until those gates close, the differentiation language remains provisional and
the reference-kernel recommendation remains proposed.
