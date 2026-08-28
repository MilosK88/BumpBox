# Architecture Decision Record Governance

ADRs preserve reviewable decision history. A proposed ADR is a recommendation,
not approval. Only the designated owner may move a decision to `accepted`.

## When an ADR is required

Create an ADR for a decision that materially affects one or more of:

- product positioning, system scope, or a protocol boundary;
- trust, authority, privacy, security, legal posture, or public claims;
- state machines, account models, asset custody, liveness, or recovery;
- external interfaces, compatibility, versioning, or migration;
- toolchain, framework, dependency baseline, build, test, or deployment model;
- operational cost, availability, observability, or production gates; or
- a choice that is expensive, risky, or difficult to reverse.

Routine implementation details that do not alter these concerns MAY be recorded
in the current specification or code review instead.

## Required metadata dimensions

Every ADR MUST declare each dimension independently:

```yaml
decision_status: proposed | accepted | rejected | superseded
realization_status: not_started | designed | implementing | implemented | verified
delivery_horizon: mvp | stretch | future
assurance_status: prototype_only | security_unreviewed | legally_unreviewed | production_blocked | production_approved
```

- `decision_status` records owner disposition.
- `realization_status` records how far the selected design has been realized.
- `delivery_horizon` records intended delivery timing.
- `assurance_status` records the permitted assurance and operating boundary.

No value in one dimension implies a value in another. In particular,
`implemented` does not mean `accepted`, `verified`, or `production_approved`.

## Canonical ADR metadata

New ADRs MUST use this canonical schema:

```yaml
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
```

Mandatory fields are `id`, `title`, `decision_status`,
`realization_status`, `delivery_horizon`, `assurance_status`, `date`, and
`deciders`. Optional list-valued fields are `authors` and `reviewers`.

`deciders` MUST be a list even when it contains one entry, and
`project-owner` is the current canonical owner identifier. `authors` and
`reviewers` do not confer decision authority. The older `adr_id` and
`decision_owner` keys are deprecated for new ADRs. Historical ADRs are not
rewritten solely for formatting; a future bounded migration may normalize
their metadata if useful. Accepted decision history remains append-only, and
metadata normalization MUST NOT change decision meaning or status.

## Authoring and approval rules

1. Use [one significant decision per ADR](template.md).
2. Record credible options and evidence before making a recommendation.
3. Identify the accountable owner and the exact approval evidence required.
4. Keep `decision_status: proposed` until that owner explicitly approves it.
5. Record acceptance or rejection with date and evidence in the ADR and
   [decision register](decision-register.md).
6. Treat accepted decision history as append-only. Do not rewrite its context,
   options, or consequences to match later understanding.
7. Supersede an accepted ADR with a new ADR. Link both directions and preserve
   the prior record.

Typographical corrections MAY be made only when meaning does not change. A
semantic correction requires a new proposal or superseding ADR.

## Review triggers

An ADR MUST be reviewed when any listed trigger occurs, including:

- a binding constraint or architectural driver changes;
- compatibility, test, security, privacy, or operational evidence contradicts
  an assumption;
- a dependency or external contract crosses a major version;
- a new authority, signer, data source, trust boundary, or failure mode appears;
- implementation diverges from the decision;
- the delivery horizon changes; or
- work approaches devnet, mainnet, real value, customer data, or production.

Review does not silently change status. The owner must reaffirm, reject, or
supersede the decision.

## ADRs, specifications, and tests

- ADRs are the authoritative history of why a significant decision was made.
- Current normative specifications are the authoritative source for what the
  system must do now.
- Tests and fitness functions are executable verification of selected normative
  requirements.

An ADR MUST link to affected specifications and planned verification. A current
specification MUST link back to its governing accepted ADR. Tests MUST identify
the normative clause they exercise. If these artifacts disagree, record the gap
and resolve authority before changing behavior.

## Indexes

- [ADR template](template.md)
- [Decision register](decision-register.md)
- [Open questions](open-questions.md)
- [ADR-0000: Project identity and positioning](ADR-0000-project-identity-and-positioning.md)
- [ADR-0001: Toolchain](ADR-0001-toolchain.md)
- [ADR-0022: Adopt BumpBox as the current project and repository name](ADR-0022-public-branding.md)
