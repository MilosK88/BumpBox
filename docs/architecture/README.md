# Architecture Documentation Standard

This document is normative for architecture documentation created in this
repository. It defines the form of future specifications; it does not assert
that the described implementation exists.

## Normative language

The key words below express requirement strength:

- **MUST**: an absolute requirement.
- **MUST NOT**: an absolute prohibition.
- **SHOULD**: the expected choice unless a documented, reviewed reason justifies
  a deviation.
- **SHOULD NOT**: the expected prohibition unless a documented, reviewed reason
  justifies a deviation.
- **MAY**: a permitted option, not a requirement.

Normative language MUST identify its scope and verification method. Informative
text MUST NOT be used to silently relax a normative requirement.

## Viewpoint structure

Architecture specifications SHOULD use an arc42-style viewpoint structure,
scaled to the risk and size of the change:

1. goals and stakeholder concerns;
2. constraints and assumptions;
3. system scope and external context;
4. solution strategy;
5. building-block views;
6. runtime views;
7. deployment views;
8. cross-cutting concepts;
9. architecture decisions;
10. quality requirements;
11. risks and technical debt; and
12. glossary and traceability.

Omitted viewpoints MUST be marked not applicable with a reason. An empty
heading is not evidence.

## Required views and models

Use the smallest set of views that resolves stakeholder questions, while
covering all material trust and state boundaries.

### Structural views

- C4 context, container, and component views MUST define scope, ownership,
  dependencies, protocols, and trust boundaries. A code view MAY be added after
  implementation exists.
- Every element and relationship MUST have a stable name and a textual
  definition. Diagrams are informative unless their normative fields are
  explicitly identified.

### Behavioral views

- State and transition matrices MUST identify states, initiating actors,
  preconditions, guards, effects, emitted events, failure outcomes, and
  terminality.
- Runtime sequence views MUST cover success, refusal, timeout, retry,
  duplication, reordering, and recovery paths that matter to the requirement.
- Deadline and liveness behavior MUST define the clock or slot source,
  inclusivity, authorization, and recovery path.

### Trust, data, and ownership views

- Trust-boundary views MUST identify principals, signers, authorities,
  untrusted inputs, privileged operations, and data crossing each boundary.
- Source-of-truth matrices MUST assign one authoritative owner to every
  architectural fact and identify caches, replicas, derived views, and
  reconciliation behavior.
- Threat and privacy models MUST state protected assets, adversaries,
  capabilities, disclosure surfaces, mitigations, residual risks, and public
  metadata. They MUST NOT imply confidential on-chain execution.

### Quality and traceability

- Quality-attribute scenarios MUST use a stimulus, source, environment,
  affected artifact, expected response, and measurable response criterion.
- Traceability MUST connect product requirements to ADRs, normative
  specification clauses, implementation units, tests, and evidence.
- Fitness functions MUST be executable where practical and MUST state their
  inputs, expected result, environment, and failure meaning.

## One authoritative source per fact

Each architectural fact MUST have exactly one authoritative source. Other
documents MAY link to or summarize that fact but MUST NOT restate it as a second
independent authority. A source-of-truth matrix MUST identify:

| Fact | Authoritative artifact | Maintainer | Consumers | Verification | Review trigger |
| --- | --- | --- | --- | --- | --- |
| Example field | Path and section | Accountable role | Referencing artifacts | Test or review | Event that requires re-checking |

If two normative artifacts conflict, work MUST stop at the appropriate owner
decision gate until the authority is clarified.

## Delivery and assurance labels

Every future-looking item MUST carry at least one delivery label and every
unrealized or unreviewed statement MUST carry the applicable assurance label:

- **MVP**: required for the approved minimum prototype scope.
- **stretch**: optional extension considered after MVP evidence exists.
- **future**: intentionally deferred beyond the current delivery horizon.
- **designed-not-implemented**: described but absent from executable behavior.
- **legally unreviewed**: not evaluated as legal guidance or for regulated use.
- **security unreviewed**: not evaluated through the required security review.
- **production-blocked**: prohibited from production until explicit gates pass.

Labels describe status; they are not owner approval. ADR metadata uses the
separate dimensions defined by the [decision governance model](../decisions/README.md).

## Change control

- Significant changes MUST follow the ADR process.
- Current specifications MUST be updated when an accepted decision changes the
  source of truth.
- Tests MUST accompany later implementation and MUST trace to the normative
  clause they verify.
- Review triggers MUST include changed assumptions, dependency incompatibility,
  new trust boundaries, security findings, legal review, and movement toward
  devnet, mainnet, real value, or production.

## AIP-2 artifact inventory

| Artifact | Current status | Proposed authority and limitation |
| --- | --- | --- |
| [System context](system-context.md) | Proposed; owner acceptance pending AIP-2C | Proposed authority for the logical system boundary, C4 context, high-level responsibility allocation, context relationships, failure independence, and candidate-container disposition. It does not authorize implementation. |
| [Stakeholders and concerns](stakeholders-and-concerns.md) | Proposed; owner acceptance pending AIP-2C | Proposed authority for stakeholder identities, objectives, assets, concerns, trust assumptions, and required architecture views. It does not define instruction authorization or authorize implementation. |
| [Source-of-truth matrix](source-of-truth-matrix.md) | Proposed; owner acceptance pending AIP-2C | Proposed authority for material facts, lifecycle authority, responsibility ownership, status vocabulary, conflict/reconciliation principles, and failure independence. It does not define implementation mechanisms or authorize implementation. |
| [On-chain/off-chain boundary](onchain-offchain-boundary.md) | Proposed; owner acceptance pending AIP-2C | Proposed authority for field classifications, data flows, public exposure, logging/telemetry, fixtures, and retention/deletion limitations. It does not select serialization, technology, or authorize implementation. |
| [Trust model](trust-model.md) | Proposed; owner acceptance pending AIP-2C | Proposed authority for trust vocabulary, protected assets, trust zones, trust boundaries, privileged actors, superusers, compromise, and abuse cases. It does not define implementation mechanisms or authorize implementation. |
| [Authority matrix](authority-matrix.md) | Proposed; owner acceptance pending AIP-2C | Proposed authority for logical roles, protected actions, complete role/action permissions, negative authorities, overlap, and authority lifecycle. Exact instruction enforcement remains deferred and unauthorized. |
| [Quality-attribute scenarios](quality-attribute-scenarios.md) | Proposed; owner acceptance pending AIP-2C; verification not executed | Proposed authority for quality vocabulary, scenarios, measures, fitness functions, traceability, coverage, AIP-2 completion criteria, and proposed owner gates. It supplies requirements, not passing evidence, and authorizes no implementation. |
| [ADR-0006](../decisions/ADR-0006-protocol-and-backend-boundary.md) | Proposed; owner response pending AIP-2C | Proposed decision history explaining why the layered BumpBox, Package Vault, private-source, adapter, and derived-system boundary is recommended. It does not accept the option or authorize implementation. |
| [ADR-0007](../decisions/ADR-0007-role-separation.md) | Proposed; owner response pending AIP-2C | Proposed decision history explaining role separation, bounded capabilities, controller limitations, and minimum address guards. It does not accept the option or authorize implementation. |

Authority routing is one-source-per-scope:

- `system-context.md` owns the proposed logical context and relationships;
- `stakeholders-and-concerns.md` owns the proposed stakeholder catalogue and
  concerns;
- `source-of-truth-matrix.md` owns proposed material facts, responsibility,
  finality, conflicts, and reconciliation;
- `onchain-offchain-boundary.md` owns proposed field classifications, flows,
  public exposure, logging, and retention;
- `trust-model.md` owns proposed trust vocabulary, assets, zones, boundaries,
  superusers, and abuse cases;
- `authority-matrix.md` owns proposed roles, actions, permissions,
  prohibitions, overlap, and lifecycle;
- `quality-attribute-scenarios.md` owns proposed quality vocabulary, scenarios,
  measures, fitness functions, traceability, coverage, and AIP-2 completion
  criteria;
- ADR-0006 records the rationale for the layered responsibility boundary; and
- ADR-0007 records the rationale for role separation and the capability model.

Later documents MUST link to these proposed authorities rather than duplicate
their complete inventories, including the 81 scenarios or 40 fitness-function
records. States, custody, commitments, technology, and all verification remain
assigned to later bounded work. None of these artifacts is accepted before
AIP-2C.
