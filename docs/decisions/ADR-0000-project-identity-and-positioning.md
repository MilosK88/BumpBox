---
adr_id: ADR-0000
title: Project identity and positioning
decision_status: proposed
realization_status: designed
delivery_horizon: mvp
assurance_status: prototype_only
decision_owner: project_owner
date_proposed: 2026-08-27
date_decided: null
approval_evidence: null
supersedes: null
superseded_by: null
related_questions:
  - OQ-NAME-001
  - OQ-NAME-002
  - OQ-NAME-003
---

# ADR-0000: Project Identity and Positioning

## Decision summary

Recommend a narrow service-delivery claim orchestration and settlement-policy
positioning for BumpBox, paired with Package Vault as an independent Solana
reference settlement kernel. BumpBox is accepted separately as the current name
under ADR-0022; the positioning and Package Vault recommendations in this ADR
remain proposed and are not owner-accepted.

## Context

Generic escrow, milestone settlement, and optimistic work settlement have prior
art. A broad protocol claim would obscure the product-specific problem and risk
unsupported differentiation language.

ServiceProof is retained only as a historical architecture codename and source
context. It is not the current repository or product name.

BumpEnclave was the first repository working name and is retained here only as
historical decision context. The owner superseded that working name with
BumpBox through accepted [ADR-0022](ADR-0022-public-branding.md).

BumpBox aims to minimize unnecessary service-delivery disclosure while
coordinating claims and settlement policy. On-chain addresses, amounts, timing,
and relationships remain public and potentially linkable. Product communication
must not imply a trusted execution environment, secure hardware enclave, or
confidential on-chain execution.

Current LuKul users are not the MVP adoption cohort because fewer than 10% are
expected to accept wallet friction. Agents MUST NOT access LuKul source code,
databases, production systems, origins, secrets, customer records, private
identifiers, or private service data in this repository or during the MVP.
LuKul remains independent and outside this repository.

## Decision question

What product and architecture boundary should BumpBox use while preserving
independent settlement evidence and avoiding unsupported public claims?

## Scope

This ADR covers public positioning, the relationship to Package Vault, the MVP
adoption boundary, the LuKul boundary, and novelty language. ADR-0022 separately
governs the accepted current project and repository name.

## Out of scope

This ADR does not select a license, complete legal or market name clearance,
finalize Package Vault branding, select a program framework, token authority,
account layout, resolver powers, deployment model, or production posture.

## Architectural drivers

- Make the service-delivery claim and settlement-policy problem explicit.
- Preserve a backend seam and an independently testable reference kernel.
- Minimize unnecessary disclosure without implying unavailable confidentiality.
- Avoid dependence on an adoption cohort that is expected to reject wallet
  friction.
- Keep clean-room provenance and prior-art review auditable.
- Keep the educational prototype narrow enough for rigorous state and security
  analysis.

## Binding constraints

- The project is an educational localnet/devnet prototype only.
- No mainnet, real money, real customer data, production wallet, speculative
  economics, staking, yield, token sale, NFT, or DAO behavior is permitted.
- A later initial implementation is constrained to fixed equally priced service
  units, one unresolved claim per agreement, bilateral and optimistic
  confirmation only, zero protocol fee in v1, a standard SPL test token, a
  dedicated resolver, and no attested mode in v1.
- No LuKul source code, database, production system, origin, secret, customer
  record, private identifier, or private service data may be accessed in this
  repository or during the MVP.
- No comparable implementation expression may be copied.
- No novelty claim may be made before the prior-art sprint is reviewed.

## Assumptions

- A narrow claim/policy layer has a clearer product boundary than a broad escrow
  protocol.
- Package Vault can remain independently specified and tested as a reference
  settlement kernel.
- Future adopters, if any, can interact through wallet-native flows without
  using current LuKul systems.
- Production naming diligence and prior-art review remain outstanding.

## Credible options

1. Continue as a broad generic escrow protocol.
2. Build only an adapter against an existing settlement protocol.
3. Build a narrow claim/policy layer plus an independent reference kernel.

## Evaluation criteria

- Fit to the service-delivery claim problem.
- Differentiation without unsupported novelty language.
- Clean separation of policy from settlement mechanics.
- Ability to test invariants independently.
- Dependency and governance risk.
- MVP scope and reversibility.
- Compatibility with a future sanitized asynchronous adapter.

## Option analysis

| Option | Strengths | Weaknesses and risks | Assessment |
| --- | --- | --- | --- |
| Broad generic escrow protocol | Direct control over all mechanics; superficially broad reuse | Crowded prior art; weak product focus; larger state, security, and public-claim surface | Not recommended |
| Adapter only against an existing settlement protocol | Smaller on-chain scope; may reduce implementation work | Makes the product dependent on external semantics, upgrade policy, availability, and feature fit; weak independent reference evidence | Credible future backend option, not recommended as the sole architecture |
| Narrow claim/policy layer plus independent reference kernel | Aligns scope to delivery claims; keeps settlement boundary explicit; supports independent invariant tests and backend comparison | Requires both a policy layer and a carefully bounded kernel; risks accidental coupling without a strong interface contract | Recommended, subject to owner approval |

## Decision

Recommend option 3. BumpBox is the accepted current name under ADR-0022. This
ADR recommends that the BumpBox product layer use the delivery-claim
orchestration and settlement-policy positioning and that Package Vault remain a
provisional independent Solana reference settlement kernel, not a claim that
the project invented generic escrow.

The positioning and reference-kernel recommendation is not accepted. Accepting
BumpBox as the current name does not accept this ADR. Legal and market name
clearance remains open under OQ-NAME-003, and public differentiation language
remains blocked until the prior-art sprint is reviewed.

## Normative consequences

If accepted:

- BumpBox specifications MUST distinguish claim/policy responsibilities
  from settlement-backend responsibilities.
- Package Vault MUST remain independently testable and MUST NOT absorb private
  adapter or product data.
- Product text MUST NOT describe BumpBox as a new generic escrow primitive.
- Product text MUST NOT imply that BumpBox is a TEE, hardware-isolated
  execution environment, or confidential-execution system.
- Privacy text MUST disclose public and potentially linkable chain metadata.
- LuKul integration MUST remain future, sanitized, asynchronous, and read-only
  on the status-consumer side. It MUST require a separate owner-authorized
  integration phase, a separate security review, and an explicit boundary that
  keeps LuKul independently usable.
- No novelty language MAY be approved before recorded prior-art review and owner
  sign-off.

## Positive consequences

- Product scope matches the claim and policy problem.
- Settlement invariants can be reviewed without a private integration.
- A future alternate backend can be evaluated through an explicit seam.
- Public limitations are visible early.

## Negative consequences and accepted trade-offs

- Two named architectural responsibilities require careful boundary governance.
- The public name still requires legal and market diligence, and “Box” may be
  misunderstood as a custody or storage assurance.
- The project does not inherit adoption from current LuKul users.
- Avoiding broad claims may make early positioning less dramatic but more
  supportable.

## Security and privacy impact

The design minimizes service details placed on chain but does not hide wallet
addresses, token amounts, timing, or transaction relationships. Commitments may
reduce direct disclosure while remaining correlatable metadata. No secret or
private LuKul data may enter the kernel, adapter contract, examples, or tests.

Package Vault and the claim layer will require separate trust-boundary, role,
authority, liveness, and accounting analyses before implementation.

## Operational impact

The repository must remain usable without LuKul availability. Package Vault
tests, when authorized, must be runnable independently. Adapter outages or
retries must not become an implicit source of on-chain truth.

## Compatibility and migration

The boundary should permit an alternate settlement backend through a versioned
contract. Renaming before public packages, programs, or persistent accounts
exist is relatively low cost. Renaming after those artifacts exist will require
a migration ADR.

## Reversibility and exit strategy

The proposed positioning is reversible before public launch. The architecture
should preserve a backend interface so Package Vault can remain a reference,
be replaced, or be used only for conformance without changing claim semantics.

## Verification and fitness functions

- Every product summary includes prototype, confidentiality, and public-metadata
  limitations.
- A future context/container model assigns each responsibility to exactly one of
  BumpBox, Package Vault, an adapter, a client, or an external actor.
- Package Vault conformance tests run without LuKul or private inputs.
- Repository scans find no unsupported novelty language or copied comparable
  expression.
- Owner approval evidence is linked before `decision_status` changes.

## Residual risks

- “Box” may be misunderstood as insured, private, or regulated custody despite
  explicit limitations.
- The Package Vault boundary may leak policy concerns without ADR-0006.
- Prior-art review may require different positioning.
- Wallet friction may constrain adoption beyond the MVP assumptions.

## Deferred decisions

- [ADR-0022](ADR-0022-public-branding.md), accepted current branding and
  historical-name treatment.
- [OQ-NAME-003](open-questions.md#oq-name-003-bumpbox-legal-and-market-name-clearance)
- ADR-0006 protocol versus settlement-backend boundary
- ADR-0015 adapter and idempotency contract

## Review triggers

- Owner positioning decision or a change to the accepted branding decision.
- Completed prior-art sprint.
- Selection of an external settlement backend.
- Any proposal for confidential computation, attestation, current LuKul access,
  mainnet, real value, customer data, or production.
- Creation of public packages, deployed addresses, or domains using the name.

## References

- [Repository baseline](../../README.md)
- [ADR-0022: Current project and repository name](ADR-0022-public-branding.md)
- [Clean-room provenance](../research/clean-room-provenance.md)
- [Decision register](decision-register.md)
- [Open questions](open-questions.md)
