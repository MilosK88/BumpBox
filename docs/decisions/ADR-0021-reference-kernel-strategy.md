---
id: ADR-0021
title: Select the reference settlement-kernel strategy
decision_status: accepted
realization_status: not_started
delivery_horizon: mvp
assurance_status: prototype_only
decision_owner: project_owner
authors: []
reviewers: []
date: 2026-08-27
date_decided: 2026-08-27
approval_evidence: ../product/owner-decision-record-2026-08-27.md
supersedes: null
superseded_by: null
related_questions:
  - OQ-BACKEND-001
  - OQ-WORQEN-001
---

# ADR-0021: Select the Reference Settlement-Kernel Strategy

## Decision summary

The owner selected one minimal, independently authored Package Vault reference
kernel for localnet/devnet architecture, while keeping the settlement-backend
boundary conceptual and implementing no second backend in the MVP. The choice
follows the current conformance evidence: every reviewed backend has at least
one fund-critical failure or unknown.

Realization has not started. The accepted strategy authorizes no program,
manifest, tool installation, test execution, deployment, token, wallet,
custody, or implementation work.

## Context

BumpBox is the accepted current project name and is positioned as
a privacy-minimizing service-delivery claim and settlement-policy layer for
recurring prepaid services. Package Vault is a provisional internal name for a
selected but unrealized reference-kernel strategy. Generic escrow,
milestone release, optimistic settlement, challenge windows, resolvers,
permissionless finalization, commitments, generated clients, and adapters all
have prior art.

AIP-1B.1 evaluated Worqen in depth, Covenant secondarily, and five other public
systems. Worqen and Covenant overlap materially with the candidate state and
liveness model, but neither passes the complete critical gate. Foundation
Escrow and Subscriptions provide useful adjacent primitives but do not enforce
service-claim settlement.

Implementation similarity does not prevent independently implementing abstract
requirements that the owner selects. It does prohibit copying protected
expression and does not support a novelty claim. Requirements, architecture,
tests, and later code must originate from BumpBox specifications.

## Decision question

Should BumpBox integrate an existing backend, implement one narrow
independent reference kernel, ship multiple backends, demonstrate only
off-chain claim orchestration, or pivot away from the kernel/project?

## Scope

This ADR governs the strategy for proving candidate settlement semantics and
the intended relationship between BumpBox and a reference backend.

It covers:

- build-versus-integrate direction;
- the reference role of Package Vault;
- backend-neutral facts that must be preserved;
- the deliberate absence of immediate multi-backend abstraction;
- clean-room gates; and
- replacement and re-evaluation conditions.

## Out of scope

This ADR does not decide:

- the product target cohort, MVP product contract, or public positioning;
- legal and market name clearance for BumpBox or final Package Vault branding;
- public license;
- exact role combinations, state transitions, deadline inequalities, resolver
  powers, timeout outcome, pause behavior, or terminal paths;
- token mint, vault account, surplus recipient, rent, account/event layout,
  commitment encoding, upgrade authority, framework, toolchain, or workspace;
- a concrete settlement-backend interface schema;
- devnet deployment; or
- any implementation authorization.

## Architectural drivers

- Fund-moving constraints must be program-enforced, not promised by a UI,
  database, operator, or adapter.
- Public protocol vocabulary must exclude private service and source-platform
  semantics.
- A source system must remain independently usable during settlement outages.
- One complete state/accounting model is preferable to a premature least-common-
  denominator abstraction.
- Custody code creates severe security and maintenance obligations.
- A reference kernel must remain replaceable and must not become the product
  moat or a generic escrow platform.
- Sunk cost is irrelevant to the option choice.

## Binding constraints

- No novelty claim may be made.
- No comparable code, prose, diagram, schema, test, or branding may be copied.
- No private LuKul material may be accessed; LuKul is not an MVP dependency.
- Any future kernel is localnet/devnet, valueless-token, prototype-only work.
- Standard SPL Token only; Token-2022 remains outside candidate v1.
- Zero protocol fee, no administrator withdrawal, and no speculative economics.
- Service descriptions, readable evidence, identities, and source identifiers
  remain off chain.
- Technical ADRs remain proposed until explicit owner disposition; this ADR is
  accepted only at the strategy level recorded below.

## Assumptions

- Fixed equal-price units, one unresolved claim, two confirmation modes, binary
  resolver outcomes, and bounded resolver failure will remain important after
  their dedicated ADRs are reviewed.
- A small program can express those rules without importing product-specific
  service vocabulary.
- Current public interface evidence accurately represents the allowed-to-review
  comparable surfaces, except where conflicts are expressly recorded.
- The owner may prefer a no-custody demonstration if the kernel's risk or effort
  is disproportionate.
- A qualifying external backend could appear before devnet.

## Credible options

### Option 1 — Integrate an existing backend

BumpBox implements only off-chain claim policy and adapters, relying on a
maintained public settlement program for custody and release.

### Option 2 — Implement a narrow independent reference kernel

A clean-room Package Vault kernel implements only the owner-accepted
BumpBox settlement semantics for educational localnet/devnet validation.

### Option 3 — Implement a multi-backend architecture immediately

The MVP ships a common runtime interface plus at least two settlement backend
implementations.

### Option 4 — Build an adapter-only prototype without custody

The prototype demonstrates sanitized source events, claim proposals, receipts,
and reconciliation without moving tokens through a new settlement program.

### Option 5 — Pivot or abandon the project

No independent kernel proceeds. BumpBox may narrow to research, integrate a
future backend, or stop if the product/safety thesis is unsupported.

## Evaluation criteria

Options are evaluated on:

1. program enforcement of every fund-critical criterion;
2. authority and liveness fit;
3. controlled-liability and surplus correctness;
4. privacy-compatible public state;
5. source-platform independence;
6. license, deployment, version, and upgrade evidence;
7. implementation and maintenance risk;
8. reversibility and replacement cost;
9. educational value after safety requirements are satisfied; and
10. evidence needed before devnet or any later production consideration.

The first six are disqualifying for an integration option. Educational value
cannot repair a critical failure.

## Option analysis

| Option | Evidence fit | Positive consequences | Negative consequences and failure mode | Assessment |
| --- | --- | --- | --- | --- |
| 1. Existing backend | No reviewed backend passes every critical row. | Avoids writing new custody logic; may inherit maintained SDK and deployment. | Valid public instructions can violate unit, authority, binary-resolution, timeout, surplus, or privacy rules; upgrade governance remains external. | Not recommended on current evidence; reassess when a backend passes. |
| 2. Narrow reference kernel | Can be specified from only owner-selected semantics. | Direct invariant tests; generic vocabulary; no marketplace authority; useful reference oracle. | New custody attack surface, toolchain and maintenance burden, upgrade risk, and eventual independent review cost. | Selected for architecture; realization remains blocked on later ADRs and authorization. |
| 3. Immediate multi-backend | No second conforming backend exists. | Could prove portability. | Premature abstraction, duplicate verification, ambiguous authority, and weakest-common-denominator semantics. | Defer. |
| 4. Adapter-only/no custody | Does not need a settlement backend. | Smallest security surface; proves sanitation, idempotency, and reconciliation concepts. | Cannot validate token conservation, on-chain authority, deadlines, or safe exits. | Credible fallback or first non-custody demonstration. |
| 5. Pivot/abandon | Always available and ignores sunk cost. | Avoids unjustified custody and product risk. | Ends or narrows the experiment. | Required exit option if evidence or safety gates fail. |

## Decision

**Accepted decision:** Design one minimal, independently authored Package Vault
reference kernel for localnet/devnet, preserve a conceptual settlement-backend
boundary, and implement no second settlement backend in the MVP. The decision
is derived from the
[conformance matrix](../research/settlement-backend-conformance.md): current
backends have fund-critical failures or unknowns, so Option 1 cannot satisfy the
stated decision rule.

The settlement-backend boundary should remain a conceptual architecture seam.
No runtime plugin system, shared backend package, backend selector, second
implementation, or generic abstraction should be added in the MVP. Those
structures have no second conforming implementation to validate them.

Option 4 remains the fallback if the owner revisits the custody/security burden
or if later role, state, accounting, threat, or toolchain gates do not close.
Option 5 applies if target-user or safety evidence invalidates the project.

## Decision realization — 2026-08-27

**Owner response:** `GATE-KERNEL-001: OPTION_2`.

**Acceptance date:** 2026-08-27.

**Authority:** Explicit project-owner decision.

Package Vault is the selected reference settlement backend for architecture
design. It remains a provisional component name, must be independently authored
under the clean-room policy, and must contain only the minimum accepted
settlement semantics. It must not become a marketplace, reputation system,
employment system, arbitration network, or generic milestone engine. No second
backend is implemented in the MVP.

Realization has not started and no source code is authorized. Reassessment is
required before devnet and before production. A conforming maintained backend
may later supersede the kernel through reviewed architecture and migration
decisions. The complete response is preserved in the
[owner decision record](../product/owner-decision-record-2026-08-27.md).

## Normative consequences

Under this accepted strategy, if a later sprint separately authorizes
realization:

- The reference kernel MUST implement only separately accepted BumpBox
  settlement semantics.
- Requirements and tests MUST be derived from BumpBox normative
  specifications, not comparable implementations.
- The kernel MUST NOT contain marketplace, employment, reputation, LuKul,
  coaching, service-content, evidence, or private-source vocabulary.
- Every fund-critical invariant MUST be enforced in the program and verified by
  positive, authorization-negative, boundary, replay, and property tests.
- The kernel MUST remain localnet/devnet and valueless-token only unless later
  gates explicitly change that boundary.
- BumpBox MUST NOT describe the kernel as novel generic escrow.
- A second backend MUST NOT be implemented until it passes the same conformance
  gate and a later ADR defines the concrete boundary.
- No source-platform adapter MAY become authoritative for principal or chain
  state.
- Replacement MUST preserve finalized reconciliation and explicit migration of
  in-flight agreements; silent backend switching is prohibited.

These conditional requirements are not active implementation authorization.

## Positive consequences

- Candidate semantics can be tested without importing marketplace authority or
  data fields.
- The kernel can serve as an executable reference for later backend comparison.
- A narrow scope makes complete state, accounting, authority, and threat review
  more tractable than a generic escrow platform.
- The adapter/source boundary can remain independent of one external protocol's
  version and governance.

## Negative consequences and accepted trade-offs

The owner accepted the strategy with these costs, but did not authorize their
implementation:

- creating and maintaining fund-moving program logic;
- owning deadline, arithmetic, account, token, closure, pause, and upgrade risks;
- requiring a compatibility spike, comprehensive tests, and later independent
  review;
- carrying a conceptual backend seam that is not yet proven by substitution;
- possible retirement if a safer conforming backend appears; and
- no inherited adoption, liquidity, wallet UX, or assurance from another system.

## Security and privacy impact

An independent kernel concentrates responsibility for authorization,
conservation, double-release prevention, liveness, pause/exit, mint validation,
surplus isolation, and upgrade governance. Proposed controls are not mitigations
until specified, implemented, and verified.

The kernel must expose wallet, mint, amount, agreement/claim, timing, state,
commitment, and transaction relationships. It cannot provide confidential
execution, anonymity, amount privacy, or deletion of chain history. Keeping
service content and source identifiers out of its vocabulary reduces direct
disclosure but not correlation.

If an external backend later replaces the kernel, that backend's authority and
upgrade boundary becomes part of BumpBox's threat model.

## Operational impact

Option 2 requires a pinned compatible toolchain, build/release evidence,
localnet test layers, devnet authority policy, indexer reconciliation,
observability, incident recovery, and a documented way to halt ingress without
trapping exits. None exists yet.

The source platform and off-chain claim layer must degrade independently during
RPC, indexer, adapter, or program outages. Permissionless instructions still
need a fee payer and transaction submission; “permissionless” does not mean
automatic execution.

## Compatibility and migration

Backend-neutral facts should eventually include only versioned agreement
identity, parties, mint, controlled principal, unit price/count, confirmation
mode, deadlines, claim intent/status, commitments, settlement receipt, and
finalized reconciliation state. The exact schema is deferred.

Intentionally not abstracted in the MVP:

- program-specific account metas and PDA derivation;
- error and event decoding;
- transaction construction;
- authority discovery;
- backend deployment/version selection; and
- a runtime backend registry.

If a replacement backend passes conformance, migration must stop new agreements
on the old backend, preserve safe exits for in-flight agreements, version all
receipts, reconcile both backends independently, and prevent a claim from being
settled twice across them.

## Reversibility and exit strategy

The accepted strategy is highly reversible before code or deployed accounts exist.
After implementation, preserve the normative state/accounting model and tests as
a backend conformance oracle. Package Vault may then be:

- retired with no new agreements;
- retained only for local reference tests;
- replaced for new agreements while old ones reach terminal states; or
- abandoned before devnet if safety or product evidence fails.

No migration should copy competitor implementation. A replacement adapter must
be independently written against the accepted BumpBox contract and the
backend's public interface.

## Verification and fitness functions

Evidence reviewed for owner disposition:

- every conformance row has one of the four allowed statuses and a primary
  source;
- no critical pass depends only on UI/backend convention;
- all official-evidence conflicts remain visible;
- owner reviews Option 4 and Option 5 as genuine alternatives; and
- clean-room provenance names the evidence inspected and excluded.

Before any future implementation authorization:

1. Product, role, state, time, liveness, token, custody, surplus, pause, account,
   event, commitment, and upgrade decisions have explicit owner disposition.
2. One normative source defines every architectural fact.
3. Conservation, authorization, one-claim, deadline, terminality, surplus, and
   safe-exit invariants have planned tests.
4. ADR-0001's compatibility spike succeeds or is revised through governance.
5. A clean-room reviewer confirms that the implementation prompt derives only
   from BumpBox specifications and that competitor source was not used.
6. Repository scans find no comparable branding, source-specific fields,
   copied prose/schema/test expression, or unsupported novelty language.

Before devnet:

- repeat the backend gate;
- review all dependency and authority changes;
- complete threat/privacy models and quality scenarios;
- prove local conservation and liveness; and
- obtain separate bounded deployment authorization.

## Residual risks

- **Project owner:** A conforming backend may appear after kernel work begins.
- **Protocol architecture owner:** Candidate requirements may change enough to
  invalidate this option comparison.
- **Security reviewer:** A small program can still contain catastrophic custody
  defects.
- **Privacy reviewer:** commitments and timing can leak linkable patterns despite
  generic vocabulary.
- **Operations owner:** upgrade/RPC/indexer authority may make the reference
  system less independent than intended.
- **Legal owner:** BumpBox's selected license is not yet realized, and any
  external integration obligations remain unresolved.

## Deferred decisions

- [OQ-BACKEND-001](open-questions.md#oq-backend-001-existing-backend-conformance)
- [OQ-WORQEN-001](open-questions.md#oq-worqen-001-official-evidence-conflicts)
- [OQ-LICENSE-001](open-questions.md#oq-license-001-public-license)
- [OQ-NAME-003](open-questions.md#oq-name-003-bumpbox-legal-and-market-name-clearance)
- [OQ-TOOLCHAIN-001](open-questions.md#oq-toolchain-001-exact-toolchain-acceptance)
- ADR-0002 through ADR-0020 as applicable in the
  [decision register](decision-register.md)

## Review triggers

- A comparable materially changes its unit, claim, approval, resolver, timeout,
  administrator, fee, token, surplus, public-state, license, deployment, or
  upgrade behavior.
- Any backend reaches all-pass critical conformance.
- The accepted product contract or architecture audience changes.
- The owner changes a critical candidate requirement.
- Work approaches tool installation, program skeleton creation, devnet, any real
  value, customer data, mainnet, or production.
- Clean-room review finds copied expression or unrecorded research.
- Program scope grows beyond one narrow reference kernel.

Re-evaluation is mandatory before devnet, before any production consideration,
and whenever a comparable backend materially changes.

## References

- [Prior-art register](../research/prior-art-register.md), research evidence,
  2026-08-27.
- [Settlement-backend conformance](../research/settlement-backend-conformance.md),
  research evidence, 2026-08-27.
- [Differentiation analysis](../research/differentiation-analysis.md), research
  evidence, 2026-08-27.
- [ADR-0000](ADR-0000-project-identity-and-positioning.md), accepted positioning.
- [ADR-0022](ADR-0022-public-branding.md), accepted current branding.
- [ADR governance](README.md).
- [Clean-room provenance](../research/clean-room-provenance.md).
- [Worqen README at `8049d89e07d2a6c4c23fa7917d8637ddb8d08c9e`](https://github.com/Worqen-Labs/Worqen-Solana/blob/8049d89e07d2a6c4c23fa7917d8637ddb8d08c9e/README.md), Worqen Labs, accessed 2026-08-27; supports the closest interface comparison, with conflicts recorded in the research register.
- [Covenant state machine at `9894a41bfa335cfb2cd0f983150ee059098d35e2`](https://github.com/wienerlabs/covenant/blob/9894a41bfa335cfb2cd0f983150ee059098d35e2/docs/STATE_MACHINE.md), Wiener Labs, accessed 2026-08-27; supports the optimistic-settlement comparison, with licensing and liveness uncertainty recorded in the research register.
