Artifact class: Product documentation authority map
Status: Accepted architecture inputs with unvalidated product evidence
Owner acceptance: Recorded on 2026-08-27
Delivery horizon: MVP
Assurance: Prototype only; security unreviewed; legally unreviewed; production blocked
Implementation authority: None
Last updated: 2026-08-27

# Product Documentation

Uppercase normative terms describe accepted product inputs for AIP-2. They do
not authorize implementation.

## Purpose

This corpus organizes the accepted architecture-level product problem, product
promise, target-user evidence and hypotheses, MVP boundary, non-goals,
terminology, and owner gates.
It is intended to give later architecture work a traceable product input without
selecting program mechanics or implying product-market validation.

## Current status

The product contract, MVP/non-goals, and terminology are accepted inputs for
AIP-2. The two-layer audience assumption is accepted for architecture use only;
market validation is absent. No product artifact authorizes program,
application, adapter, indexer, deployment, or toolchain implementation.

The [owner-decision packet](owner-decision-gates.md) preserves the complete
decision analysis and exact response syntax. Its eight gates are resolved by the
accepted [owner decision record](owner-decision-record-2026-08-27.md).

- ADR-0000 is accepted and designed.
- ADR-0021 is accepted; realization has not started.
- The two-layer audience assumption is accepted for architecture use, while
  discovery evidence and market validation remain unresolved.
- BumpBox is the accepted current project and repository name under
  [ADR-0022](../decisions/ADR-0022-public-branding.md); legal and market name
  clearance remains incomplete.
- Package Vault remains a provisional component codename.
- Apache License 2.0 is selected and realized through the repository
  [LICENSE](../../LICENSE) under ADR-0023. Project-specific legal review,
  third-party licensing, trademark rights, and contribution governance remain
  separate.

## Artifact authority

| Artifact | Role | Authority and limitation |
| --- | --- | --- |
| [Owner decision record — 2026-08-27](owner-decision-record-2026-08-27.md) | Accepted owner decision record | Records the eight exact owner responses and authorizes AIP-2 documentation only. |
| [Owner-decision gates](owner-decision-gates.md) | Resolved decision analysis | Preserves product, backend, audience, boundary, role, license, and AIP-2 options, consequences, non-authorizations, and response syntax. |
| [Product contract](product-contract.md) | Accepted normative AIP-2 product input | Defines the accepted problem, promise, responsibility boundary, requirements, and invariants without implementation mechanics. |
| [Target users and adoption](target-users-and-adoption.md) | Accepted architecture audience plus informative evidence | Records the two-layer architecture assumption while keeping hypotheses, discovery, and market validation unestablished. |
| [MVP and non-goals](mvp-and-non-goals.md) | Accepted AIP-2 scope boundary | Defines accepted architecture scope, the unchanged and unauthorized first implementation slice, exclusions, stretch work, and future work. |
| [Terminology](terminology.md) | Accepted AIP-2 vocabulary authority | Defines current product meanings and prohibited or misleading alternatives without accepting implementation. |

ADRs preserve why a major choice is proposed and the evidence required for an
owner decision. Later architecture specifications will define how owner-accepted
requirements are realized. Later executable tests will demonstrate conformance
to selected normative requirements. Product documents do not define program
data structures, transaction call signatures, address derivation, serialization,
or package topology.

## Related evidence and decisions

- [Prior-art register](../research/prior-art-register.md) — informative public
  research evidence and source conflicts.
- [Settlement-backend conformance](../research/settlement-backend-conformance.md)
  — informative comparison against candidate fund-critical criteria.
- [Differentiation analysis](../research/differentiation-analysis.md) —
  informative scope differentiation and pivot thresholds.
- [ADR-0000](../decisions/ADR-0000-project-identity-and-positioning.md) — accepted
  positioning history, designed at product-boundary level.
- [ADR-0021](../decisions/ADR-0021-reference-kernel-strategy.md) — accepted
  reference-kernel strategy history; realization not started.
- [ADR-0022](../decisions/ADR-0022-public-branding.md) — accepted current project
  and repository branding; the product corpus is accepted separately through
  the owner decision record.
- [ADR-0023](../decisions/ADR-0023-public-license.md) — accepted Apache-2.0
  selection and implemented repository-license realization.
- [Open owner questions](../decisions/open-questions.md) — unresolved technical,
  validation, naming, and implementation decisions plus resolved decisions with
  their remaining limitations.

## Source basis and decision dependencies

This authority map is derived from repository governance, accepted ADR-0000,
accepted ADR-0021, accepted branding ADR-0022, the accepted owner decision
record, committed AIP-1B.1 research, and the AIP-1B.2 owner directives.
[OQ-PRODUCT-001](../decisions/open-questions.md#oq-product-001-initial-product-discovery-cohort)
is resolved for AIP-2 architecture only, while
[OQ-VALIDATION-001](../decisions/open-questions.md#oq-validation-001-minimum-discovery-evidence)
and production naming diligence remain open. Program implementation remains
unauthorized.
