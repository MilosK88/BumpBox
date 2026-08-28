---
id: ADR-NNNN
title: <decision title>
decision_status: proposed
realization_status: not_started
delivery_horizon: mvp
assurance_status: prototype_only
date: YYYY-MM-DD
deciders:
  - project-owner
authors: []
reviewers: []
---

`deciders` is always list-valued and may name one or more decision
authorities. `decision_status` and `realization_status` remain separate
dimensions. Authoring or review does not imply decision authority, and
metadata normalization does not alter decision history.

# ADR-NNNN: Short Decision Title

## Decision summary

State the recommendation or owner-approved decision in two or three sentences.
For a proposed ADR, say explicitly that the recommendation is not accepted.

## Context

Describe the forces that make the decision necessary and the facts already
established by authoritative sources.

## Decision question

Write one answerable question. If the ADR contains more than one significant
question, split it.

## Scope

List what this decision governs.

## Out of scope

List adjacent matters that this ADR deliberately does not decide.

## Architectural drivers

Record the quality attributes, stakeholder needs, risks, and constraints that
differentiate the options.

## Binding constraints

List requirements that no credible option may violate.

## Assumptions

State each assumption so a later review can detect when it stops being true.

## Credible options

Name each viable option without treating the recommendation as inevitable.

## Evaluation criteria

Define how options will be compared, including evidence and weighting where
useful.

## Option analysis

Evaluate every credible option against every criterion. Record uncertainty,
conflicting evidence, and disqualifying constraints.

## Decision

For `proposed`, record the recommendation and required approval evidence. For
`accepted`, record the owner's explicit approval and date. Do not infer approval
from implementation or silence.

## Normative consequences

List the requirements that become binding if the decision is accepted, using
MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY consistently.

## Positive consequences

Record expected benefits and how they will be observed.

## Negative consequences and accepted trade-offs

Record cost, complexity, limitations, and deliberately accepted disadvantages.

## Security and privacy impact

Describe trust boundaries, authorities, public metadata, sensitive data,
abuse cases, mitigations, and residual exposure.

## Operational impact

Describe build, release, observability, support, recovery, and environment
effects.

## Compatibility and migration

Identify affected versions, consumers, transition steps, coexistence, and data
or interface migration.

## Reversibility and exit strategy

State the cost of reversal, preserved seams, rollback conditions, and the path
to a replacement.

## Verification and fitness functions

Define review checks, tests, measurable scenarios, and evidence required to
move `realization_status` or `assurance_status`.

## Residual risks

List risks remaining after the decision and assign an accountable owner or
follow-up question.

## Deferred decisions

Link stable open-question IDs or future ADRs. Do not silently decide them here.

## Review triggers

List concrete events that require this ADR to be reconsidered.

## References

For every external finding include source title, official URL, access date,
supported conclusion, and uncertainty or conflict. Attribute standards and
keep quotations minimal.
