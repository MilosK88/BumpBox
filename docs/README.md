# Documentation Map

This index defines how BumpBox documentation is organized during the
documentation-led phase and how later artifacts will relate to one another.

## Artifact classes

| Artifact class | Purpose | Current source |
| --- | --- | --- |
| Product baseline | Defines the accepted current name and the proposed problem boundary, users, exclusions, and prototype positioning. | [Repository README](../README.md), [ADR-0000](decisions/ADR-0000-project-identity-and-positioning.md), and [ADR-0022](decisions/ADR-0022-public-branding.md) |
| Owner-decision packet — proposed decision input | Presents explicit owner options, recommendations, consequences, and response syntax without recording acceptance. | [AIP-1B.3 owner-decision gates](product/owner-decision-gates.md) |
| Architecture specification | States the current system structure, behavior, trust boundaries, data ownership, and quality constraints. | [Architecture documentation standard](architecture/README.md); detailed specifications are future work. |
| Phase-entry gate — proposed architecture authorization gate | Defines the deterministic pass, block, and scope conditions for later AIP-2 documentation without authorizing it. | [AIP-2 entry gate](architecture/aip-2-entry-gate.md) |
| Architecture Decision Records | Preserve the context, options, decision status, consequences, and owner approval history for significant choices. | [ADR governance](decisions/README.md), [decision register](decisions/decision-register.md), and [open questions](decisions/open-questions.md) |
| License ADR — proposed decision history | Compares public-license options and records a recommendation for owner review without selecting or realizing a license. | [ADR-0023](decisions/ADR-0023-public-license.md) |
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
- Review [open owner questions](decisions/open-questions.md) before selecting a
  license, positioning, production naming posture, toolchain, filesystem
  strategy, or reporting channel.
- Preserve [clean-room provenance](research/clean-room-provenance.md) in all
  research and implementation phases.

## Proposed product documents

- [Product index](product/README.md) is the navigation and authority map for the
  proposed product corpus.
- [Product contract](product/product-contract.md) is the proposed normative
  product baseline; it has no implementation authority.
- [Target users and adoption](product/target-users-and-adoption.md) records
  informative evidence, product hypotheses, unknowns, and future discovery.
- [MVP and non-goals](product/mvp-and-non-goals.md) is the proposed product-scope
  boundary.
- [Terminology](product/terminology.md) is the proposed vocabulary authority.

These product artifacts remain proposed. They do not change the classifications
or authority of architecture specifications, ADRs, research, security guidance,
or future implementation evidence.

The current BumpBox project and repository name is accepted separately in
[ADR-0022](decisions/ADR-0022-public-branding.md). That branding decision does
not accept the proposed product contract, target cohort, positioning, or
reference-kernel strategy and makes no legal name-clearance claim.

## Current AIP-1B.1 evidence and proposal

- [Prior-art register](research/prior-art-register.md) records public research
  evidence, source conflicts, and evidence gaps.
- [Settlement-backend conformance](research/settlement-backend-conformance.md)
  compares public interfaces with candidate fund-critical requirements.
- [Differentiation analysis](research/differentiation-analysis.md) separates
  established implementation prior art from provisional scope differentiation.
- [ADR-0021: Reference-kernel strategy](decisions/ADR-0021-reference-kernel-strategy.md)
  preserves proposed decision history and a recommendation for owner review.

The three research artifacts are informative evidence. ADR-0021 remains
`proposed`; none of these documents is accepted architecture, a current
normative protocol specification, or implementation evidence.
