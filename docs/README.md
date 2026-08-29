# Documentation Map

This index defines how BumpBox documentation is organized during the
documentation-led phase and how later artifacts will relate to one another.

## Artifact classes

| Artifact class | Purpose | Current source |
| --- | --- | --- |
| Product baseline | Defines the accepted current name, positioning, AIP-2 product input, architecture audiences, exclusions, and prototype boundaries. | [Repository README](../README.md), accepted [product contract](product/product-contract.md), [ADR-0000](decisions/ADR-0000-project-identity-and-positioning.md), and [ADR-0022](decisions/ADR-0022-public-branding.md) |
| Accepted owner decision record | Records the eight exact owner responses, accepted meanings, and documentation-only authorization boundary. | [Owner decision record — 2026-08-27](product/owner-decision-record-2026-08-27.md) |
| Owner-decision packet — resolved decision analysis | Preserves explicit owner options, recommendations, consequences, non-authorizations, response syntax, and resolution blocks. | [AIP-1B.3 owner-decision gates](product/owner-decision-gates.md) |
| Architecture specification | States the current system structure, behavior, trust boundaries, data ownership, and quality constraints. | [Architecture documentation standard](architecture/README.md); detailed specifications are future work. |
| System-context specification — proposed architecture specification for the logical system boundary and C4 context | Defines the proposed system of interest, context relationships, boundary inventory, candidate-container disposition, and failure independence. It is not owner-accepted and authorizes no implementation. | [System context](architecture/system-context.md) |
| Stakeholder specification — proposed architecture specification for stakeholders and their concerns | Defines the proposed stakeholder catalogue, concerns, context-level powers and prohibitions, trust limitations, and required views. It is not owner-accepted and authorizes no implementation. | [Stakeholders and concerns](architecture/stakeholders-and-concerns.md) |
| Source-of-truth specification — proposed architecture specification and proposed authority for material facts, responsibility ownership, status vocabulary, and reconciliation principles | Assigns lifecycle-specific authority, separates authoritative and derived state, and defines context-level conflict and failure handling. It is not owner-accepted and authorizes no implementation. | [Source-of-truth matrix](architecture/source-of-truth-matrix.md) |
| On-chain/off-chain specification — proposed architecture specification and proposed authority for field classifications, data flows, public exposure, logging, fixtures, and retention | Defines the proposed public, private, secret, opaque, commitment-only, and prohibited data boundary. It is not owner-accepted and authorizes no implementation. | [On-chain/off-chain boundary](architecture/onchain-offchain-boundary.md) |
| Trust-model specification — proposed architecture specification and proposed authority for trust vocabulary, protected assets, trust zones, trust boundaries, privileged actors, and abuse cases | Defines context-level trust and compromise boundaries without selecting program, custody, deployment, or production mechanisms. It remains proposed pending AIP-2C and authorizes no implementation. | [Trust model](architecture/trust-model.md) |
| Authority-matrix specification — proposed architecture specification and proposed authority for logical roles, protected actions, role/action permissions, negative authorities, overlap, and authority lifecycle | Classifies all 960 role/action cells and financial discretion without defining exact instruction enforcement. It remains proposed pending AIP-2C and authorizes no implementation. | [Authority matrix](architecture/authority-matrix.md) |
| Quality-attribute specification — proposed architecture specification and proposed authority for quality vocabulary, quality scenarios, response measures, architecture fitness functions, traceability, coverage, AIP-2 completion criteria, and proposed AIP-2C gates | Defines 81 proposed scenarios and 40 not-executed fitness functions. Owner acceptance remains pending AIP-2C, verification remains not executed, and implementation authority remains none. | [Quality-attribute scenarios](architecture/quality-attribute-scenarios.md) |
| ADR-0006 — proposed decision history for the BumpBox, Package Vault, private-source, adapter, and derived-system boundary | Records five boundary options, recommends the layered option, and leaves the AIP-2C owner gate pending. It does not accept the recommendation or authorize implementation. | [ADR-0006](decisions/ADR-0006-protocol-and-backend-boundary.md) |
| ADR-0007 — proposed decision history for role separation, capability boundaries, controller limitations, and minimum address guards | Records five role-separation options, recommends the logical-role option, and leaves the AIP-2C owner gate pending. It does not accept the recommendation or authorize implementation. | [ADR-0007](decisions/ADR-0007-role-separation.md) |
| Phase-entry gate — passed documentation gate | Records the deterministic `PASS` conditions and authorizes AIP-2 documentation without authorizing implementation. | [AIP-2 entry gate](architecture/aip-2-entry-gate.md) |
| Architecture Decision Records | Preserve the context, options, decision status, consequences, and owner approval history for significant choices. | [ADR governance](decisions/README.md), [decision register](decisions/decision-register.md), and [open questions](decisions/open-questions.md) |
| Realized repository license | Provides the current Apache License 2.0 legal artifact; it does not imply project-specific legal review or license third-party material or BumpBox branding. | [LICENSE](../LICENSE) |
| License ADR — accepted and implemented decision history | Records the Apache-2.0 selection, realization evidence, limitations, and future reassessment triggers. | [ADR-0023](decisions/ADR-0023-public-license.md) |
| Security and privacy | Defines supported environments, prohibited data, threat assumptions, disclosure boundaries, and reporting expectations. | [Security policy](../SECURITY.md); detailed threat and privacy models are future work. |
| Integration contracts | Define versioned messages, idempotency, data minimization, ownership, failure handling, and reconciliation at system boundaries. | Designed-not-implemented; the LuKul boundary remains future-only and sanitized. |
| Operational documentation | Defines approved environments, release controls, observability, recovery, incident handling, and production gates. | Production-blocked and future work. |
| Implementation evidence | Connects requirements and decisions to tests, generated reports, compatibility results, and fitness-function outcomes. | Not started because implementation is not authorized in this phase. |

## Meaning of documentation

| Kind | Meaning | Authority |
| --- | --- | --- |
| Normative specification | States what the current system or process MUST, MUST NOT, SHOULD, SHOULD NOT, or MAY do. | Authoritative for current behavior within its declared scope. |
| Informative explanation | Adds rationale, examples, orientation, or non-binding guidance. | Helpful context; it cannot override normative text. |
| Decision history | Records why a significant option was proposed, accepted, rejected, or superseded at a point in time. | Authoritative for decision history, not automatically for the current specification. |
| Executable verification | Tests or automated fitness functions that demonstrate whether selected normative requirements hold. | Evidence of the exercised behavior; it does not silently redefine the requirement. |

When artifacts disagree, do not reconcile them by assumption. Identify the
authoritative source for the fact, record the inconsistency, and stop at an
owner decision gate when the resolution would change architecture.

## Governance entry points

- Use the [architecture standard](architecture/README.md) for viewpoints,
  source-of-truth rules, status labels, and traceability.
- Use the [ADR process](decisions/README.md) and
  [ADR template](decisions/template.md) for significant decisions.
- Review the [decision register](decisions/decision-register.md) before starting
  a bounded phase.
- Review [open owner questions](decisions/open-questions.md) before acting on a
  resolved choice or selecting an unresolved production naming posture,
  toolchain, filesystem strategy, protocol mechanism, or reporting channel.
- Preserve [clean-room provenance](research/clean-room-provenance.md) in all
  research and implementation phases.

## Product documents

- [Product index](product/README.md) is the navigation and authority map for the
  product corpus.
- [Owner decision record — 2026-08-27](product/owner-decision-record-2026-08-27.md)
  is the accepted owner decision record and documentation-only authorization.
- [Product contract](product/product-contract.md) is the accepted normative
  product input for AIP-2; it has no implementation authority.
- [Target users and adoption](product/target-users-and-adoption.md) records
  informative evidence, product hypotheses, unknowns, and future discovery.
- [MVP and non-goals](product/mvp-and-non-goals.md) is the accepted AIP-2
  product-scope boundary; its first implementation slice remains unauthorized.
- [Terminology](product/terminology.md) is the accepted vocabulary authority for
  AIP-2.

The contract, MVP/non-goals, and terminology are accepted for AIP-2. The
target-user document records an accepted architecture audience plus unvalidated
evidence. None changes the classifications or authority of research, security
guidance, or future implementation evidence, and none authorizes implementation.

The current BumpBox project and repository name is accepted separately in
[ADR-0022](decisions/ADR-0022-public-branding.md). ADR-0000, ADR-0021, and the
product inputs were accepted through the owner decision record; those decisions
make no legal name-clearance, market-validation, or implementation claim.

## Current AIP-1B.1 evidence and accepted strategy

- [Prior-art register](research/prior-art-register.md) records public research
  evidence, source conflicts, and evidence gaps.
- [Settlement-backend conformance](research/settlement-backend-conformance.md)
  compares public interfaces with candidate fund-critical requirements.
- [Differentiation analysis](research/differentiation-analysis.md) separates
  established implementation prior art from provisional scope differentiation.
- [ADR-0021: Reference-kernel strategy](decisions/ADR-0021-reference-kernel-strategy.md)
  preserves accepted decision history; realization has not started.

The three research artifacts remain informative evidence. ADR-0021 accepts one
minimal reference-kernel strategy for architecture only. None of these documents
is a current normative protocol specification or implementation evidence. The
[system context](architecture/system-context.md),
[stakeholder specification](architecture/stakeholders-and-concerns.md),
[source-of-truth matrix](architecture/source-of-truth-matrix.md),
[on-chain/off-chain boundary](architecture/onchain-offchain-boundary.md),
[trust model](architecture/trust-model.md),
[authority matrix](architecture/authority-matrix.md),
[quality-attribute scenarios](architecture/quality-attribute-scenarios.md),
[ADR-0006](decisions/ADR-0006-protocol-and-backend-boundary.md), and
[ADR-0007](decisions/ADR-0007-role-separation.md) are proposed AIP-2 artifacts
awaiting AIP-2C owner acceptance. Quality verification is not executed and
none authorizes implementation; exact state, custody, commitment, technology,
and implementation decisions remain later work.
