Artifact class: Owner decision packet
Status: Resolved
Owner acceptance: Recorded on 2026-08-27
Delivery horizon: MVP architecture
Assurance: Prototype only; security unreviewed; legally unreviewed; production blocked
Implementation authority: AIP-2 documentation only
Last updated: 2026-08-27

# Owner Decision Gates

This document preserves the recommendations, decision options, and response
syntax reviewed by the project owner. The exact accepted responses and their
authorization boundary are recorded in the
[owner decision record](owner-decision-record-2026-08-27.md).

## Resolution summary

```text
All eight gates:
Resolved

AIP-2 documentation:
Authorized

Program implementation:
Not authorized
```

## Decision-packet rules

Each gate is independent unless its dependency text says otherwise. `ACCEPT`,
`REJECT`, `DEFER`, and `AMEND: <precise replacement>` are the general response
values; option-selection gates use the exact enumerated values shown for that
gate. A recommendation remains an `ARCHITECTURAL_RECOMMENDATION`, not an
`OWNER_DECISION`. The resolution blocks below identify the explicit owner
responses; silence, implementation, or an omitted response cannot be treated as
acceptance.

Acceptance for architecture use is not product-market validation. Acceptance
of a reference kernel is not production or implementation authorization.
Acceptance of role assumptions is not instruction-level enforcement.
Acceptance of a license recommendation is not jurisdiction-specific legal
advice. AIP-2 authorization permits only the documentation scope defined by the
[AIP-2 entry gate](../architecture/aip-2-entry-gate.md).

## GATE-POSITION-001

**Title:** Product positioning.

**Decision question:**

```text
Should ADR-0000 be accepted with BumpBox positioned as a
privacy-minimizing service-delivery claim and settlement-policy layer
for recurring prepaid services?
```

**Current status:** Resolved.

**Resolution status:** Resolved.

**Owner response:** `GATE-POSITION-001: ACCEPT`.

**Resolution date:** 2026-08-27.

**Authority:** Explicit project-owner decision.

**Decision record:**
[owner-decision-record-2026-08-27.md](owner-decision-record-2026-08-27.md).

**Source basis:** `REPOSITORY_BASELINE` in accepted
[ADR-0000](../decisions/ADR-0000-project-identity-and-positioning.md), accepted
branding in [ADR-0022](../decisions/ADR-0022-public-branding.md), and the
`ARCHITECTURAL_RECOMMENDATION` in the
[differentiation analysis](../research/differentiation-analysis.md).

**Recommended response:** `ACCEPT`.

If accepted, the position would state that:

- BumpBox is not positioned as a novel generic escrow primitive;
- Package Vault is a reference settlement kernel rather than the product moat;
- differentiation is the constrained combination of units, claims, privacy
  boundaries, source-platform independence, and finalized reconciliation; and
- the project remains an educational localnet/devnet prototype.

**Alternative responses:** `REJECT`, `DEFER`, or
`AMEND: <precise replacement positioning>`.

**Architectural benefits:** Establishes one product boundary for AIP-2 and
prevents generic-custody mechanics from becoming the product identity.

**Architectural costs:** Constrains later system views to the narrower recurring
prepaid-service problem and requires explicit seams between claim policy,
settlement, and private source records.

**Security consequence:** Keeps custody risk visible as backend machinery
rather than implying that positioning supplies security assurance.

**Privacy consequence:** Makes data minimization a product boundary while
preserving the disclosure that public Solana metadata remains linkable.

**Operational consequence:** Requires public and prototype documentation to
maintain the narrow position and its limitations.

**Solana-specific consequence:** Treats PDA custody, challenge windows, and
permissionless finalization as established implementation mechanisms rather
than claimed novelty.

**Reversibility:** High before public adoption; a later positioning change must
amend or supersede ADR-0000 and update dependent specifications.

**What the decision blocks:** Before resolution, this gate blocked acceptance of
the AIP-2 product boundary and public positioning. The recorded response removes
that architecture-input blocker only.

**What the decision does not authorize:** It does not prove product-market fit,
authorize a settlement program, finalize Package Vault branding, authorize
mainnet or real funds, or accept the kernel strategy selected by a separate
gate.

**Exact owner response syntax:**

```text
GATE-POSITION-001: ACCEPT
```

## GATE-PRODUCT-001

**Title:** Product contract for architecture use.

**Decision question:**

```text
Should the proposed product contract be accepted as the normative
product input for AIP-2?
```

**Current status:** Resolved.

**Resolution status:** Resolved.

**Owner response:** `GATE-PRODUCT-001: ACCEPT`.

**Resolution date:** 2026-08-27.

**Authority:** Explicit project-owner decision.

**Decision record:**
[owner-decision-record-2026-08-27.md](owner-decision-record-2026-08-27.md).

**Source basis:** The accepted
[product contract](product-contract.md), accepted
[MVP boundary](mvp-and-non-goals.md), and repository decision governance are
`REPOSITORY_BASELINE`; product assumptions remain `PRODUCT_HYPOTHESIS` or
`UNKNOWN` where labelled.

**Recommended response:** `ACCEPT`.

Acceptance would mean that AIP-2 must conform to the requirements, owner
directives become architecture inputs, assumptions and hypotheses remain
explicitly unvalidated, and later ADRs may refine implementation mechanisms
without silently weakening product requirements.

**Alternative responses:** `REJECT`, `DEFER`, or
`AMEND: <precise replacement product input>`.

**Architectural benefits:** Gives AIP-2 a traceable normative product input for
scope, actors, trust boundaries, sources of truth, and quality scenarios.

**Architectural costs:** Contradictions discovered during AIP-2 must stop at a
new decision gate rather than being reconciled by design preference.

**Security consequence:** Carries the no-real-funds, bounded-authority,
controlled-liability, and safe-exit requirements into architecture analysis
without claiming that controls exist.

**Privacy consequence:** Carries the off-chain private-record boundary and
public-metadata limitations into AIP-2.

**Operational consequence:** Requires later specifications and traceability to
identify the product requirement they satisfy or propose to amend.

**Solana-specific consequence:** Provides requirements for later on-chain versus
off-chain allocation without selecting accounts, instructions, time guards, or
token mechanics.

**Reversibility:** The contract can be amended through a later owner decision;
accepted architecture must record affected requirements and migration cost.

**What the decision blocks:** Before resolution, AIP-2 lacked an accepted
normative product input. The recorded response removes that architecture-input
blocker only.

**What the decision does not authorize:** It does not validate a market, accept
every architectural recommendation, select implementation mechanics, or permit
implementation.

**Exact owner response syntax:**

```text
GATE-PRODUCT-001: ACCEPT
```

## GATE-KERNEL-001

**Title:** Reference settlement strategy.

**Decision question:**

```text
Which reference-settlement strategy should AIP-2 assume?
```

**Current status:** Resolved.

**Resolution status:** Resolved.

**Owner response:** `GATE-KERNEL-001: OPTION_2`.

**Resolution date:** 2026-08-27.

**Authority:** Explicit project-owner decision.

**Decision record:**
[owner-decision-record-2026-08-27.md](owner-decision-record-2026-08-27.md).

**Source basis:** The `ARCHITECTURAL_RECOMMENDATION` in
[ADR-0021](../decisions/ADR-0021-reference-kernel-strategy.md) and the
`REPOSITORY_BASELINE` conformance evidence in
[settlement-backend conformance](../research/settlement-backend-conformance.md).

**Options:**

```text
OPTION_1:
Integrate an existing settlement backend and implement no independent
Package Vault program.

OPTION_2:
Design one minimal, independently authored Package Vault reference
kernel for localnet/devnet, while keeping a conceptual settlement-backend
boundary and implementing no second backend in the MVP.

OPTION_3:
Design only an adapter and claim-policy prototype with no custody.

OPTION_4:
Defer backend selection and keep AIP-2 fully backend-neutral.

OPTION_5:
Pivot or stop the project.
```

**Recommended response:** `OPTION_2`.

Option 2 follows ADR-0021's current recommendation and the fund-critical
conformance failures found in every reviewed backend. It adds custody, upgrade,
testing, and maintenance risk; remains reversible before production; requires
reassessment before devnet and again before production; and does not authorize
implementation.

**Alternative responses:** `OPTION_1`, `OPTION_3`, `OPTION_4`, `OPTION_5`,
`DEFER`, or `AMEND: <precise replacement strategy>`.

**Architectural benefits:** Option 2 lets AIP-2 model one complete settlement
responsibility while preserving a conceptual replacement seam. Options 3 and 4
retain lower-risk no-custody or backend-neutral paths.

**Architectural costs:** Option 2 introduces a fund-controlling component into
the architecture scope; Option 1 imports external governance; Option 3 cannot
exercise custody invariants; Option 4 postpones concrete backend boundaries.

**Security consequence:** Option 2 creates severe future authorization,
conservation, liveness, upgrade, and maintenance obligations. No option is a
security assurance.

**Privacy consequence:** Any selected backend must keep private service content
and source identifiers outside public settlement state; external backends that
cannot do so remain non-conforming.

**Operational consequence:** The selected assumption determines whether AIP-2
models external dependency operations, one reference kernel, no custody, or a
neutral boundary.

**Solana-specific consequence:** Option 2 permits only architecture-level
analysis of one localnet/devnet reference kernel; it does not select accounts,
PDAs, instructions, token CPIs, framework, or program ID.

**Reversibility:** High before code or deployed accounts. Reassessment is
mandatory before devnet and before any production consideration.

**What the decision blocks:** Before resolution, AIP-2 could not assign
settlement-backend scope or authority. The recorded response removes that
architecture-input blocker only.

**What the decision does not authorize:** No option authorizes a program,
custody implementation, toolchain, tests, deployment, a second backend, or real
value.

**Exact owner response syntax:**

```text
GATE-KERNEL-001: OPTION_2
```

## GATE-AUDIENCE-001

**Title:** Initial audiences.

**Decision question:**

```text
Which audiences should architecture and prototype design assume?
```

**Current status:** Resolved.

**Resolution status:** Resolved.

**Owner response:** `GATE-AUDIENCE-001: TWO_LAYER_AUDIENCE`.

**Resolution date:** 2026-08-27.

**Authority:** Explicit project-owner decision.

**Decision record:**
[owner-decision-record-2026-08-27.md](owner-decision-record-2026-08-27.md).

**Source basis:** The accepted architecture-audience and unvalidated
[target-users and adoption](target-users-and-adoption.md) evidence separates
`FOUNDER_SUPPLIED_EVIDENCE`, `ARCHITECTURAL_RECOMMENDATION`,
`PRODUCT_HYPOTHESIS`, and `UNKNOWN`.

**Recommended response:** `TWO_LAYER_AUDIENCE`.

```text
Technical and educational audience:
Solana developers, reviewers, and service-platform integrators.

Product-discovery audience:
Wallet-tolerant providers and clients who already use prepaid service
packages, credits, blocks, or retainers.
```

Current LuKul users are not the primary MVP cohort. The discovery audience is
not validated. This choice guides terminology and prototype UX only; a public
pilot remains blocked on actual discovery evidence.

**Alternative responses:** `TECHNICAL_ONLY`,
`WALLET_TOLERANT_SERVICE_USERS_ONLY`, `DEFER`, or
`AMEND: <precise replacement audience>`.

**Architectural benefits:** Separates technical review needs from a falsifiable
product-discovery cohort and prevents technical interest from becoming market
evidence.

**Architectural costs:** A two-layer audience requires differentiated language,
quality scenarios, and later discovery evidence.

**Security consequence:** Wallet-tolerant does not imply security competence;
signing, recovery, phishing, and transaction-comprehension risks remain.

**Privacy consequence:** Both audiences must receive explicit public-ledger
linkability and off-chain private-record boundaries.

**Operational consequence:** Prototype support and discovery planning must
record audience-specific comprehension and abandonment evidence.

**Solana-specific consequence:** Architecture may assume wallet-aware technical
review while preserving network, fee, finality, and signing-friction concerns.

**Reversibility:** High before a pilot; later evidence may narrow, replace, or
invalidate either audience.

**What the decision blocks:** Before resolution, AIP-2 stakeholder concerns,
terminology choices, and prototype-oriented quality scenarios lacked an
accepted audience premise. The recorded response removes that premise blocker
only.

**What the decision does not authorize:** It does not validate demand, select a
market, authorize interviews or a pilot, make current LuKul users the cohort,
or authorize implementation.

**Exact owner response syntax:**

```text
GATE-AUDIENCE-001: TWO_LAYER_AUDIENCE
```

## GATE-LUKUL-001

**Title:** LuKul isolation.

**Decision question:**

```text
Should LuKul isolation become a binding architecture boundary?
```

**Current status:** Resolved.

**Resolution status:** Resolved.

**Owner response:** `GATE-LUKUL-001: ACCEPT`.

**Resolution date:** 2026-08-27.

**Authority:** Explicit project-owner decision.

**Decision record:**
[owner-decision-record-2026-08-27.md](owner-decision-record-2026-08-27.md).

**Source basis:** `OWNER_DIRECTIVE` and `REPOSITORY_BASELINE` boundaries in the
[product contract](product-contract.md), repository agent rules, and
[clean-room provenance](../research/clean-room-provenance.md). No LuKul material
was accessed to prepare this recommendation.

**Recommended response:** `ACCEPT`.

The accepted boundary would require:

- no LuKul access during the MVP;
- no LuKul dependency;
- no private LuKul data in this repository;
- no signing on the current LuKul origin;
- no chain outage affecting LuKul core workflows;
- future integration only through a separately authorized, sanitized,
  asynchronous adapter;
- LuKul may propose claim intent but may not release funds; and
- any future status integration is read-only from LuKul's perspective.

**Alternative responses:** `REJECT`, `DEFER`, or
`AMEND: <precise replacement boundary>`.

**Architectural benefits:** Establishes independent operation, a clear trust
boundary, and one-way authority limits before context modelling.

**Architectural costs:** Excludes live integration and requires a future
separately governed asynchronous adapter boundary.

**Security consequence:** Prevents the prototype from importing LuKul
credentials, origins, signing authority, or production dependency risk.

**Privacy consequence:** Keeps private LuKul records, identities, and service
content outside the repository and public settlement system.

**Operational consequence:** LuKul core workflows must remain usable during
BumpBox, Solana, adapter, indexer, or backend outages.

**Solana-specific consequence:** LuKul cannot be a transaction-signing origin,
fund authority, or prerequisite for authoritative chain settlement.

**Reversibility:** The isolation boundary can be revisited only through a later
owner-authorized integration phase with separate security review; current MVP
work remains independent.

**What the decision blocks:** Before resolution, AIP-2 context, trust-boundary,
source-of-truth, and privacy models lacked an accepted LuKul boundary. The
recorded response removes that boundary blocker only.

**What the decision does not authorize:** Acceptance does not authorize LuKul
access, a LuKul adapter, a signing surface, or production integration.

**Exact owner response syntax:**

```text
GATE-LUKUL-001: ACCEPT
```

## GATE-ROLE-001

**Title:** Address-level role assumptions.

**Decision question:**

```text
Which address-level role relationships may AIP-2 assume when producing
the trust and authority model?
```

**Current status:** Resolved.

**Resolution status:** Resolved.

**Owner response:** `GATE-ROLE-001: ACCEPT_RECOMMENDED`.

**Resolution date:** 2026-08-27.

**Authority:** Explicit project-owner decision.

**Decision record:**
[owner-decision-record-2026-08-27.md](owner-decision-record-2026-08-27.md).

**Source basis:** Actor definitions in the accepted
[product contract](product-contract.md), open role decisions in the
[decision register](../decisions/decision-register.md), and the
`ARCHITECTURAL_RECOMMENDATION` below. Exact instruction enforcement remains
unknown and deferred.

**Recommended response:** `ACCEPT_RECOMMENDED`.

```text
client != provider

provider may equal claim_submitter

if claim_submitter differs from provider:
  claim_submitter may propose or cancel eligible claims only
  claim_submitter cannot approve, challenge, resolve, receive principal,
  redirect principal, or obtain administrator powers

resolver != client
resolver != provider
resolver != claim_submitter
resolver != protocol_administrator

protocol_administrator != resolver

address inequality proves only address separation
address inequality does not prove separate beneficial ownership,
independent human control, absence of collusion, or absence of custodial
control
```

**Alternative responses:** `DEFER` or
`AMEND: <complete replacement relationship rules>`.

**Architectural benefits:** Gives AIP-2 a deterministic basis for actor,
authority, and trust-boundary models without deciding instruction mechanics.

**Architectural costs:** Address separation adds operational key and recovery
complexity and cannot establish real-world independence.

**Security consequence:** Removes obvious address-level unilateral release and
resolver/administrator overlap paths while leaving collusion, beneficial
ownership, and key custody as residual risks.

**Privacy consequence:** More addresses may reduce direct role reuse but can
also create linkable transaction relationships; no anonymity is implied.

**Operational consequence:** Later key-management, rotation, recovery, and
deployment governance must account for the separations.

**Solana-specific consequence:** AIP-2 may model signer and authority
relationships only at address level. Exact account constraints and instruction
authorization remain for AIP-3.

**Reversibility:** Moderate before account and instruction design; low after
roles are persisted or deployment authorities are established.

**What the decision blocks:** Before resolution, the AIP-2 authority matrix,
role-separation ADR, and later instruction-authorization model lacked an
approved address-level premise. The response removes the AIP-2 premise blocker,
not the later instruction-enforcement gate.

**What the decision does not authorize:** It does not define instruction
account lists, signer checks, PDA authorities, resolver transitions, principal
movement, or upgrade-authority separation. Upgrade-authority separation remains
a later deployment/governance decision.

**Exact owner response syntax:**

```text
GATE-ROLE-001: ACCEPT_RECOMMENDED
```

## GATE-LICENSE-001

**Title:** Public repository license.

**Decision question:**

```text
Which public license should BumpBox use?
```

**Current status:** Resolved.

**Resolution status:** Resolved.

**Owner response:** `GATE-LICENSE-001: APACHE_2_0`.

**Resolution date:** 2026-08-27.

**Authority:** Explicit project-owner decision.

**Decision record:**
[owner-decision-record-2026-08-27.md](owner-decision-record-2026-08-27.md).

**Decision:** Resolved.

**Realization:** Implemented.

**License file:** [../../LICENSE](../../LICENSE).

**Realization date:** 2026-08-27.

**NOTICE:** Not currently created; revisit when notice-bearing material is
introduced.

**Source basis:** `EXTERNAL_PRIMARY_SOURCE` evidence and limitations recorded
in accepted but unrealized
[ADR-0023](../decisions/ADR-0023-public-license.md), plus the repository's
current unlicensed `REPOSITORY_BASELINE`.

**Options:** `APACHE_2_0`, `MIT`, `NO_LICENSE_FOR_NOW`, or `DEFER`.

**Recommended response:** `APACHE_2_0`.

Apache-2.0 is recommended for prospective protocol, SDK, generated-client, and
integration infrastructure because its official text contains explicit patent-
license terms. MIT is shorter and simpler but does not contain an equally
explicit patent-license section. Public visibility without a license does not
itself grant broad reuse rights. Legal review may still be appropriate. This
gate does not block AIP-2, and no license file is created until a later
authorized realization sprint.

**Alternative responses:** `MIT`, `NO_LICENSE_FOR_NOW`, or `DEFER`.

**Architectural benefits:** An accepted license direction would clarify future
reuse, contribution, generated-artifact, and integration expectations.

**Architectural costs:** Apache-2.0 carries more text and compliance detail;
MIT provides less explicit patent text; no license impedes ordinary open-source
reuse and contribution.

**Security consequence:** A license supplies permissions and conditions, not a
security review, warranty, audit, or production assurance.

**Privacy consequence:** A license decision grants no right to include private
LuKul material, customer data, or secrets and changes no data boundary.

**Operational consequence:** Later realization must add the approved exact
license, assess notices and dependencies, and update contribution and package
guidance.

**Solana-specific consequence:** The choice may govern future program, client,
SDK, and adapter code but does not choose a framework, deployment, or protocol
behavior.

**Reversibility:** Moderate now; materially harder after external contributions,
published packages, or downstream reliance.

**What the decision blocks:** License realization, contribution policy, and
package publication. It does not block AIP-2 documentation.

**What the decision does not authorize:** It does not create `LICENSE` or
`NOTICE`, provide legal advice, license third-party dependencies or trademarks,
invite contributions immediately, or authorize code.

**Exact owner response syntax:**

```text
GATE-LICENSE-001: APACHE_2_0
```

## GATE-AIP2-001

**Title:** AIP-2 authorization.

**Decision question:**

```text
After mandatory prerequisite gates are resolved, may the project begin
AIP-2 architecture documentation?
```

**Current status:** Resolved.

**Resolution status:** Resolved.

**Owner response:** `GATE-AIP2-001: AUTHORIZE_AFTER_GATE_PASS`.

**Resolution date:** 2026-08-27.

**Authority:** Explicit project-owner decision.

**Decision record:**
[owner-decision-record-2026-08-27.md](owner-decision-record-2026-08-27.md).

**Source basis:** This packet and the now-passed
[AIP-2 entry gate](../architecture/aip-2-entry-gate.md) preserve the original
`ARCHITECTURAL_RECOMMENDATION`. The owner decision record supplies the explicit
documentation authorization.

**Recommended response:** `AUTHORIZE_AFTER_GATE_PASS`.

Mandatory prerequisite gates are:

```text
GATE-POSITION-001
GATE-PRODUCT-001
GATE-KERNEL-001
GATE-AUDIENCE-001
GATE-LUKUL-001
GATE-ROLE-001
```

The license gate is not a mandatory AIP-2 prerequisite.

**Alternative responses:** `DO_NOT_AUTHORIZE` or `DEFER`.

**Architectural benefits:** Creates a deterministic transition into bounded
architecture documentation only after its material premises are explicit.

**Architectural costs:** AIP-2 remains blocked when any prerequisite is omitted,
deferred without a narrower scope, ambiguous, or contradictory.

**Security consequence:** AIP-2 may analyse threats and authority but cannot
implement or claim security controls.

**Privacy consequence:** AIP-2 may document privacy and trust boundaries only
within the accepted product and LuKul constraints.

**Operational consequence:** A separate decision-recording sprint must validate
the owner response and record authorization before AIP-2 starts.

**Solana-specific consequence:** Authorization covers context and container
views, not program, account, instruction, PDA, token, framework, or deployment
design.

**Reversibility:** The owner may withhold or narrow authorization; later scope
expansion requires another explicit gate.

**What the decision blocks:** Before resolution, AIP-2 was unauthorized until
the six prerequisites passed and this response was explicitly recorded. Those
documentation blockers are now removed; implementation remains blocked.

**What the decision does not authorize:** It does not authorize toolchain
installation, Anchor initialization, account design, state-machine design,
token custody implementation, program code, a compile-safe skeleton, or a
devnet deployment.

**Exact owner response syntax:**

```text
GATE-AIP2-001: AUTHORIZE_AFTER_GATE_PASS
```

## Source basis and decision dependencies

- [ADR-0000: Project identity and positioning](../decisions/ADR-0000-project-identity-and-positioning.md)
- [ADR-0021: Reference-kernel strategy](../decisions/ADR-0021-reference-kernel-strategy.md)
- [ADR-0022: Public branding](../decisions/ADR-0022-public-branding.md)
- [Product contract](product-contract.md)
- [Target users and adoption](target-users-and-adoption.md)
- [MVP and non-goals](mvp-and-non-goals.md)
- [Differentiation analysis](../research/differentiation-analysis.md)
- [Settlement-backend conformance](../research/settlement-backend-conformance.md)
- [Open owner questions](../decisions/open-questions.md)

## Copy-paste owner response template

This template is preserved as the exact response syntax reviewed by the owner.
The eight responses are now recorded above. In any future packet, an omitted
gate remains unresolved until an authorized decision-recording sprint validates
and records it.

```text
GATE-POSITION-001: ACCEPT | REJECT | DEFER | AMEND: <replacement>

GATE-PRODUCT-001: ACCEPT | REJECT | DEFER | AMEND: <replacement>

GATE-KERNEL-001: OPTION_1 | OPTION_2 | OPTION_3 | OPTION_4 | OPTION_5 |
DEFER | AMEND: <replacement>

GATE-AUDIENCE-001: TWO_LAYER_AUDIENCE | TECHNICAL_ONLY |
WALLET_TOLERANT_SERVICE_USERS_ONLY | DEFER | AMEND: <replacement>

GATE-LUKUL-001: ACCEPT | REJECT | DEFER | AMEND: <replacement>

GATE-ROLE-001: ACCEPT_RECOMMENDED | DEFER | AMEND: <complete rules>

GATE-LICENSE-001: APACHE_2_0 | MIT | NO_LICENSE_FOR_NOW | DEFER

GATE-AIP2-001: AUTHORIZE_AFTER_GATE_PASS | DO_NOT_AUTHORIZE | DEFER
```
