Artifact class: Product documentation authority map
Status: Proposed
Owner acceptance: Pending
Delivery horizon: MVP
Assurance: Prototype only; security unreviewed; legally unreviewed; production blocked
Implementation authority: None
Last updated: 2026-08-27

# Product Documentation

Uppercase normative terms describe the proposed product contract. They become
binding implementation requirements only after explicit owner acceptance and
linkage to accepted architecture decisions.

## Purpose

This corpus organizes the proposed product problem, product promise, target-user
evidence and hypotheses, MVP boundary, non-goals, terminology, and owner gates.
It is intended to give later architecture work a traceable product input without
selecting program mechanics or implying product-market validation.

## Current status

All substantive product documents are proposed. They do not authorize program,
application, adapter, indexer, deployment, or toolchain implementation.

The [owner-decision packet](owner-decision-gates.md) is the current packet for
project-owner decisions. It presents recommendations and exact response syntax;
it does not itself record acceptance. Product documents remain proposed until a
later authorized decision-recording sprint validates and records an explicit
owner response.

- ADR-0000 remains proposed.
- ADR-0021 remains proposed.
- The initial product-discovery cohort remains unresolved.
- BumpBox is the accepted current project and repository name under
  [ADR-0022](../decisions/ADR-0022-public-branding.md); legal and market name
  clearance remains incomplete.
- Package Vault remains a provisional component codename.
- The repository remains unlicensed for public reuse.

## Artifact authority

| Artifact | Role | Authority and limitation |
| --- | --- | --- |
| [Owner-decision gates](owner-decision-gates.md) | Proposed owner-decision packet | Presents product, backend, audience, boundary, role, license, and AIP-2 authorization options. Recommendations are not acceptance and supply no implementation authority. |
| [Product contract](product-contract.md) | Proposed normative product-requirement source | Defines the proposed problem, promise, responsibility boundary, requirements, invariants, and owner gates. It does not define implementation mechanics. |
| [Target users and adoption](target-users-and-adoption.md) | Informative evidence, hypotheses, and discovery planning | Classifies what is known, hypothesized, and unknown. It cannot establish demand or select a cohort. |
| [MVP and non-goals](mvp-and-non-goals.md) | Proposed scope boundary | Defines proposed MVP outcomes, the first implementation slice boundary, exclusions, stretch work, and future work. |
| [Terminology](terminology.md) | Proposed vocabulary authority | Defines preferred product meanings and prohibited or misleading alternatives. Architecture may add technical precision without silently changing product meaning. |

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
- [ADR-0000](../decisions/ADR-0000-project-identity-and-positioning.md) — proposed
  identity and positioning history.
- [ADR-0021](../decisions/ADR-0021-reference-kernel-strategy.md) — proposed
  reference-kernel strategy history.
- [ADR-0022](../decisions/ADR-0022-public-branding.md) — accepted current project
  and repository branding; it does not accept this product corpus.
- [Open owner questions](../decisions/open-questions.md) — unresolved decisions
  that prevent product or architecture acceptance.

## Source basis and decision dependencies

This authority map is derived from the repository governance model, the
proposed ADRs, committed AIP-1B.1 research, and the AIP-1B.2 owner directives.
It depends on owner disposition of ADR-0000, ADR-0021,
[OQ-PRODUCT-001](../decisions/open-questions.md#oq-product-001-initial-product-discovery-cohort),
and
[OQ-VALIDATION-001](../decisions/open-questions.md#oq-validation-001-minimum-discovery-evidence).
The current BumpBox name is already decided under ADR-0022, while production
naming diligence remains open under OQ-NAME-003.
