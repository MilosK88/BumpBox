Artifact class: Architecture specification
Status: Proposed
Owner acceptance: Pending AIP-2C
Delivery horizon: MVP architecture
Assurance: Prototype only; security unreviewed; legally unreviewed; production blocked
Implementation authority: None
Verification status: Not executed
Last updated: 2026-08-29

## 1. Purpose and status

This specification defines the proposed BumpBox quality vocabulary, measurable
architecture scenarios, architecture fitness functions, later verification
families, traceability, coverage, and AIP-2 completion criteria.

> Uppercase normative terms describe proposed AIP-2 quality requirements.
> They become accepted architecture only after explicit owner review in
> AIP-2C. A proposed or accepted quality scenario is not evidence that its
> implementation has been verified.

Every scenario in this document has `Scenario status: proposed` and
`Verification status: not_executed`. Every fitness function has
`Current execution status: not_executed`. Drafting or staging this document
does not accept a requirement, prove a control, close AIP-2, authorize AIP-3,
or authorize implementation.

## 2. Proposed authority

If accepted in AIP-2C, this document will be authoritative for:

- quality-attribute vocabulary;
- quality-scenario status and verification semantics;
- response-measure classification;
- the scenario catalogue;
- architecture fitness functions;
- future verification families;
- quality traceability;
- coverage and gap analysis;
- AIP-2 completion criteria; and
- the proposed AIP-2C gate package.

It is not authoritative for exact program behavior, state transitions,
deadlines, instruction signers or accounts, PDA design, custody or accounting
rules, commitment encoding, adapter schemas, technology, deployment,
operational SLOs, or verification results.

## 3. Quality-attribute vocabulary

### BUS — Business and product-boundary fitness

- **Code:** BUS
- **Name:** Business and product-boundary fitness
- **Architectural meaning:** Preservation of the accepted MVP, source-system independence, generic policy vocabulary, one-reference-backend scope, prototype-network restriction, valueless assets, and honest product-evidence boundaries.
- **Protected interests:** MVP reversibility, source independence, scope integrity, and truthful product positioning.
- **Primary stakeholders:** STK-008, STK-009, STK-019, STK-020.
- **Existing concern-code sources:** BUS-001 through BUS-003; REL-003; OPS-002.
- **Typical stimulus:** A dependency failure, scope-expansion proposal, production configuration, or unsupported validation claim.
- **Typical response:** Preserve independent source operation, reject scope drift, and retain explicit prototype limitations.
- **AIP-2 measurable scope:** Dependency, scope, environment, vocabulary, and public-claim consistency.
- **Later verification ownership:** AIP-5, AIP-6, AIP-7, and user research.
- **Prohibited pre-verification claims:** Market validation, willingness to pay, production fitness, or verified degraded operation.
- **Evidence classification:** ACCEPTED_REQUIREMENT for source constraints; RECOMMENDATION for the quality category.

### SEC — Security

- **Code:** SEC
- **Name:** Security
- **Architectural meaning:** Resistance to unauthorized value movement, role escalation, arbitrary financial discretion, signing deception, logic replacement, supply-chain substitution, and privileged-authority compromise.
- **Protected interests:** Controlled principal, settlement entitlements, signing authority, executable logic, deployment identity, and decision integrity.
- **Primary stakeholders:** STK-001 through STK-007, STK-010, STK-016, STK-019.
- **Existing concern-code sources:** SEC-001 through SEC-005; OPS-001; GOV-002.
- **Typical stimulus:** A compromised or malicious role attempts a protected action or substitutes trusted bytes or presentation.
- **Typical response:** Deny unauthorized authority, preserve bounded discretion, fail closed, and expose residual superuser risk.
- **AIP-2 measurable scope:** Authority classification, negative authority, trust-boundary treatment, and threat coverage.
- **Later verification ownership:** AIP-3 through AIP-7 and external security review.
- **Prohibited pre-verification claims:** Secure, audited, trustless, compromise-proof, or production safe.
- **Evidence classification:** PROPOSED_ARCHITECTURE and RECOMMENDATION.

### PRIV — Privacy and data minimization

- **Code:** PRIV
- **Name:** Privacy and data minimization
- **Architectural meaning:** Prohibited-field exclusion, public-chain linkability, commitment limitations, private evidence, logs, telemetry, fixtures, retention, source isolation, and irreversible public history.
- **Protected interests:** Identities, private service records, terms, evidence, source identifiers, nonces, and relationship privacy.
- **Primary stakeholders:** STK-001 through STK-003, STK-008 through STK-010, STK-012 through STK-017, STK-020.
- **Existing concern-code sources:** PRIV-001 and PRIV-002.
- **Typical stimulus:** Private or identifying data approaches a public, logging, fixture, or adapter boundary.
- **Typical response:** Minimize, reject, keep private, disclose linkability, and avoid false confidentiality claims.
- **AIP-2 measurable scope:** Data classifications, exclusion rules, boundary routing, and privacy-risk coverage.
- **Later verification ownership:** AIP-5, AIP-6, AIP-7, and external privacy review.
- **Prohibited pre-verification claims:** Confidentiality, anonymity, unlinkability, erasure, encryption, or TEE protection.
- **Evidence classification:** ACCEPTED_REQUIREMENT, PROPOSED_ARCHITECTURE, and RECOMMENDATION.

### COR — Correctness and consistency

- **Code:** COR
- **Name:** Correctness and consistency
- **Architectural meaning:** One authority per fact, qualified status vocabulary, unknown-state preservation, reconciliation, negative authority, destination binding, liability separation, double-release prevention, and later conservation properties.
- **Protected interests:** Material facts, settlement state, entitlements, reconciliation state, destinations, controlled liability, and durable effects.
- **Primary stakeholders:** STK-001 through STK-009, STK-012 through STK-019.
- **Existing concern-code sources:** COR-001 and COR-002; BUS-001 and BUS-002.
- **Typical stimulus:** Conflicting, stale, missing, unsupported, or derived state attempts to influence an authoritative result.
- **Typical response:** Preserve the authoritative source, retain unknown status, reconcile, and enforce later invariants.
- **AIP-2 measurable scope:** Authority uniqueness, vocabulary consistency, negative authority, and designed invariant coverage.
- **Later verification ownership:** AIP-3, AIP-4, AIP-5, and AIP-6.
- **Prohibited pre-verification claims:** Program correctness, conservation proof, replay safety, or verified finality handling.
- **Evidence classification:** ACCEPTED_REQUIREMENT, PROPOSED_ARCHITECTURE, and RECOMMENDATION.

### REL — Reliability, availability, and recoverability

- **Code:** REL
- **Name:** Reliability, availability, and recoverability
- **Architectural meaning:** Source independence, degraded operation, rebuildability, stale or unknown state, duplicate and out-of-order observations, resolver absence, authority loss, and bounded financial exits.
- **Protected interests:** Availability of independent workflows, accurate degraded status, rebuildable projections, authority recovery, and bounded exits.
- **Primary stakeholders:** STK-001, STK-002, STK-004, STK-008, STK-009, STK-012, STK-013, STK-019.
- **Existing concern-code sources:** REL-001 through REL-003; BUS-002; OPS-001 and OPS-002.
- **Typical stimulus:** A system, observer, role, key, or history source becomes stale, unavailable, duplicated, reordered, or lost.
- **Typical response:** Fail independently, retain unknown status, rebuild from authority, and use only later-accepted exits.
- **AIP-2 measurable scope:** Failure-table completeness, independence rules, later ownership, and recovery requirements.
- **Later verification ownership:** AIP-3, AIP-5, AIP-6, and AIP-7.
- **Prohibited pre-verification claims:** Uptime, RPO, RTO, recovery duration, automatic execution, or guaranteed exit timing.
- **Evidence classification:** ACCEPTED_REQUIREMENT, PROPOSED_ARCHITECTURE, and RECOMMENDATION.

### OPS — Operability and observability

- **Code:** OPS
- **Name:** Operability and observability
- **Architectural meaning:** Deployment identity, version support, authority visibility, freshness, reconciliation status, provenance, incident status, and prevention of operational systems becoming financial authorities.
- **Protected interests:** Program identity, authority configuration, projection freshness, reconciliation evidence, deployment provenance, and truthful incident communication.
- **Primary stakeholders:** STK-005, STK-006, STK-012, STK-013, STK-016, STK-019.
- **Existing concern-code sources:** OPS-001 and OPS-002; REL-001.
- **Typical stimulus:** A deployment, authority, decoder, observer, or incident changes or becomes unavailable.
- **Typical response:** Expose current identity and freshness, fail closed on unsupported versions, and keep operations non-authoritative for funds.
- **AIP-2 measurable scope:** Required observability fields, authority boundaries, provenance requirements, and failure behavior.
- **Later verification ownership:** AIP-4, AIP-6, and AIP-7.
- **Prohibited pre-verification claims:** Production operability, monitored production, verified provenance, or exercised incident response.
- **Evidence classification:** PROPOSED_ARCHITECTURE and RECOMMENDATION.

### USE — Usability and signing comprehension

- **Code:** USE
- **Name:** Usability and signing comprehension
- **Architectural meaning:** Human understanding of network, role, amount, direction, destination, transaction lifecycle, challenge behavior, resolver limits, public metadata, and fee-sponsorship limits.
- **Protected interests:** Informed signing, accurate status interpretation, challenge understanding, and honest disclosure of wallet and public-ledger limits.
- **Primary stakeholders:** STK-001, STK-002, STK-010, STK-014, STK-020.
- **Existing concern-code sources:** USE-001 and USE-002; SEC-004 and SEC-005.
- **Typical stimulus:** A user is asked to sign, interpret status, challenge, recover, or assess public exposure.
- **Typical response:** Present accurate human-readable intent and preserve distinctions without claiming comprehension.
- **AIP-2 measurable scope:** Presence, consistency, and traceability of proposed disclosures and research obligations.
- **Later verification ownership:** AIP-6 and user research.
- **Prohibited pre-verification claims:** Comprehension, informed consent, frictionless or walletless use, accessibility success, or usability validation.
- **Evidence classification:** ACCEPTED_REQUIREMENT and RECOMMENDATION.

### COMP — Compatibility and maintainability

- **Code:** COMP
- **Name:** Compatibility and maintainability
- **Architectural meaning:** Backend conformance, version compatibility, source independence, migration authority, client and indexer compatibility, RPC replaceability, generated-client separation, and explicit feature-activation review.
- **Protected interests:** Semantic compatibility, versioned interpretation, source independence, safe migration, and reversible implementation choices.
- **Primary stakeholders:** STK-006, STK-013, STK-018, STK-019.
- **Existing concern-code sources:** COMP-001 and COMP-002.
- **Typical stimulus:** A backend, account, event, client, adapter, RPC, or platform feature changes.
- **Typical response:** Prove conformance, detect mismatch, fail closed, and avoid silent feature adoption.
- **AIP-2 measurable scope:** Ownership and deferral consistency, version-failure rules, and conformance traceability.
- **Later verification ownership:** AIP-5 and AIP-6.
- **Prohibited pre-verification claims:** Compatible, migration safe, client compatible, or future-feature ready.
- **Evidence classification:** ACCEPTED_DECISION, PROPOSED_ARCHITECTURE, and RECOMMENDATION.

### GOV — Governance and assurance

- **Code:** GOV
- **Name:** Governance and assurance
- **Architectural meaning:** ADR acceptance, status separation, owner gates, append-only accepted history, AIP authorization, upgrade governance, external review, production gates, and implementation authorization.
- **Protected interests:** Decision integrity, owner authority, review status, release boundaries, and separation of documentation from implementation.
- **Primary stakeholders:** STK-016 through STK-020.
- **Existing concern-code sources:** GOV-001 and GOV-002.
- **Typical stimulus:** A document, gate, review, phase, or deployment status is changed or represented publicly.
- **Typical response:** Require explicit authority, preserve history, retain pending status, and enforce later gates.
- **AIP-2 measurable scope:** Metadata, status, gate, provenance, and authorization consistency.
- **Later verification ownership:** AIP-2C, AIP-7, external reviewers, and production governance.
- **Prohibited pre-verification claims:** Owner acceptance, audit, legal approval, production readiness, or implementation authorization.
- **Evidence classification:** REPOSITORY_GOVERNANCE and RECOMMENDATION.

### PERF — Performance, resource efficiency, and contention

- **Code:** PERF
- **Name:** Performance, resource efficiency, and contention
- **Architectural meaning:** Transaction and resource fitness, bounded inputs, compute measurement, account growth and rent, writable-account contention, blockhash validity, fees, and refusal to assume unactivated future capabilities.
- **Protected interests:** Executability within the selected environment, bounded resource use, independent agreement progress, and honest capacity claims.
- **Primary stakeholders:** STK-006, STK-013, STK-018, STK-019.
- **Existing concern-code sources:** No PERF stakeholder prefix exists; related sources are REL-001, COMP-002, and OPS-001.
- **Typical stimulus:** An instruction, account graph, input, network limit, or feature activation exceeds or changes a resource boundary.
- **Typical response:** Measure against the selected environment, remain bounded, avoid global contention, and parameterize unknown limits.
- **AIP-2 measurable scope:** Bounded-input rules, parameter ownership, and refusal to invent runtime thresholds.
- **Later verification ownership:** AIP-3, AIP-4, and AIP-6.
- **Prohibited pre-verification claims:** Throughput, latency, capacity, compute fitness, rent cost, account-limit fitness, or production performance.
- **Evidence classification:** INFERENCE.

Existing concern mapping is:

| Concern family | Quality-scenario family |
| --- | --- |
| BUS-* | BUS-QS-* |
| SEC-* | SEC-QS-* |
| PRIV-* | PRIV-QS-* |
| COR-* | COR-QS-* |
| REL-* | REL-QS-* |
| OPS-* | OPS-QS-* |
| USE-* | USE-QS-* |
| COMP-* | COMP-QS-* |
| GOV-* | GOV-QS-* |

## 4. Scenario status and verification model

```yaml
scenario_status:
  proposed | accepted | rejected | superseded

verification_status:
  not_executed | blocked | partially_verified | verified | failed

delivery_horizon:
  mvp | stretch | future | production_only

verification_horizon:
  architecture_static |
  aip3_model |
  aip4_accounting |
  aip5_contract |
  aip6_integration |
  aip7_operational |
  user_research |
  external_review |
  production_only
```

The response-measure vocabulary is:

```text
binary_architecture_rule
count_or_coverage
static_consistency
model_property
financial_invariant
runtime_metric
recovery_metric
user_comprehension
manual_review
external_assurance
production_slo
```

The future-verification-family vocabulary is:

```text
repository_static
architecture_lint
traceability_check
model_check
property_test
program_test
integration_test
end_to_end_test
fault_injection
operational_drill
manual_architecture_review
security_review
privacy_review
user_research
legal_review
production_monitor
```

The vocabularies are disjoint. A response measure describes what is measured;
a future verification family describes how later evidence is produced.

Every scenario initially remains `proposed` and `not_executed`. A future status
may become `blocked` only after a required formal decision is unavailable, not
merely because verification has not been implemented.

## 5. Scenario record schema

Every scenario uses a `### <Scenario ID> — <Scenario name>` heading and these
31 fields in this exact order:

1. Scenario ID
2. Scenario name
3. Quality category
4. Scenario status
5. Verification status
6. Delivery horizon
7. Verification horizon
8. Source stakeholders
9. Source concern categories
10. Source requirements and decisions
11. Related protected assets
12. Related roles
13. Related actions
14. Related trust boundaries
15. Related abuse cases
16. Related facts, data, flows, or conflicts
17. Stimulus source
18. Stimulus
19. Environment
20. Affected system or artifact
21. Expected response
22. Response measure
23. Acceptance threshold or parameterized criterion
24. Architecture-static check
25. Future verification family
26. Evidence artifact required
27. Blocking decisions
28. Residual risk
29. Later owning phase or ADR
30. Evidence classification
31. Notes and limitations

No field may be blank. `not_applicable — <reason>` is permitted only where a
reference class is genuinely unrelated. An unresolved item names its owner or
blocker instead. Every scenario cites a source, stakeholder or explicit owner,
fitness function, and future verification owner. Scenario records are
recommendations; source facts retain their own classifications.

## 6. Business and product-boundary scenarios

### BUS-QS-001 — Source and LuKul independence

- **Scenario ID:** BUS-QS-001
- **Scenario name:** Source and LuKul independence
- **Quality category:** BUS
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** architecture_static
- **Source stakeholders:** STK-008, STK-009, STK-019
- **Source concern categories:** BUS-001, REL-003, OPS-002
- **Source requirements and decisions:** PRD-001, PRD-002, PRD-022, PI-004, PI-010, ADR-0000
- **Related protected assets:** ASSET-017, ASSET-021, ASSET-028
- **Related roles:** ROLE-012, ROLE-013, ROLE-021
- **Related actions:** ACTION-028, ACTION-029, ACTION-032, ACTION-037
- **Related trust boundaries:** TB-001, TB-002, TB-019
- **Related abuse cases:** ABUSE-021, ABUSE-022
- **Related facts, data, flows, or conflicts:** FACT-004 through FACT-011; RESP-001 through RESP-004; DATA-019 through DATA-037; FLOW-001 through FLOW-007; CONFLICT-001 through CONFLICT-007
- **Stimulus source:** A source platform, BumpBox component, Solana, or future integration dependency
- **Stimulus:** The dependency becomes unavailable, stale, disabled, or isolated.
- **Environment:** MVP architecture under degraded operation; no LuKul access.
- **Affected system or artifact:** Private-source workflow, adapter intent, Package Vault observation, and user status.
- **Expected response:** Private-source workflows remain independently operable; unavailable cross-system facts remain unavailable or unknown; neither service nor settlement truth is fabricated.
- **Response measure:** binary_architecture_rule
- **Acceptance threshold or parameterized criterion:** Zero MVP LuKul dependencies and complete independent-failure treatment; later runtime behavior remains unverified.
- **Architecture-static check:** FIT-021 and FIT-022 verify dependency isolation and absence of silently selected recovery mechanisms.
- **Future verification family:** fault_injection
- **Evidence artifact required:** AIP-5 contract evidence and AIP-7 degraded-operation exercise report.
- **Blocking decisions:** AIP-5 integration contract and AIP-7 operational design.
- **Residual risk:** A future integration may reintroduce coupling or misleading stale status.
- **Later owning phase or ADR:** AIP-5 and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** This scenario does not authorize LuKul access or assert that degraded operation has been exercised.

### BUS-QS-002 — Reference-kernel boundary

- **Scenario ID:** BUS-QS-002
- **Scenario name:** Reference-kernel boundary
- **Quality category:** BUS
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** architecture_static
- **Source stakeholders:** STK-013, STK-018, STK-019
- **Source concern categories:** COMP-001, BUS-001
- **Source requirements and decisions:** ADR-0021; proposed ADR-0006; settlement-backend-conformance.md
- **Related protected assets:** ASSET-004, ASSET-005, ASSET-007, ASSET-026
- **Related roles:** ROLE-021, ROLE-024
- **Related actions:** ACTION-025, ACTION-026, ACTION-040
- **Related trust boundaries:** TB-020
- **Related abuse cases:** ABUSE-013, ABUSE-025, ABUSE-026
- **Related facts, data, flows, or conflicts:** FACT-015 through FACT-026; RESP-005 through RESP-012; CONFLICT-018 through CONFLICT-022
- **Stimulus source:** A proposal to add or replace a settlement backend
- **Stimulus:** A second backend or migration is proposed during or after the MVP.
- **Environment:** Architecture and migration review.
- **Affected system or artifact:** Package Vault responsibility boundary, clients, indexers, and authoritative settlement ownership.
- **Expected response:** The MVP retains one reference backend; any replacement requires complete conformance, explicit migration authority, and reconciliation without double settlement.
- **Response measure:** static_consistency
- **Acceptance threshold or parameterized criterion:** Exactly one MVP backend and zero ungoverned replacement paths.
- **Architecture-static check:** FIT-005, FIT-022, and FIT-027 trace the backend boundary and later owner.
- **Future verification family:** traceability_check
- **Evidence artifact required:** Conformance matrix, migration authority record, and later reconciliation evidence.
- **Blocking decisions:** GATE-ADR0006-001 and a future backend or migration ADR.
- **Residual risk:** A replacement may weaken semantics or create overlapping settlement authority.
- **Later owning phase or ADR:** ADR-0006 and future migration governance
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** Package Vault remains a reference kernel and is not represented as the product moat.

### BUS-QS-003 — Prototype restrictions

- **Scenario ID:** BUS-QS-003
- **Scenario name:** Prototype restrictions
- **Quality category:** BUS
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** architecture_static
- **Source stakeholders:** STK-001, STK-002, STK-016, STK-019
- **Source concern categories:** GOV-001, PRIV-002, SEC-001
- **Source requirements and decisions:** PRD-021, PRD-024, PRD-025, PRD-026, PRD-036
- **Related protected assets:** ASSET-001, ASSET-011, ASSET-012, ASSET-017, ASSET-027
- **Related roles:** ROLE-001, ROLE-002, ROLE-008, ROLE-021
- **Related actions:** ACTION-002, ACTION-025, ACTION-038, ACTION-039, ACTION-040
- **Related trust boundaries:** TB-003, TB-004, TB-016, TB-017
- **Related abuse cases:** ABUSE-017, ABUSE-018, ABUSE-025, ABUSE-026
- **Related facts, data, flows, or conflicts:** DATA-019 through DATA-037; FLOW-003, FLOW-008 through FLOW-011; FACT-001 through FACT-003
- **Stimulus source:** Configuration, fixture, wallet, deployment, or documentation change
- **Stimulus:** A mainnet, real-value, production-wallet, or customer-data path is introduced.
- **Environment:** Prototype repository and any later localnet or explicitly approved devnet environment.
- **Affected system or artifact:** Repository, signing surfaces, deployment configuration, fixtures, and public claims.
- **Expected response:** The change fails closed or is rejected before signing, value movement, staging, or release.
- **Response measure:** binary_architecture_rule
- **Acceptance threshold or parameterized criterion:** Zero mainnet, real-value, production-wallet, or customer-data configuration.
- **Architecture-static check:** FIT-001, FIT-018, FIT-025, and FIT-029 inspect paths, data exclusions, authorization, and parameters.
- **Future verification family:** integration_test
- **Evidence artifact required:** AIP-6 environment/configuration scan and AIP-7 release-gate report.
- **Blocking decisions:** AIP-6 environment design and AIP-7 production gates.
- **Residual risk:** Misconfiguration outside documentation may bypass a purely static repository rule.
- **Later owning phase or ADR:** AIP-6 and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No cluster connection or implementation check is executed in AIP-2.

### BUS-QS-004 — Audience assumptions remain hypotheses

- **Scenario ID:** BUS-QS-004
- **Scenario name:** Audience assumptions remain hypotheses
- **Quality category:** BUS
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** user_research
- **Source stakeholders:** STK-019, STK-020
- **Source concern categories:** BUS-003, GOV-001, USE-001
- **Source requirements and decisions:** target-users-and-adoption.md; OQ-VALIDATION-001; accepted audience owner decision
- **Related protected assets:** ASSET-027
- **Related roles:** ROLE-021, ROLE-022, ROLE-023
- **Related actions:** ACTION-040
- **Related trust boundaries:** TB-016
- **Related abuse cases:** ABUSE-026
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-003; not_applicable — no chain data or flow is authoritative for market evidence
- **Stimulus source:** Product or public documentation author
- **Stimulus:** Founder evidence, recommended cohorts, or unexecuted research targets are summarized.
- **Environment:** Documentation, owner review, and future participant research.
- **Affected system or artifact:** Audience positioning, product evidence, and governance records.
- **Expected response:** The material remains labeled as assumptions, hypotheses, recommendations, or unknowns and is not represented as market validation.
- **Response measure:** manual_review
- **Acceptance threshold or parameterized criterion:** Zero unsupported market-validation claims; USER_COMPREHENSION_THRESHOLD and adoption evidence remain owner-governed.
- **Architecture-static check:** FIT-022, FIT-027, and FIT-029 review claim classification, traceability, and unaccepted thresholds.
- **Future verification family:** user_research
- **Evidence artifact required:** Authorized participant-research record and explicit owner interpretation.
- **Blocking decisions:** OQ-VALIDATION-001 and future owner-approved user-research protocol.
- **Residual risk:** Small or biased samples may still be overgeneralized.
- **Later owning phase or ADR:** Project owner and user research
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** This scenario does not create a demand, willingness-to-pay, or product-market-fit target.

### BUS-QS-005 — First implementation-slice containment

- **Scenario ID:** BUS-QS-005
- **Scenario name:** First implementation-slice containment
- **Quality category:** BUS
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** architecture_static
- **Source stakeholders:** STK-001, STK-002, STK-019
- **Source concern categories:** BUS-001, BUS-002, GOV-001
- **Source requirements and decisions:** Accepted MVP and non-goals; accepted owner-decision record; PRD-005, PRD-006, PRD-024
- **Related protected assets:** ASSET-001, ASSET-004, ASSET-027
- **Related roles:** ROLE-001, ROLE-002, ROLE-021
- **Related actions:** ACTION-001, ACTION-002, ACTION-040
- **Related trust boundaries:** TB-007, TB-016
- **Related abuse cases:** ABUSE-026
- **Related facts, data, flows, or conflicts:** FACT-015 through FACT-018; RESP-005 through RESP-008; FLOW-008 through FLOW-010
- **Stimulus source:** A later implementation-plan author
- **Stimulus:** The first slice is expanded to claim, dispute, release, mainnet, or integration behavior.
- **Environment:** Architecture and implementation-entry review.
- **Affected system or artifact:** MVP delivery scope and implementation authorization.
- **Expected response:** The first slice remains agreement proposal plus valueless test-token funding and tests; claim behavior remains outside that slice until later authorization.
- **Response measure:** static_consistency
- **Acceptance threshold or parameterized criterion:** Zero claim, dispute, release, mainnet, or LuKul behavior in the first authorized slice.
- **Architecture-static check:** FIT-021, FIT-022, FIT-025, and FIT-027 verify scope and authorization traceability.
- **Future verification family:** repository_static
- **Evidence artifact required:** Future AIP-3/AIP-4 slice definition and repository path report.
- **Blocking decisions:** AIP-3 and AIP-4 documentation plus a separate implementation gate.
- **Residual risk:** Later documents may conflate documentation authorization with implementation authority.
- **Later owning phase or ADR:** Project owner, AIP-3, and AIP-4
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No implementation slice is authorized by this scenario.

### BUS-QS-006 — Generic settlement vocabulary and product-boundary preservation

- **Scenario ID:** BUS-QS-006
- **Scenario name:** Generic settlement vocabulary and product-boundary preservation
- **Quality category:** BUS
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** architecture_static
- **Source stakeholders:** STK-008, STK-013, STK-018, STK-019
- **Source concern categories:** BUS-001, COR-002, COMP-001
- **Source requirements and decisions:** PRD-003, PRD-046, PI-004, ADR-0000, ADR-0021
- **Related protected assets:** ASSET-004, ASSET-017, ASSET-027
- **Related roles:** ROLE-012, ROLE-013, ROLE-024
- **Related actions:** ACTION-032, ACTION-033, ACTION-037
- **Related trust boundaries:** TB-001, TB-002, TB-019, TB-020
- **Related abuse cases:** ABUSE-021, ABUSE-022, ABUSE-026
- **Related facts, data, flows, or conflicts:** FACT-004 through FACT-011; DATA-019 through DATA-037; FLOW-001 through FLOW-007; CONFLICT-001 through CONFLICT-007
- **Stimulus source:** Public-schema, adapter, or product-language author
- **Stimulus:** Source-specific marketplace, employment, coaching, reputation, or service-content semantics are proposed for public settlement.
- **Environment:** Architecture, schema, and documentation review.
- **Affected system or artifact:** Public settlement vocabulary and source/settlement responsibility boundary.
- **Expected response:** Public vocabulary remains generic; private service semantics remain private; neither domain becomes authoritative for the other.
- **Response measure:** binary_architecture_rule
- **Acceptance threshold or parameterized criterion:** Zero source-specific or human-service fields in public settlement vocabulary.
- **Architecture-static check:** FIT-018, FIT-021, FIT-022, and FIT-027 verify exclusions, independence, and traceability.
- **Future verification family:** architecture_lint
- **Evidence artifact required:** AIP-5 adapter/schema review and prohibited-field report.
- **Blocking decisions:** AIP-5 interface contract.
- **Residual risk:** Semantic leakage may occur through labels or derived identifiers even when raw fields are absent.
- **Later owning phase or ADR:** AIP-5
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** This rule does not define an adapter schema or commitment format.

## 7. Security scenarios

### SEC-QS-001 — Provider-only release and self-approval denial

- **Scenario ID:** SEC-QS-001
- **Scenario name:** Provider-only release and self-approval denial
- **Quality category:** SEC
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip3_model
- **Source stakeholders:** STK-001, STK-002, STK-004, STK-011
- **Source concern categories:** SEC-001 through SEC-005; COR-001; GOV-001
- **Source requirements and decisions:** PRD-008; PRD-012 through PRD-014; PI-001; ROLE-002; ACTION-006 through ACTION-010; accepted product contract; proposed authority matrix
- **Related protected assets:** ASSET-001 through ASSET-006; ASSET-011; ASSET-012
- **Related roles:** ROLE-001, ROLE-002, ROLE-009 through ROLE-011
- **Related actions:** ACTION-006 through ACTION-010; ACTION-014
- **Related trust boundaries:** TB-006, TB-007, TB-011
- **Related abuse cases:** ABUSE-002, ABUSE-003, ABUSE-005
- **Related facts, data, flows, or conflicts:** FACT-006 through FACT-015; RESP-004 through RESP-008; DATA-019 through DATA-031; FLOW-008 through FLOW-011; CONFLICT-001 through CONFLICT-007
- **Stimulus source:** Provider controller or a caller presenting provider authorization
- **Stimulus:** Attempts provider-only release or provider self-approval of a claim.
- **Environment:** Any proposed agreement or claim condition, including adversarial submission.
- **Affected system or artifact:** Future state model, instruction authority, controlled principal, and payout entitlement.
- **Expected response:** The attempt MUST be rejected without authoritative state change, value movement, or destination change.
- **Response measure:** model_property
- **Acceptance threshold or parameterized criterion:** For every modeled provider-only release or self-approval path, zero reachable transitions change settlement state or controlled value.
- **Architecture-static check:** FIT-007, FIT-008, FIT-009, FIT-016, and FIT-031 trace the current prohibition and later model proof.
- **Future verification family:** program_test
- **Evidence artifact required:** AIP-3 authorization model plus negative program-test results showing unchanged pre/post authoritative state and balances.
- **Blocking decisions:** ADR-0007 owner disposition and AIP-3 exact state and instruction-authority design.
- **Residual risk:** A faulty later guard could permit unilateral provider release despite the documented prohibition.
- **Later owning phase or ADR:** ADR-0007 and AIP-3
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** This proposed scenario does not define a state name, signer list, account constraint, or handler.

### SEC-QS-002 — Claim-submitter escalation denial

- **Scenario ID:** SEC-QS-002
- **Scenario name:** Claim-submitter escalation denial
- **Quality category:** SEC
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip3_model
- **Source stakeholders:** STK-001, STK-002, STK-004, STK-011
- **Source concern categories:** SEC-001 through SEC-005; COR-001; GOV-001
- **Source requirements and decisions:** PRD-023; PI-009; ROLE-003; ACTION-004 through ACTION-010; proposed ADR-0007; proposed authority matrix
- **Related protected assets:** ASSET-001 through ASSET-006; ASSET-011 through ASSET-013
- **Related roles:** ROLE-003; ROLE-004; ROLE-005
- **Related actions:** ACTION-004 through ACTION-010; ACTION-014; ACTION-015
- **Related trust boundaries:** TB-007 through TB-009
- **Related abuse cases:** ABUSE-004, ABUSE-005
- **Related facts, data, flows, or conflicts:** FACT-009 through FACT-015; RESP-005 through RESP-008; FLOW-009 through FLOW-011; CONFLICT-001 through CONFLICT-007
- **Stimulus source:** Claim submitter or a controller attempting to reuse submitter authority
- **Stimulus:** Attempts to approve, reject, challenge, resolve, release, redirect, or administer.
- **Environment:** Any future claim lifecycle point.
- **Affected system or artifact:** Claim authority, settlement eligibility, controlled principal, payout/refund destinations, and administration.
- **Expected response:** A claim submitter MUST NOT approve, reject, challenge, resolve, release, redirect, or administer.
- **Response measure:** model_property
- **Acceptance threshold or parameterized criterion:** Every prohibited submitter capability has zero reachable authorized transition and zero durable financial effect.
- **Architecture-static check:** FIT-007 through FIT-010, FIT-013, FIT-016, and FIT-031 require explicit negative-authority traceability.
- **Future verification family:** program_test
- **Evidence artifact required:** AIP-3 model and negative authorization tests for every prohibited submitter capability.
- **Blocking decisions:** GATE-ADR0007-001 and AIP-3 signer and transition design.
- **Residual risk:** Shared controllers can still compromise multiple roles even when address guards pass.
- **Later owning phase or ADR:** ADR-0007 and AIP-3
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** Provider may equal claim submitter, but submitter authority remains proposal/cancellation only.

### SEC-QS-003 — Resolver claim-bounded discretion

- **Scenario ID:** SEC-QS-003
- **Scenario name:** Resolver claim-bounded discretion
- **Quality category:** SEC
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip3_model
- **Source stakeholders:** STK-001, STK-002, STK-004, STK-006, STK-011
- **Source concern categories:** SEC-001 through SEC-005; COR-001; GOV-001
- **Source requirements and decisions:** PRD-011; PRD-014; ROLE-004; TB-008; proposed ADR-0007; proposed authority matrix
- **Related protected assets:** ASSET-001 through ASSET-006; ASSET-011 through ASSET-014
- **Related roles:** ROLE-004; ROLE-001 through ROLE-003; ROLE-005
- **Related actions:** ACTION-008 through ACTION-012; ACTION-014; ACTION-015
- **Related trust boundaries:** TB-008; TB-011
- **Related abuse cases:** ABUSE-005 through ABUSE-008
- **Related facts, data, flows, or conflicts:** FACT-009 through FACT-018; RESP-006 through RESP-009; DATA-022 through DATA-036; FLOW-010 through FLOW-013; CONFLICT-001 through CONFLICT-008
- **Stimulus source:** Resolver, colluding controller, or caller presenting resolver authorization
- **Stimulus:** Attempts action outside the linked challenged claim or arbitrary selection of amount, destination, party, mint, unit price, or units.
- **Environment:** A challenged claim under the later-defined state model.
- **Affected system or artifact:** Claim outcome, payout/refund eligibility, controlled liability, destinations, and agreement terms.
- **Expected response:** Resolver action MUST remain binary and linked-claim-bounded; arbitrary financial or agreement discretion MUST be rejected, while common-control limitations remain disclosed.
- **Response measure:** model_property
- **Acceptance threshold or parameterized criterion:** The later model has zero resolver-authorized paths that alter fixed parties, amount, mint, price, units, or destinations outside the linked claim.
- **Architecture-static check:** FIT-007 through FIT-010, FIT-014, FIT-016, FIT-031, and FIT-032 trace bounded resolver authority.
- **Future verification family:** model_check
- **Evidence artifact required:** AIP-3 state/authority model and counterexample-free bounded-discretion analysis.
- **Blocking decisions:** ADR-0005, GATE-ADR0007-001, ADR-0010, and AIP-3.
- **Residual risk:** Address inequality cannot establish neutral, independent, non-colluding real-world control.
- **Later owning phase or ADR:** ADR-0005, ADR-0007, ADR-0010, and AIP-3
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No resolver-timeout outcome, exact signer, or claim-state machine is selected here.

### SEC-QS-004 — Protocol-administrator non-custody

- **Scenario ID:** SEC-QS-004
- **Scenario name:** Protocol-administrator non-custody
- **Quality category:** SEC
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip4_accounting
- **Source stakeholders:** STK-001, STK-002, STK-004, STK-006, STK-011
- **Source concern categories:** SEC-001 through SEC-005; COR-001; GOV-001
- **Source requirements and decisions:** PRD-013; ROLE-005; TB-009; proposed ADR-0007; proposed authority matrix
- **Related protected assets:** ASSET-001 through ASSET-006; ASSET-009; ASSET-010
- **Related roles:** ROLE-005; ROLE-004; ROLE-006
- **Related actions:** ACTION-014 through ACTION-020; ACTION-033 through ACTION-035
- **Related trust boundaries:** TB-009 through TB-011
- **Related abuse cases:** ABUSE-009 through ABUSE-011
- **Related facts, data, flows, or conflicts:** FACT-016 through FACT-024; RESP-008 through RESP-011; DATA-030 through DATA-038; FLOW-011 through FLOW-014; CONFLICT-006 through CONFLICT-011
- **Stimulus source:** Protocol administrator or a controller presenting administrator authority
- **Stimulus:** Attempts to withdraw agreement principal, redirect payout/refund, or resolve a claim by implication.
- **Environment:** Any funded agreement or challenged claim.
- **Affected system or artifact:** Controlled principal, payout/refund destinations, resolver authority, and protocol policy.
- **Expected response:** The administrator MUST NOT withdraw or redirect principal and MUST NOT become resolver by implication.
- **Response measure:** model_property
- **Acceptance threshold or parameterized criterion:** Zero administrator-authorized paths move controlled principal, change payout/refund destinations, or exercise resolver outcome authority.
- **Architecture-static check:** FIT-007 through FIT-012, FIT-016, FIT-031, and FIT-032 preserve the negative-authority requirements.
- **Future verification family:** program_test
- **Evidence artifact required:** AIP-4 accounting model plus negative authorization and substitution-test results.
- **Blocking decisions:** ADR-0011, GATE-ADR0007-001, and AIP-4 administrator/accounting design.
- **Residual risk:** Unresolved administrator mechanics or later upgrade control could bypass intended non-custody boundaries.
- **Later owning phase or ADR:** ADR-0011 and AIP-4
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** This does not decide administrator rotation, pause, recovery, exact instructions, or account constraints.

### SEC-QS-005 — Permissionless deterministic eligibility

- **Scenario ID:** SEC-QS-005
- **Scenario name:** Permissionless deterministic eligibility
- **Quality category:** SEC
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip3_model
- **Source stakeholders:** STK-001, STK-002, STK-004, STK-010, STK-011
- **Source concern categories:** SEC-001 through SEC-005; COR-001; REL-001
- **Source requirements and decisions:** PI-011; ROLE-009 through ROLE-011; ACTION-021 through ACTION-028; proposed authority matrix
- **Related protected assets:** ASSET-001 through ASSET-006; ASSET-011 through ASSET-014
- **Related roles:** ROLE-009 through ROLE-011
- **Related actions:** ACTION-021 through ACTION-028
- **Related trust boundaries:** TB-011; TB-018
- **Related abuse cases:** ABUSE-015; ABUSE-023
- **Related facts, data, flows, or conflicts:** FACT-009 through FACT-018; RESP-006 through RESP-009; FLOW-010 through FLOW-013; CONFLICT-003 through CONFLICT-010
- **Stimulus source:** Permissionless transaction submitter, finalizer, or expiry caller
- **Stimulus:** Attempts to choose result, amount, destination, eligibility, or policy while invoking a permissionless path.
- **Environment:** Any later-defined permissionless transition.
- **Affected system or artifact:** Settlement outcome, controlled principal, payout/refund destination, and liveness.
- **Expected response:** Permissionless callers MUST submit only deterministic eligible transitions and MUST NOT choose outcome, amount, destination, eligibility, or policy.
- **Response measure:** model_property
- **Acceptance threshold or parameterized criterion:** All permissionless paths derive eligibility and financial effect solely from authoritative state and accepted rules; caller discretion is zero.
- **Architecture-static check:** FIT-007 through FIT-011, FIT-016, and FIT-031 trace permissionless negative authority.
- **Future verification family:** model_check
- **Evidence artifact required:** AIP-3 transition model with permissionless-eligibility and negative-discretion proofs.
- **Blocking decisions:** AIP-3 exact state, deadline, eligibility, and liveness design.
- **Residual risk:** Incorrect later predicates could turn permissionless progress into outcome manipulation.
- **Later owning phase or ADR:** AIP-3
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No exact deadline, expiry rule, timeout outcome, or instruction is defined.

### SEC-QS-006 — Upgrade compromise, malicious replacement, and authority loss

- **Scenario ID:** SEC-QS-006
- **Scenario name:** Upgrade compromise, malicious replacement, and authority loss
- **Quality category:** SEC
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip7_operational
- **Source stakeholders:** STK-001, STK-002, STK-004, STK-006, STK-007, STK-011
- **Source concern categories:** SEC-002 through SEC-005; REL-002; OPS-001; GOV-001
- **Source requirements and decisions:** ASSET-007; ASSET-008; ABUSE-012 through ABUSE-014; proposed ADR-0007; upgrade-authority allocation
- **Related protected assets:** ASSET-001 through ASSET-008; ASSET-026; ASSET-027
- **Related roles:** ROLE-006; ROLE-016; ROLE-017; ROLE-019; ROLE-020
- **Related actions:** ACTION-033 through ACTION-037
- **Related trust boundaries:** TB-010; TB-017
- **Related abuse cases:** ABUSE-012 through ABUSE-014; ABUSE-025
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-031; RESP-010 through RESP-014; DATA-037 through DATA-043; FLOW-014 through FLOW-018; CONFLICT-019 through CONFLICT-022
- **Stimulus source:** Compromised, malicious, unavailable, or lost upgrade-authority controller
- **Stimulus:** Attempts or becomes unable to replace executable logic.
- **Environment:** Any environment retaining an upgrade authority.
- **Affected system or artifact:** Executable program logic, all financial controls, program identity, availability, and assurance.
- **Expected response:** Total-replacement and liveness consequences MUST remain explicit, monitorable, and unmitigated by invented recovery claims.
- **Response measure:** external_assurance
- **Acceptance threshold or parameterized criterion:** UPGRADE_GOVERNANCE_MODEL and SECURITY_ASSURANCE_SCOPE remain unresolved until owner-approved controls and evidence address replacement and loss.
- **Architecture-static check:** FIT-010, FIT-016, FIT-022, FIT-029, FIT-038, and FIT-040 preserve the risk and deferred evidence.
- **Future verification family:** security_review
- **Evidence artifact required:** Owner-approved governance model, deployment provenance, authority monitoring, incident exercises, and external security-review report.
- **Blocking decisions:** UPGRADE_GOVERNANCE_MODEL; ADR-0017; AIP-4; AIP-6; AIP-7; external security review.
- **Residual risk:** A retained authority may replace all logic; a lost authority may eliminate recovery or required upgrades.
- **Later owning phase or ADR:** ADR-0017, AIP-4, AIP-6, AIP-7, and external security review
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No retention, revocation, custody, rotation, multisig, timelock, or recovery mechanism is selected.

### SEC-QS-007 — Hostile frontend substitution and wrong-network detection

- **Scenario ID:** SEC-QS-007
- **Scenario name:** Hostile frontend substitution and wrong-network detection
- **Quality category:** SEC
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip6_integration
- **Source stakeholders:** STK-001, STK-002, STK-003, STK-004, STK-009
- **Source concern categories:** SEC-001; SEC-003; USE-001; USE-002; OPS-001
- **Source requirements and decisions:** PRD-030; PRD-031; PRD-033; PRD-036; TB-003; proposed trust model
- **Related protected assets:** ASSET-001 through ASSET-006; ASSET-015; ASSET-016
- **Related roles:** ROLE-001; ROLE-002; ROLE-012; ROLE-013
- **Related actions:** ACTION-001 through ACTION-013; ACTION-021 through ACTION-028
- **Related trust boundaries:** TB-003; TB-004; TB-014
- **Related abuse cases:** ABUSE-015; ABUSE-016; ABUSE-028
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-018; RESP-001 through RESP-009; DATA-001 through DATA-036; FLOW-003 through FLOW-013; CONFLICT-008 through CONFLICT-011
- **Stimulus source:** Hostile or compromised frontend, injected interface, or mistaken client
- **Stimulus:** Substitutes transaction bytes, acting role, destination, amount, program identity, or network before wallet approval.
- **Environment:** Pre-signing construction and preview.
- **Affected system or artifact:** Signing intent, wallet authorization, financial destinations, network choice, and program identity.
- **Expected response:** Substitution and wrong-network construction MUST be detectable before signing.
- **Response measure:** runtime_metric
- **Acceptance threshold or parameterized criterion:** The future wallet preview and origin-binding behavior meets owner-approved AIP-6 criteria; no latency or comprehension threshold is selected here.
- **Architecture-static check:** FIT-017, FIT-029, and FIT-036 require pre-signing network, role, amount, destination, and identity coverage.
- **Future verification family:** end_to_end_test
- **Evidence artifact required:** AIP-6 signing-preview traces, byte comparisons, wrong-network rejection evidence, and later user-research results.
- **Blocking decisions:** ADR-0018, AIP-6 signing design, and USER_COMPREHENSION_THRESHOLD.
- **Residual risk:** Wallet or interface compromise can still mislead users despite accurate protocol authorization.
- **Later owning phase or ADR:** ADR-0018, AIP-6, and user research
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** A signature authorizes bytes; it does not prove comprehension, service truth, or informed consent.

### SEC-QS-008 — Wallet, custodian, and wrong-role authority containment

- **Scenario ID:** SEC-QS-008
- **Scenario name:** Wallet, custodian, and wrong-role authority containment
- **Quality category:** SEC
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip6_integration
- **Source stakeholders:** STK-001, STK-002, STK-003, STK-004, STK-009, STK-011
- **Source concern categories:** SEC-001 through SEC-004; USE-001; GOV-001
- **Source requirements and decisions:** ABUSE-016; ABUSE-018; ABUSE-028; ROLE-001 through ROLE-006; trust vocabulary; proposed ADR-0007
- **Related protected assets:** ASSET-001 through ASSET-010; ASSET-015; ASSET-016
- **Related roles:** ROLE-001 through ROLE-006; ROLE-013; ROLE-021
- **Related actions:** ACTION-001 through ACTION-020; ACTION-033 through ACTION-035
- **Related trust boundaries:** TB-003; TB-004; TB-008 through TB-010
- **Related abuse cases:** ABUSE-016; ABUSE-018; ABUSE-028
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-031; RESP-001 through RESP-014; DATA-001 through DATA-043; FLOW-003 through FLOW-018; CONFLICT-001 through CONFLICT-011
- **Stimulus source:** Malicious wallet, compromised custodian, or controller signing under the wrong logical role
- **Stimulus:** Provides a valid signature while attempting authority outside the role encoded by the later instruction.
- **Environment:** Any wallet-mediated or custodial signing flow.
- **Affected system or artifact:** Role authorization, financial authority, policy authority, and signing comprehension.
- **Expected response:** A valid signature MUST NOT confer unrelated protocol authority.
- **Response measure:** model_property
- **Acceptance threshold or parameterized criterion:** Every later instruction accepts only the exact role authority required; all unrelated role signatures produce zero durable effect.
- **Architecture-static check:** FIT-007 through FIT-010, FIT-017, FIT-031, and FIT-036 link logical-role boundaries to future enforcement.
- **Future verification family:** end_to_end_test
- **Evidence artifact required:** AIP-3 authorization model, program negative tests, AIP-6 wallet tests, and custody disclosure.
- **Blocking decisions:** GATE-ADR0007-001; AIP-3 instruction authority; AIP-6 wallet implementation.
- **Residual risk:** One controller or custodian may control several addresses; address-level tests cannot prove independence.
- **Later owning phase or ADR:** ADR-0007, AIP-3, AIP-6, and AIP-7 custody governance
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No wallet vendor, custody arrangement, signer list, or account constraint is selected.

### SEC-QS-009 — RPC and indexer deception containment

- **Scenario ID:** SEC-QS-009
- **Scenario name:** RPC and indexer deception containment
- **Quality category:** SEC
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip6_integration
- **Source stakeholders:** STK-001 through STK-004; STK-008; STK-010; STK-011
- **Source concern categories:** SEC-003; COR-001; REL-001 through REL-003; OPS-001
- **Source requirements and decisions:** PI-006; PI-007; TB-005; TB-012 through TB-014; proposed source-of-truth matrix
- **Related protected assets:** ASSET-001 through ASSET-006; ASSET-023 through ASSET-025
- **Related roles:** ROLE-014; ROLE-015; ROLE-022; ROLE-023
- **Related actions:** ACTION-029 through ACTION-032; ACTION-038 through ACTION-040
- **Related trust boundaries:** TB-005; TB-012 through TB-014
- **Related abuse cases:** ABUSE-017; ABUSE-019 through ABUSE-021
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-038; RESP-012 through RESP-018; DATA-037 through DATA-049; FLOW-012 through FLOW-021; CONFLICT-008 through CONFLICT-022
- **Stimulus source:** Malicious, stale, censored, inconsistent, or unavailable RPC/indexer operator
- **Stimulus:** Reports false or incomplete transaction, account, event, finality, or reconciliation state.
- **Environment:** Observation, projection, and downstream durable-effect evaluation.
- **Affected system or artifact:** User-visible status, read model, reconciliation, and downstream automation.
- **Expected response:** RPC or indexer deception MAY mislead or censor but MUST NOT mutate finalized settlement or authorize durable downstream effects.
- **Response measure:** model_property
- **Acceptance threshold or parameterized criterion:** All durable consumers gate on authoritative finalized/reconciled evidence; operational observations have zero financial authority.
- **Architecture-static check:** FIT-015, FIT-017, FIT-028, FIT-029, and FIT-038 trace observation limits and recovery.
- **Future verification family:** fault_injection
- **Evidence artifact required:** AIP-6 multi-observer and divergence tests plus AIP-7 recovery/rebuild exercise records.
- **Blocking decisions:** ADR-0016; RPC_INDEX_RPO_RTO; AIP-5 reconciliation contract; AIP-6 integration.
- **Residual risk:** Deception can delay service, induce wrong user beliefs, or censor access even without settlement authority.
- **Later owning phase or ADR:** ADR-0016, AIP-5, AIP-6, and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** RPC submission, processing, confirmation, finalization, indexing, and reconciliation remain distinct.

### SEC-QS-010 — Release-pipeline artifact substitution rejection

- **Scenario ID:** SEC-QS-010
- **Scenario name:** Release-pipeline artifact substitution rejection
- **Quality category:** SEC
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip7_operational
- **Source stakeholders:** STK-004; STK-007; STK-011; STK-016; STK-017
- **Source concern categories:** SEC-002 through SEC-005; OPS-001; GOV-001
- **Source requirements and decisions:** ABUSE-025; ASSET-026; ASSET-027; TB-017; repository governance
- **Related protected assets:** ASSET-007; ASSET-008; ASSET-026; ASSET-027
- **Related roles:** ROLE-016; ROLE-017; ROLE-019; ROLE-020
- **Related actions:** ACTION-033 through ACTION-037
- **Related trust boundaries:** TB-010; TB-017
- **Related abuse cases:** ABUSE-012; ABUSE-013; ABUSE-025; ABUSE-026
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-031; RESP-010 through RESP-014; DATA-037 through DATA-043; FLOW-014 through FLOW-018; CONFLICT-019 through CONFLICT-022
- **Stimulus source:** Compromised build, release, repository, or deployment operator
- **Stimulus:** Attempts to deploy bytes that differ from the reviewed artifact or recorded provenance.
- **Environment:** Future build, approval, deployment, or upgrade workflow.
- **Affected system or artifact:** Executable logic, program identity, release authorization, and all downstream financial guarantees.
- **Expected response:** Artifact substitution MUST fail closed when reviewed provenance does not match deployment evidence.
- **Response measure:** external_assurance
- **Acceptance threshold or parameterized criterion:** Deployment authorization requires byte-identical, independently verified provenance under a future owner-approved release policy.
- **Architecture-static check:** FIT-022, FIT-025, FIT-029, FIT-037, and FIT-040 require provenance and deferred implementation boundaries.
- **Future verification family:** integration_test
- **Evidence artifact required:** Reproducible artifact hashes, approval record, deployment receipt, program identity/version evidence, and external review.
- **Blocking decisions:** AIP-6 deployment procedure; AIP-7 release authorization; SECURITY_ASSURANCE_SCOPE.
- **Residual risk:** Compromised trusted release actors or unverifiable builds can substitute total program logic.
- **Later owning phase or ADR:** AIP-6 and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No framework, toolchain, build workflow, deployment procedure, or production authority is selected.

### SEC-QS-011 — Repository-governance drift detection

- **Scenario ID:** SEC-QS-011
- **Scenario name:** Repository-governance drift detection
- **Quality category:** SEC
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** architecture_static
- **Source stakeholders:** STK-004; STK-011; STK-016; STK-017; STK-020
- **Source concern categories:** SEC-005; GOV-001; GOV-002; OPS-001
- **Source requirements and decisions:** ABUSE-026; AGENTS.md; ADR governance; accepted owner-decision records
- **Related protected assets:** ASSET-007; ASSET-026; ASSET-027
- **Related roles:** ROLE-019; ROLE-020; ROLE-024
- **Related actions:** ACTION-036; ACTION-037; ACTION-040
- **Related trust boundaries:** TB-017
- **Related abuse cases:** ABUSE-025; ABUSE-026
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; RESP-010 through RESP-018; DATA-037 through DATA-049; FLOW-014 through FLOW-021; CONFLICT-019 through CONFLICT-022
- **Stimulus source:** Repository contributor, reviewer, automation, or owner account
- **Stimulus:** Changes normative status, decision history, authority, or phase authorization without the required record.
- **Environment:** Documentation review and release governance.
- **Affected system or artifact:** Accepted architecture history, owner authority, phase status, and implementation boundary.
- **Expected response:** Silent governance drift MUST be detectable and MUST NOT create an owner decision.
- **Response measure:** static_consistency
- **Acceptance threshold or parameterized criterion:** Every accepted-status or authorization change traces to an explicit owner record; unrecorded changes count is zero.
- **Architecture-static check:** FIT-001 through FIT-005, FIT-022 through FIT-025, and FIT-030 enforce repository and gate traceability.
- **Future verification family:** traceability_check
- **Evidence artifact required:** Repository diff, ADR/status lint output, owner-decision cross-reference, and review sign-off.
- **Blocking decisions:** AIP-2C owner review and future AIP-7 release governance.
- **Residual risk:** A compromised owner account may still issue formally valid but malicious decisions; social governance remains trusted.
- **Later owning phase or ADR:** AIP-2C and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** This scenario preserves owner authority and does not answer any gate.

### SEC-QS-012 — Repository secret-material exclusion

- **Scenario ID:** SEC-QS-012
- **Scenario name:** Repository secret-material exclusion
- **Quality category:** SEC
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** architecture_static
- **Source stakeholders:** STK-004; STK-007; STK-011; STK-016; STK-017
- **Source concern categories:** SEC-004; SEC-005; PRIV-001; GOV-001
- **Source requirements and decisions:** AGENTS.md; SECURITY.md; clean-room provenance policy
- **Related protected assets:** ASSET-017 through ASSET-022; ASSET-026; ASSET-027
- **Related roles:** ROLE-016 through ROLE-020; ROLE-024
- **Related actions:** ACTION-033 through ACTION-040
- **Related trust boundaries:** TB-015 through TB-018
- **Related abuse cases:** ABUSE-022; ABUSE-025; ABUSE-026
- **Related facts, data, flows, or conflicts:** DATA-001 through DATA-018; DATA-037 through DATA-049; FLOW-014 through FLOW-021; CONFLICT-019 through CONFLICT-022
- **Stimulus source:** Contributor, automation, compromised workstation, or mistaken operator
- **Stimulus:** Introduces credentials, private keys, seed phrases, wallet secrets, keypairs, or equivalent secret material.
- **Environment:** Any repository path, staged change, release artifact, fixture, log, or documentation example.
- **Affected system or artifact:** Repository confidentiality, signing authority, deployment trust, and future funds.
- **Expected response:** Repository content MUST contain zero secret or key material.
- **Response measure:** count_or_coverage
- **Acceptance threshold or parameterized criterion:** Secret-material matches requiring review equal zero across every repository file and staged blob.
- **Architecture-static check:** FIT-001, FIT-002, FIT-018, FIT-022, FIT-025, and FIT-040 define repository exclusion and review.
- **Future verification family:** repository_static
- **Evidence artifact required:** Read-only secret scan output with reviewed false positives and exact path coverage.
- **Blocking decisions:** Continuous documentation governance; later AIP-6 and AIP-7 release controls.
- **Residual risk:** Pattern scans can miss novel encodings or falsely match public identifiers.
- **Later owning phase or ADR:** Documentation governance, AIP-6, and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** The GitHub noreply identity is an intentional public email, not a credential.

## 8. Privacy scenarios

### PRIV-QS-001 — Prohibited adapter-ingress data rejection

- **Scenario ID:** PRIV-QS-001
- **Scenario name:** Prohibited adapter-ingress data rejection
- **Quality category:** PRIV
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip5_contract
- **Source stakeholders:** STK-001 through STK-005; STK-012; STK-013
- **Source concern categories:** PRIV-001; PRIV-002; SEC-004; BUS-001
- **Source requirements and decisions:** PRD-004; PRD-021; PRD-022; DATA-001 through DATA-018; proposed on-chain/off-chain boundary
- **Related protected assets:** ASSET-017 through ASSET-022
- **Related roles:** ROLE-018; ROLE-021; ROLE-022
- **Related actions:** ACTION-038 through ACTION-040
- **Related trust boundaries:** TB-001; TB-002; TB-019
- **Related abuse cases:** ABUSE-022; ABUSE-024; ABUSE-027
- **Related facts, data, flows, or conflicts:** DATA-001 through DATA-018; FLOW-001 through FLOW-007; CONFLICT-001; CONFLICT-019
- **Stimulus source:** Source-platform or adapter operator, malformed webhook, or compromised integration
- **Stimulus:** Supplies prohibited fields, raw UUIDs, raw source-system identifiers, or private LuKul payload content.
- **Environment:** Future sanitized asynchronous adapter ingress before any public or durable BumpBox effect.
- **Affected system or artifact:** Adapter contract, private boundary, logs, fixtures, and public payload construction.
- **Expected response:** Adapter ingress MUST reject prohibited fields, raw UUIDs, raw source identifiers, and any private LuKul payload.
- **Response measure:** count_or_coverage
- **Acceptance threshold or parameterized criterion:** Public-schema and accepted-ingress prohibited-field count is exactly zero across 100% of defined adapter fields.
- **Architecture-static check:** FIT-018, FIT-021, FIT-026, FIT-027, and FIT-033 require exclusion and traceability.
- **Future verification family:** integration_test
- **Evidence artifact required:** AIP-5 schema inventory and negative test results with sanitized synthetic fixtures.
- **Blocking decisions:** AIP-5 adapter schema, source authentication, and identifier policy.
- **Residual risk:** Unknown or semantically disguised private fields may evade a literal denylist.
- **Later owning phase or ADR:** AIP-5
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No adapter schema, LuKul access, identifier algorithm, or implementation is defined here.

### PRIV-QS-002 — Public payload identity and service-detail exclusion

- **Scenario ID:** PRIV-QS-002
- **Scenario name:** Public payload identity and service-detail exclusion
- **Quality category:** PRIV
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** architecture_static
- **Source stakeholders:** STK-001 through STK-005; STK-012; STK-013
- **Source concern categories:** PRIV-001; PRIV-002; SEC-004; USE-002
- **Source requirements and decisions:** PRD-004; PRD-044; PRD-045; PI-003; proposed on-chain/off-chain boundary
- **Related protected assets:** ASSET-017 through ASSET-019; ASSET-021
- **Related roles:** ROLE-001 through ROLE-003; ROLE-012; ROLE-018
- **Related actions:** ACTION-001 through ACTION-005; ACTION-038
- **Related trust boundaries:** TB-001 through TB-004; TB-006; TB-007
- **Related abuse cases:** ABUSE-022; ABUSE-024; ABUSE-027
- **Related facts, data, flows, or conflicts:** DATA-001 through DATA-018; FLOW-001 through FLOW-009; CONFLICT-019
- **Stimulus source:** Client, provider, source platform, adapter, frontend, or mistaken operator
- **Stimulus:** Attempts to place human identity, service content, or exact private service timestamps in a public payload.
- **Environment:** Architecture, schema design, transaction construction, event emission, logging, or fixtures.
- **Affected system or artifact:** Public chain state, transactions, events, logs, and index projections.
- **Expected response:** Human identity, service content, and exact private service timestamps MUST remain outside public payloads.
- **Response measure:** binary_architecture_rule
- **Acceptance threshold or parameterized criterion:** Every proposed public classification excludes these fields; prohibited-field allowance count is zero.
- **Architecture-static check:** FIT-018, FIT-019, FIT-021, FIT-026, and FIT-027 inspect public/private classifications and references.
- **Future verification family:** integration_test
- **Evidence artifact required:** AIP-5 schema review and AIP-6 integration traces showing synthetic public payloads only.
- **Blocking decisions:** AIP-5 exact schema and privacy-contract design.
- **Residual risk:** Public addresses, amount, mint, timing, and relationship metadata can still support inference.
- **Later owning phase or ADR:** AIP-5 and external privacy review
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** This exclusion does not imply anonymity, confidentiality, or unlinkability.

### PRIV-QS-003 — Evidence and dispute-narrative exclusion

- **Scenario ID:** PRIV-QS-003
- **Scenario name:** Evidence and dispute-narrative exclusion
- **Quality category:** PRIV
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip5_contract
- **Source stakeholders:** STK-001 through STK-005; STK-012; STK-013
- **Source concern categories:** PRIV-001; PRIV-002; SEC-004; OPS-002
- **Source requirements and decisions:** PRD-004; PRD-045; DATA-006 through DATA-011; proposed on-chain/off-chain boundary
- **Related protected assets:** ASSET-018; ASSET-019; ASSET-021; ASSET-022
- **Related roles:** ROLE-001 through ROLE-004; ROLE-018; ROLE-022
- **Related actions:** ACTION-004 through ACTION-010; ACTION-038 through ACTION-040
- **Related trust boundaries:** TB-001; TB-002; TB-007; TB-008; TB-015
- **Related abuse cases:** ABUSE-007; ABUSE-022; ABUSE-024
- **Related facts, data, flows, or conflicts:** DATA-006 through DATA-011; DATA-044 through DATA-049; FLOW-001; FLOW-002; FLOW-009; FLOW-010; FLOW-019 through FLOW-021; CONFLICT-019
- **Stimulus source:** Disputing party, resolver, evidence-store operator, adapter, logger, or telemetry pipeline
- **Stimulus:** Attempts to put private evidence or a dispute narrative into chain data, events, logs, or telemetry.
- **Environment:** Claim, challenge, resolution, observation, support, or incident handling.
- **Affected system or artifact:** Public state, public event stream, application logs, telemetry, and private evidence store.
- **Expected response:** Evidence and dispute narratives MUST NOT enter chain payloads, events, logs, or telemetry.
- **Response measure:** binary_architecture_rule
- **Acceptance threshold or parameterized criterion:** Evidence/narrative fields in every public or operational schema equal zero.
- **Architecture-static check:** FIT-018, FIT-019, FIT-026, FIT-027, and FIT-033 preserve the exclusion.
- **Future verification family:** integration_test
- **Evidence artifact required:** AIP-5 field inventory, negative schema tests, and sanitized log/telemetry inspection.
- **Blocking decisions:** AIP-5 evidence-access and adapter contracts; EVIDENCE_ACCESS_POLICY.
- **Residual risk:** Operators may leak narratives through free-form support or incident channels outside automated schemas.
- **Later owning phase or ADR:** AIP-5 and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No evidence schema, access mechanism, retention duration, or dispute content is selected.

### PRIV-QS-004 — Commitment disclosure and non-confidentiality

- **Scenario ID:** PRIV-QS-004
- **Scenario name:** Commitment disclosure and non-confidentiality
- **Quality category:** PRIV
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** architecture_static
- **Source stakeholders:** STK-001 through STK-005; STK-011 through STK-013
- **Source concern categories:** PRIV-001; PRIV-002; USE-002; GOV-002
- **Source requirements and decisions:** PI-005; DATA-012 through DATA-015; proposed trust model and on-chain/off-chain boundary
- **Related protected assets:** ASSET-020; ASSET-021
- **Related roles:** ROLE-001 through ROLE-003; ROLE-018; ROLE-022
- **Related actions:** ACTION-001 through ACTION-005; ACTION-038
- **Related trust boundaries:** TB-001 through TB-004; TB-019
- **Related abuse cases:** ABUSE-022; ABUSE-024
- **Related facts, data, flows, or conflicts:** DATA-012 through DATA-015; FLOW-001 through FLOW-007; CONFLICT-019
- **Stimulus source:** Document author, designer, adapter, frontend, or public observer
- **Stimulus:** Treats a commitment as confidentiality, anonymity, encryption, erasure, or protection against equality/guessing attacks.
- **Environment:** Architecture review, future encoding design, UI disclosure, or public observation.
- **Affected system or artifact:** Privacy claims, commitment semantics, public metadata, and user expectations.
- **Expected response:** Commitments MUST disclose equality and guessability limits and MUST NOT be described as confidentiality, anonymity, encryption, or erasure.
- **Response measure:** manual_review
- **Acceptance threshold or parameterized criterion:** Misleading affirmative commitment claims equal zero; every commitment description states linkability and low-entropy risk.
- **Architecture-static check:** FIT-019, FIT-020, FIT-022, FIT-026, FIT-027, and FIT-034 require wording and later vector coverage.
- **Future verification family:** privacy_review
- **Evidence artifact required:** Architecture review record followed by AIP-5 threat model and external privacy-review findings.
- **Blocking decisions:** AIP-5 commitment design and external privacy review.
- **Residual risk:** Even a correctly implemented commitment may enable equality correlation or dictionary guessing.
- **Later owning phase or ADR:** AIP-5 and external privacy review
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No hash, canonicalization, nonce construction, or encoding is selected.

### PRIV-QS-005 — Commitment nonce lifecycle risk

- **Scenario ID:** PRIV-QS-005
- **Scenario name:** Commitment nonce lifecycle risk
- **Quality category:** PRIV
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip5_contract
- **Source stakeholders:** STK-001 through STK-005; STK-011 through STK-013
- **Source concern categories:** PRIV-001; PRIV-002; SEC-004; REL-003
- **Source requirements and decisions:** ASSET-020; DATA-013 through DATA-015; proposed trust model
- **Related protected assets:** ASSET-020; ASSET-021
- **Related roles:** ROLE-001 through ROLE-003; ROLE-018; ROLE-021
- **Related actions:** ACTION-001 through ACTION-005; ACTION-038
- **Related trust boundaries:** TB-001; TB-002; TB-004; TB-019
- **Related abuse cases:** ABUSE-022; ABUSE-024
- **Related facts, data, flows, or conflicts:** DATA-013 through DATA-015; FLOW-001 through FLOW-007; CONFLICT-019
- **Stimulus source:** Client, provider, adapter, custodian, logger, or attacker
- **Stimulus:** Reuses, discloses, predicts, corrupts, or loses a commitment nonce.
- **Environment:** Future commitment creation, storage, verification, recovery, or disclosure.
- **Affected system or artifact:** Commitment unlinkability, verification, recovery, and private-source mapping.
- **Expected response:** Nonce reuse, disclosure, and loss MUST receive explicit lifecycle treatment without inventing encoding or recovery.
- **Response measure:** model_property
- **Acceptance threshold or parameterized criterion:** AIP-5 supplies owner-approved nonce lifecycle properties and golden vectors; no default or algorithm is accepted in AIP-2.
- **Architecture-static check:** FIT-020, FIT-022, FIT-026, FIT-027, and FIT-034 trace the unresolved lifecycle.
- **Future verification family:** property_test
- **Evidence artifact required:** AIP-5 nonce lifecycle specification, property tests, golden vectors, loss analysis, and privacy review.
- **Blocking decisions:** AIP-5 commitment/nonce decisions.
- **Residual risk:** Reuse or disclosure may amplify linkability; loss may make later verification impossible.
- **Later owning phase or ADR:** AIP-5 and external privacy review
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No nonce generation, storage, rotation, recovery, or deletion mechanism is selected.

### PRIV-QS-006 — Public metadata correlation disclosure

- **Scenario ID:** PRIV-QS-006
- **Scenario name:** Public metadata correlation disclosure
- **Quality category:** PRIV
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** architecture_static
- **Source stakeholders:** STK-001 through STK-005; STK-009; STK-012; STK-013
- **Source concern categories:** PRIV-001; PRIV-002; USE-002
- **Source requirements and decisions:** PRD-028; DATA-019 through DATA-043; proposed on-chain/off-chain boundary and trust model
- **Related protected assets:** ASSET-001 through ASSET-006; ASSET-021; ASSET-023; ASSET-024
- **Related roles:** ROLE-001; ROLE-002; ROLE-012 through ROLE-015; ROLE-023
- **Related actions:** ACTION-001 through ACTION-032; ACTION-038 through ACTION-040
- **Related trust boundaries:** TB-003 through TB-014
- **Related abuse cases:** ABUSE-020; ABUSE-022; ABUSE-024
- **Related facts, data, flows, or conflicts:** DATA-019 through DATA-043; FLOW-003 through FLOW-018; CONFLICT-008 through CONFLICT-018
- **Stimulus source:** Public observer, RPC provider, indexer, frontend, or user
- **Stimulus:** Correlates addresses, amount, mint, timing, and repeated relationships.
- **Environment:** Public transaction, account, event, RPC, index, or UI observation.
- **Affected system or artifact:** User privacy expectations, public metadata, relationship inference, and UX disclosures.
- **Expected response:** Public address, amount, mint, timing, and relationship correlation MUST be disclosed.
- **Response measure:** binary_architecture_rule
- **Acceptance threshold or parameterized criterion:** Every public-data and signing disclosure names linkability; anonymity or confidentiality claim count is zero.
- **Architecture-static check:** FIT-019, FIT-020, FIT-026, FIT-027, FIT-036, and FIT-040 require disclosure and future review.
- **Future verification family:** privacy_review
- **Evidence artifact required:** Document/UI disclosure review, data-flow inventory, and external privacy assessment.
- **Blocking decisions:** AIP-6 UX design and external privacy review.
- **Residual risk:** Disclosure cannot prevent public correlation or downstream copying.
- **Later owning phase or ADR:** AIP-6 and external privacy review
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** Public pseudonymous addresses are not treated as anonymous identities.

### PRIV-QS-007 — Indexer amplification without anonymity or deletion claims

- **Scenario ID:** PRIV-QS-007
- **Scenario name:** Indexer amplification without anonymity or deletion claims
- **Quality category:** PRIV
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** external_review
- **Source stakeholders:** STK-001 through STK-005; STK-008; STK-012; STK-013
- **Source concern categories:** PRIV-001; PRIV-002; OPS-002; GOV-002
- **Source requirements and decisions:** ASSET-024; DATA-037 through DATA-049; public-chain privacy rules
- **Related protected assets:** ASSET-021; ASSET-023 through ASSET-025
- **Related roles:** ROLE-014; ROLE-015; ROLE-022; ROLE-023
- **Related actions:** ACTION-029 through ACTION-032; ACTION-038 through ACTION-040
- **Related trust boundaries:** TB-005; TB-012 through TB-015
- **Related abuse cases:** ABUSE-019 through ABUSE-022
- **Related facts, data, flows, or conflicts:** FACT-032 through FACT-038; RESP-015 through RESP-018; DATA-037 through DATA-049; FLOW-015 through FLOW-021; CONFLICT-012 through CONFLICT-022
- **Stimulus source:** Indexer, explorer, analytics operator, data broker, or public observer
- **Stimulus:** Aggregates otherwise scattered public history and exposes searchable relationship patterns.
- **Environment:** Public-chain indexing, read-model publication, deletion request, or privacy review.
- **Affected system or artifact:** Public metadata, read model, user linkability, retention expectations, and deletion claims.
- **Expected response:** Indexing amplification MUST NOT be represented as anonymity or deletion.
- **Response measure:** manual_review
- **Acceptance threshold or parameterized criterion:** All indexing/retention statements distinguish off-chain removal from persistent public-chain history.
- **Architecture-static check:** FIT-019, FIT-020, FIT-022, FIT-026, FIT-027, and FIT-040 require explicit amplification limits.
- **Future verification family:** privacy_review
- **Evidence artifact required:** External privacy-review report covering aggregation, retention, and irreversibility.
- **Blocking decisions:** External privacy review and AIP-7 retention/operations policy.
- **Residual risk:** Third parties can retain and re-index public data after BumpBox deletes its own copies.
- **Later owning phase or ADR:** External privacy review and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No indexer vendor, retention duration, or deletion guarantee is selected.

### PRIV-QS-008 — Private-evidence access and public-history persistence

- **Scenario ID:** PRIV-QS-008
- **Scenario name:** Private-evidence access and public-history persistence
- **Quality category:** PRIV
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** external_review
- **Source stakeholders:** STK-001 through STK-006; STK-012; STK-013
- **Source concern categories:** PRIV-001; PRIV-002; SEC-004; GOV-002
- **Source requirements and decisions:** ASSET-019; TB-015; proposed trust model and on-chain/off-chain boundary
- **Related protected assets:** ASSET-018; ASSET-019; ASSET-021; ASSET-022
- **Related roles:** ROLE-001 through ROLE-004; ROLE-018; ROLE-022
- **Related actions:** ACTION-004 through ACTION-010; ACTION-038 through ACTION-040
- **Related trust boundaries:** TB-015; TB-019
- **Related abuse cases:** ABUSE-007; ABUSE-022; ABUSE-024; ABUSE-027
- **Related facts, data, flows, or conflicts:** DATA-006 through DATA-011; DATA-044 through DATA-049; FLOW-019 through FLOW-021; CONFLICT-019
- **Stimulus source:** Unauthorized operator, compromised evidence store, disputing party, or deletion requester
- **Stimulus:** Attempts unauthorized evidence access or assumes off-chain deletion erases public chain history.
- **Environment:** Private evidence handling, incident response, retention, or deletion workflow.
- **Affected system or artifact:** Private evidence, access logs, retention, user privacy, and public-history expectations.
- **Expected response:** Private-evidence access MUST be authorization-scoped, and off-chain deletion MUST NOT be represented as erasing chain history.
- **Response measure:** external_assurance
- **Acceptance threshold or parameterized criterion:** EVIDENCE_ACCESS_POLICY defines reviewed access and evidence; public-history persistence is disclosed with zero erasure claims.
- **Architecture-static check:** FIT-017 through FIT-020, FIT-022, FIT-026, FIT-027, and FIT-040 trace access and irreversibility.
- **Future verification family:** privacy_review
- **Evidence artifact required:** AIP-5 access-control specification, AIP-7 operational audit evidence, and external privacy-review report.
- **Blocking decisions:** EVIDENCE_ACCESS_POLICY; AIP-5; AIP-7; external privacy review.
- **Residual risk:** Authorized insiders can misuse evidence; public metadata remains irreversible.
- **Later owning phase or ADR:** AIP-5, AIP-7, and external privacy review
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No evidence store, access-control technology, retention duration, or legal basis is selected.

### PRIV-QS-009 — Sensitive log, telemetry, and fixture exclusion

- **Scenario ID:** PRIV-QS-009
- **Scenario name:** Sensitive log, telemetry, and fixture exclusion
- **Quality category:** PRIV
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip6_integration
- **Source stakeholders:** STK-001 through STK-005; STK-007; STK-008; STK-012; STK-013
- **Source concern categories:** PRIV-001; PRIV-002; SEC-004; OPS-002
- **Source requirements and decisions:** PRD-021; PRD-037; logging, telemetry, and fixture rules in proposed on-chain/off-chain boundary
- **Related protected assets:** ASSET-017 through ASSET-022; ASSET-024; ASSET-025
- **Related roles:** ROLE-014 through ROLE-018; ROLE-022; ROLE-023
- **Related actions:** ACTION-029 through ACTION-040
- **Related trust boundaries:** TB-012 through TB-019
- **Related abuse cases:** ABUSE-019 through ABUSE-025; ABUSE-027
- **Related facts, data, flows, or conflicts:** DATA-001 through DATA-018; DATA-044 through DATA-049; FLOW-015 through FLOW-021; CONFLICT-012 through CONFLICT-022
- **Stimulus source:** Developer, operator, test author, adapter, indexer, logger, or telemetry collector
- **Stimulus:** Introduces private, sensitive, real, or non-synthetic content into logs, telemetry, or fixtures.
- **Environment:** Development, integration, testing, operations, incident response, or support.
- **Affected system or artifact:** Repository, test evidence, operational logs, telemetry, privacy boundary, and provenance.
- **Expected response:** Logs, telemetry, and fixtures MUST contain zero sensitive, private, or non-synthetic records.
- **Response measure:** count_or_coverage
- **Acceptance threshold or parameterized criterion:** Prohibited or real-data findings equal zero across 100% of defined log, telemetry, and fixture fields/artifacts.
- **Architecture-static check:** FIT-001, FIT-002, FIT-018, FIT-021, FIT-026, FIT-027, FIT-033, and FIT-040 require exclusion.
- **Future verification family:** integration_test
- **Evidence artifact required:** AIP-5 schema tests, AIP-6 artifact scans, synthetic-fixture provenance, and privacy review.
- **Blocking decisions:** AIP-5 logging/fixture contracts; AIP-6 implementation; external privacy review.
- **Residual risk:** Free-form text and screenshots may evade structural checks.
- **Later owning phase or ADR:** AIP-5, AIP-6, AIP-7, and external privacy review
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No real customer, health, fitness, nutrition, readiness, injury, medical, or biometric data is authorized.

## 9. Correctness scenarios

### COR-QS-001 — One authority per material fact and lifecycle point

- **Scenario ID:** COR-QS-001
- **Scenario name:** One authority per material fact and lifecycle point
- **Quality category:** COR
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** architecture_static
- **Source stakeholders:** STK-001 through STK-020
- **Source concern categories:** COR-001; COR-002; GOV-001; OPS-001
- **Source requirements and decisions:** FACT-001 through FACT-038; RESP-001 through RESP-018; proposed source-of-truth matrix
- **Related protected assets:** ASSET-001 through ASSET-028
- **Related roles:** ROLE-001 through ROLE-024
- **Related actions:** ACTION-001 through ACTION-040
- **Related trust boundaries:** TB-001 through TB-020
- **Related abuse cases:** ABUSE-001 through ABUSE-028
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022
- **Stimulus source:** Architecture author, integration, program, observer, or operator
- **Stimulus:** Introduces a material fact without one named authority at a lifecycle point or assigns competing authorities.
- **Environment:** Architecture review and every later specification handoff.
- **Affected system or artifact:** Private source truth, settlement truth, derived state, reconciliation, and downstream decisions.
- **Expected response:** Every material fact at every named lifecycle point MUST have exactly one authority.
- **Response measure:** count_or_coverage
- **Acceptance threshold or parameterized criterion:** 100% of FACT-001 through FACT-038 and RESP-001 through RESP-018 have exactly one authority per named lifecycle point.
- **Architecture-static check:** FIT-004 through FIT-006, FIT-026, and FIT-027 count and resolve assignments.
- **Future verification family:** architecture_lint
- **Evidence artifact required:** Authority inventory report with zero missing or competing lifecycle authorities.
- **Blocking decisions:** AIP-2C owner disposition of the source-of-truth specification.
- **Residual risk:** Later implementation can violate an accepted assignment even if documentation is complete.
- **Later owning phase or ADR:** AIP-2C and every later phase
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** This static completeness rule is not evidence of program correctness.

### COR-QS-002 — Derived-state non-authority

- **Scenario ID:** COR-QS-002
- **Scenario name:** Derived-state non-authority
- **Quality category:** COR
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** architecture_static
- **Source stakeholders:** STK-001 through STK-004; STK-008; STK-010; STK-011
- **Source concern categories:** COR-001; COR-002; OPS-001; REL-001
- **Source requirements and decisions:** PI-006; PI-007; proposed source-of-truth matrix and authority matrix
- **Related protected assets:** ASSET-001 through ASSET-006; ASSET-023 through ASSET-025
- **Related roles:** ROLE-012; ROLE-014; ROLE-015; ROLE-022; ROLE-023
- **Related actions:** ACTION-029 through ACTION-032; ACTION-038 through ACTION-040
- **Related trust boundaries:** TB-005; TB-012 through TB-014
- **Related abuse cases:** ABUSE-017; ABUSE-019 through ABUSE-021
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-038; RESP-012 through RESP-018; DATA-037 through DATA-049; FLOW-012 through FLOW-021; CONFLICT-008 through CONFLICT-022
- **Stimulus source:** Frontend, RPC, indexer, reconciler, read model, adapter, or source projection
- **Stimulus:** Attempts to overwrite authoritative private or finalized settlement truth with derived or observed state.
- **Environment:** Observation, projection, reconciliation, retry, or operator intervention.
- **Affected system or artifact:** Material facts, settlement status, source intent, downstream durable effects, and user display.
- **Expected response:** Derived systems MUST NOT overwrite authoritative private or settlement truth.
- **Response measure:** binary_architecture_rule
- **Acceptance threshold or parameterized criterion:** Every derived system has zero authority to mutate its source fact; corrections flow only from the named authority.
- **Architecture-static check:** FIT-005, FIT-006, FIT-015, FIT-017, FIT-026, and FIT-027 check boundary and authority assignments.
- **Future verification family:** model_check
- **Evidence artifact required:** AIP-5 reconciliation model and AIP-6 integration tests showing derived-state isolation.
- **Blocking decisions:** AIP-5 reconciliation contract and AIP-6 observer implementation.
- **Residual risk:** Derived systems can still mislead or trigger unauthorized downstream actions if consumers ignore the boundary.
- **Later owning phase or ADR:** AIP-5 and AIP-6
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** Operational repair may rebuild projections but cannot repair financial truth.

### COR-QS-003 — Qualified lifecycle vocabulary and unknown-state preservation

- **Scenario ID:** COR-QS-003
- **Scenario name:** Qualified lifecycle vocabulary and unknown-state preservation
- **Quality category:** COR
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** architecture_static
- **Source stakeholders:** STK-001 through STK-004; STK-008 through STK-011
- **Source concern categories:** COR-001; COR-002; REL-001; OPS-001; USE-001
- **Source requirements and decisions:** PRD-018; PRD-034; PRD-038; proposed source-of-truth matrix
- **Related protected assets:** ASSET-011 through ASSET-016; ASSET-023 through ASSET-025
- **Related roles:** ROLE-012 through ROLE-015; ROLE-022; ROLE-023
- **Related actions:** ACTION-029 through ACTION-032; ACTION-038 through ACTION-040
- **Related trust boundaries:** TB-005; TB-012 through TB-014
- **Related abuse cases:** ABUSE-017; ABUSE-019 through ABUSE-021
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; RESP-012 through RESP-018; DATA-037 through DATA-049; FLOW-012 through FLOW-021; CONFLICT-008 through CONFLICT-018
- **Stimulus source:** RPC, indexer, reconciler, frontend, or user-facing status component
- **Stimulus:** Collapses intent, submitted, processed, confirmed, finalized, indexed, reconciled, rejected, unavailable, or unknown into an unqualified success state.
- **Environment:** Submission, observation, retry, recovery, or UI display.
- **Affected system or artifact:** Transaction status, settlement interpretation, user action, and downstream durable effects.
- **Expected response:** Unknown remains unknown, and intent, submitted, processed, confirmed, finalized, indexed, and reconciled MUST remain distinct.
- **Response measure:** static_consistency
- **Acceptance threshold or parameterized criterion:** All normative status terms have distinct definitions and zero unqualified success aliases.
- **Architecture-static check:** FIT-005, FIT-022, FIT-028, and FIT-029 compare terminology and references.
- **Future verification family:** architecture_lint
- **Evidence artifact required:** Vocabulary consistency report and later AIP-6 status-mapping integration tests.
- **Blocking decisions:** ADR-0016 and AIP-6 status implementation.
- **Residual risk:** Providers or users may still misinterpret a technically accurate but confusing status.
- **Later owning phase or ADR:** ADR-0016, AIP-6, and user research
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No confirmation time, retry interval, or finality duration is selected.

### COR-QS-004 — Reconciliation under missing or conflicting observations

- **Scenario ID:** COR-QS-004
- **Scenario name:** Reconciliation under missing or conflicting observations
- **Quality category:** COR
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip5_contract
- **Source stakeholders:** STK-001 through STK-004; STK-008; STK-010; STK-011
- **Source concern categories:** COR-001; COR-002; REL-001 through REL-003; OPS-001
- **Source requirements and decisions:** CONFLICT-008 through CONFLICT-018; FLOW-012 through FLOW-018; proposed source-of-truth matrix
- **Related protected assets:** ASSET-011 through ASSET-016; ASSET-023 through ASSET-025
- **Related roles:** ROLE-014; ROLE-015; ROLE-022; ROLE-023
- **Related actions:** ACTION-029 through ACTION-032; ACTION-038 through ACTION-040
- **Related trust boundaries:** TB-005; TB-012 through TB-014
- **Related abuse cases:** ABUSE-017; ABUSE-019 through ABUSE-021
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; RESP-012 through RESP-018; DATA-037 through DATA-049; FLOW-012 through FLOW-018; CONFLICT-008 through CONFLICT-018
- **Stimulus source:** RPC provider, indexer, reconciler, event stream, or account observer
- **Stimulus:** Finds a missing event, missing account state, provider disagreement, unsupported observation, or projection divergence.
- **Environment:** Reconciliation and recovery before any durable downstream effect.
- **Affected system or artifact:** Read model, transaction status, settlement projection, and downstream eligibility.
- **Expected response:** The system MUST reconcile against authoritative state rather than fabricate truth.
- **Response measure:** model_property
- **Acceptance threshold or parameterized criterion:** Every listed conflict maps to an explicit unavailable/unknown, rebuild, or fail-closed response with zero derived financial authority.
- **Architecture-static check:** FIT-005, FIT-015, FIT-017, FIT-026 through FIT-029, and FIT-038 cover conflict handling.
- **Future verification family:** fault_injection
- **Evidence artifact required:** AIP-5 conflict contract plus AIP-6 fault-injection traces and reconciliation artifacts.
- **Blocking decisions:** ADR-0016; AIP-5 event/reconciliation contract; AIP-6 implementation.
- **Residual risk:** History gaps or correlated provider faults can delay convergence and user-visible truth.
- **Later owning phase or ADR:** ADR-0016, AIP-5, AIP-6, and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No cursor, queue, retry algorithm, database, or RPC vendor is selected.

### COR-QS-005 — Unsupported version fails closed

- **Scenario ID:** COR-QS-005
- **Scenario name:** Unsupported version fails closed
- **Quality category:** COR
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip6_integration
- **Source stakeholders:** STK-003; STK-004; STK-007; STK-008; STK-010; STK-011
- **Source concern categories:** COR-001; COMP-001; COMP-002; OPS-001
- **Source requirements and decisions:** Version FACT/DATA records; proposed source-of-truth and on-chain/off-chain specifications
- **Related protected assets:** ASSET-007; ASSET-023 through ASSET-027
- **Related roles:** ROLE-012; ROLE-014 through ROLE-017; ROLE-022; ROLE-023
- **Related actions:** ACTION-029 through ACTION-040
- **Related trust boundaries:** TB-005; TB-010; TB-012 through TB-017
- **Related abuse cases:** ABUSE-017; ABUSE-019 through ABUSE-021; ABUSE-025
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; DATA-037 through DATA-049; FLOW-012 through FLOW-021; CONFLICT-015; CONFLICT-019 through CONFLICT-022
- **Stimulus source:** Program upgrade, incompatible decoder, client, RPC, indexer, or deployment operator
- **Stimulus:** Presents an unsupported account, event, instruction, or program version.
- **Environment:** Decode, submission, indexing, reconciliation, or deployment verification.
- **Affected system or artifact:** Program/client/indexer compatibility, read model, and durable effect eligibility.
- **Expected response:** Unsupported account, event, or program versions MUST fail closed.
- **Response measure:** binary_architecture_rule
- **Acceptance threshold or parameterized criterion:** Every future version parser rejects unsupported versions before authority or durable effects are inferred.
- **Architecture-static check:** FIT-003 through FIT-005, FIT-022, FIT-026, FIT-027, FIT-035, and FIT-037 require version coverage.
- **Future verification family:** integration_test
- **Evidence artifact required:** AIP-4 version policy and AIP-6 mismatch/decoder integration-test artifacts.
- **Blocking decisions:** AIP-4 account/event versioning and AIP-6 implementation.
- **Residual risk:** A supported but semantically incompatible version may evade a shallow version check.
- **Later owning phase or ADR:** AIP-4 and AIP-6
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No account layout, event schema, version number, or migration procedure is selected.

### COR-QS-006 — Source corrections without settlement rewriting

- **Scenario ID:** COR-QS-006
- **Scenario name:** Source corrections without settlement rewriting
- **Quality category:** COR
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip5_contract
- **Source stakeholders:** STK-001 through STK-005; STK-008; STK-011
- **Source concern categories:** COR-001; COR-002; COMP-001; REL-001
- **Source requirements and decisions:** PRD-020; PRD-046; conflict records; proposed source-of-truth matrix
- **Related protected assets:** ASSET-017; ASSET-018; ASSET-021; ASSET-011 through ASSET-014
- **Related roles:** ROLE-018; ROLE-021; ROLE-022; ROLE-023
- **Related actions:** ACTION-001 through ACTION-013; ACTION-038 through ACTION-040
- **Related trust boundaries:** TB-001; TB-002; TB-006; TB-007; TB-019
- **Related abuse cases:** ABUSE-024; ABUSE-027
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-024; RESP-001 through RESP-011; DATA-001 through DATA-036; FLOW-001 through FLOW-013; CONFLICT-001 through CONFLICT-007; CONFLICT-019
- **Stimulus source:** Source platform, adapter, client, provider, or reconciliation process
- **Stimulus:** Receives a corrected source record before or after finalized financial settlement.
- **Environment:** Pre-settlement intent update or post-finalization source correction.
- **Affected system or artifact:** Private source truth, agreement intent, commitment mapping, and finalized settlement.
- **Expected response:** A pre-settlement correction MAY update intent; a post-finalization correction MUST NOT rewrite settlement.
- **Response measure:** model_property
- **Acceptance threshold or parameterized criterion:** Future contracts distinguish correction eligibility by authoritative lifecycle point and expose zero post-finalization rewrite path.
- **Architecture-static check:** FIT-005, FIT-006, FIT-015, FIT-017, FIT-026, FIT-027, and FIT-033 trace lifecycle ownership.
- **Future verification family:** property_test
- **Evidence artifact required:** AIP-5 revision/idempotency properties and reconciliation tests across pre/post-finalization cases.
- **Blocking decisions:** AIP-3 lifecycle model and AIP-5 revision/reconciliation contract.
- **Residual risk:** Incorrect source-version ordering can create stale intent or inconsistent user displays.
- **Later owning phase or ADR:** AIP-3 and AIP-5
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No revision algorithm, source schema, idempotency key, or exact transition is selected.

### COR-QS-007 — Controlled-liability and raw-balance separation

- **Scenario ID:** COR-QS-007
- **Scenario name:** Controlled-liability and raw-balance separation
- **Quality category:** COR
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip4_accounting
- **Source stakeholders:** STK-001 through STK-004; STK-006; STK-011
- **Source concern categories:** COR-001; COR-002; SEC-001; GOV-001
- **Source requirements and decisions:** PI-012; ACTION-013; FACT-018 through FACT-024; proposed authority matrix
- **Related protected assets:** ASSET-001 through ASSET-006; ASSET-014
- **Related roles:** ROLE-001; ROLE-002; ROLE-005; ROLE-009 through ROLE-011
- **Related actions:** ACTION-001 through ACTION-003; ACTION-009 through ACTION-013; ACTION-021 through ACTION-028
- **Related trust boundaries:** TB-006 through TB-011
- **Related abuse cases:** ABUSE-001 through ABUSE-011; ABUSE-015
- **Related facts, data, flows, or conflicts:** FACT-018 through FACT-024; RESP-007 through RESP-011; DATA-027 through DATA-036; FLOW-011 through FLOW-014; CONFLICT-006 through CONFLICT-011
- **Stimulus source:** External token holder, caller, administrator, observer, or accounting implementation
- **Stimulus:** Creates or observes a raw token balance different from later-defined controlled liability.
- **Environment:** Funding, unsolicited deposit, claim settlement, refund, surplus, or closure.
- **Affected system or artifact:** Controlled principal, liability, surplus classification, payout/refund eligibility, and accounting reports.
- **Expected response:** Raw token balance MUST NOT redefine controlled liability or surplus.
- **Response measure:** financial_invariant
- **Acceptance threshold or parameterized criterion:** AIP-4 defines and proves controlled-liability equations; arbitrary raw-balance reclassification paths equal zero.
- **Architecture-static check:** FIT-011, FIT-012, FIT-016, FIT-022, FIT-026, FIT-027, and FIT-032 preserve the required property.
- **Future verification family:** property_test
- **Evidence artifact required:** AIP-4 accounting model and property-test results including unsolicited-deposit and surplus cases.
- **Blocking decisions:** AIP-4 custody/accounting, surplus, rent, and closure decisions.
- **Residual risk:** Incorrect accounting can strand or misdirect value even with correct token ownership.
- **Later owning phase or ADR:** AIP-4
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No liability equation, surplus recipient, rent recipient, token-account model, or closure order is selected.

### COR-QS-008 — Authoritative payout and refund destination binding

- **Scenario ID:** COR-QS-008
- **Scenario name:** Authoritative payout and refund destination binding
- **Quality category:** COR
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip4_accounting
- **Source stakeholders:** STK-001 through STK-004; STK-006; STK-011
- **Source concern categories:** COR-001; SEC-001 through SEC-003; USE-001
- **Source requirements and decisions:** PRD-014; PI-002; negative-authority catalogue; proposed authority matrix
- **Related protected assets:** ASSET-001 through ASSET-006; ASSET-012; ASSET-013
- **Related roles:** ROLE-001 through ROLE-005; ROLE-009 through ROLE-011
- **Related actions:** ACTION-001 through ACTION-015; ACTION-021 through ACTION-028
- **Related trust boundaries:** TB-006 through TB-011
- **Related abuse cases:** ABUSE-002 through ABUSE-011; ABUSE-015; ABUSE-018
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-024; RESP-001 through RESP-011; DATA-019 through DATA-036; FLOW-008 through FLOW-014; CONFLICT-001 through CONFLICT-011
- **Stimulus source:** Caller, provider, claim submitter, resolver, administrator, frontend, or substituted account
- **Stimulus:** Attempts to select or replace provider-payout or client-refund destination.
- **Environment:** Funding, approval, finalization, resolution, refund, or closeout.
- **Affected system or artifact:** Controlled principal, provider entitlement, client entitlement, and destination integrity.
- **Expected response:** Provider-payout and client-refund destinations MUST derive from authoritative agreement rules and MUST NOT be caller selected.
- **Response measure:** financial_invariant
- **Acceptance threshold or parameterized criterion:** All future payout/refund paths bind destinations to authoritative agreement data; caller-selected destination paths equal zero.
- **Architecture-static check:** FIT-009 through FIT-016, FIT-026, FIT-027, FIT-031, and FIT-032 trace destination negative authority.
- **Future verification family:** property_test
- **Evidence artifact required:** AIP-4 destination-binding model and substitution property-test results.
- **Blocking decisions:** AIP-3 instruction authority and AIP-4 account/custody design.
- **Residual risk:** Compromised upgrade logic can replace even correctly modeled destination guards.
- **Later owning phase or ADR:** AIP-3 and AIP-4
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No destination account layout, PDA authority, token CPI, or instruction account list is selected.

### COR-QS-009 — Single release of controlled principal

- **Scenario ID:** COR-QS-009
- **Scenario name:** Single release of controlled principal
- **Quality category:** COR
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip4_accounting
- **Source stakeholders:** STK-001 through STK-004; STK-006; STK-011
- **Source concern categories:** COR-001; COR-002; SEC-001; REL-002
- **Source requirements and decisions:** PRD-012; PI-001; proposed authority and source-of-truth specifications
- **Related protected assets:** ASSET-001 through ASSET-006; ASSET-011 through ASSET-014
- **Related roles:** ROLE-001 through ROLE-005; ROLE-009 through ROLE-011
- **Related actions:** ACTION-006 through ACTION-013; ACTION-021 through ACTION-028
- **Related trust boundaries:** TB-006 through TB-011
- **Related abuse cases:** ABUSE-002 through ABUSE-008; ABUSE-015
- **Related facts, data, flows, or conflicts:** FACT-009 through FACT-024; RESP-005 through RESP-011; DATA-022 through DATA-036; FLOW-009 through FLOW-014; CONFLICT-001 through CONFLICT-011
- **Stimulus source:** Any authorized, repeated, replayed, permissionless, or adversarial caller
- **Stimulus:** Attempts a second release for the same claim or controlled entitlement.
- **Environment:** Any later-defined approval, optimistic finalization, resolver decision, retry, or replay path.
- **Affected system or artifact:** Controlled principal, payout/refund entitlement, claim finality, and accounting.
- **Expected response:** A claim MUST NOT release controlled principal more than once.
- **Response measure:** financial_invariant
- **Acceptance threshold or parameterized criterion:** AIP-4 property tests establish at-most-once controlled-principal release across all AIP-3 reachable paths.
- **Architecture-static check:** FIT-011, FIT-016, FIT-022, FIT-026, FIT-027, FIT-031, and FIT-032 require the later invariant.
- **Future verification family:** property_test
- **Evidence artifact required:** AIP-3 reachable-state model plus AIP-4 replay, duplicate, and cross-path property-test results.
- **Blocking decisions:** AIP-3 states/terminality and AIP-4 accounting equations.
- **Residual risk:** Incomplete path enumeration can miss double-release combinations.
- **Later owning phase or ADR:** AIP-3 and AIP-4
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No exact state, transition, terminality rule, or accounting equation is selected.

### COR-QS-010 — Financial conservation across every transition

- **Scenario ID:** COR-QS-010
- **Scenario name:** Financial conservation across every transition
- **Quality category:** COR
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip4_accounting
- **Source stakeholders:** STK-001 through STK-004; STK-006; STK-011
- **Source concern categories:** COR-001; COR-002; SEC-001; GOV-001
- **Source requirements and decisions:** PRD-012; PRD-015; PRD-016; PI-008; PI-012; proposed authority matrix
- **Related protected assets:** ASSET-001 through ASSET-006; ASSET-012 through ASSET-014; ASSET-028
- **Related roles:** ROLE-001 through ROLE-006; ROLE-009 through ROLE-011
- **Related actions:** ACTION-001 through ACTION-028; ACTION-033 through ACTION-035
- **Related trust boundaries:** TB-006 through TB-011
- **Related abuse cases:** ABUSE-001 through ABUSE-015
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-024; RESP-001 through RESP-011; DATA-019 through DATA-036; FLOW-008 through FLOW-014; CONFLICT-001 through CONFLICT-011
- **Stimulus source:** Any protocol caller, upgrade, token transfer, unsolicited depositor, or accounting implementation
- **Stimulus:** Executes a later-defined financial transition under normal, duplicate, adversarial, or recovery conditions.
- **Environment:** Funding, claim, payout, refund, expiry, cancellation, surplus, pause, or closure paths.
- **Affected system or artifact:** Controlled principal, provider/client entitlements, surplus, rent, and vault/account balances.
- **Expected response:** Every financial transition MUST preserve later-defined conservation equations.
- **Response measure:** financial_invariant
- **Acceptance threshold or parameterized criterion:** BOUNDED_EXIT_PROOF_CRITERIA and owner-approved AIP-4 conservation equations hold for 100% of reachable financial transitions.
- **Architecture-static check:** FIT-011, FIT-016, FIT-022, FIT-026, FIT-027, FIT-031, and FIT-032 trace the invariant and unresolved equation owner.
- **Future verification family:** property_test
- **Evidence artifact required:** AIP-3 reachable-transition model and AIP-4 conservation/property-test report.
- **Blocking decisions:** BOUNDED_EXIT_PROOF_CRITERIA; AIP-3 state model; AIP-4 accounting model.
- **Residual risk:** A missed transition, token behavior, rent, or unsolicited deposit can invalidate conservation.
- **Later owning phase or ADR:** AIP-3 and AIP-4
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No custody, controlled-liability, surplus, rent, closure, or pause equation is selected.

## 10. Reliability, availability, and recoverability scenarios

### REL-QS-001 — Authority-preserving dependency outage

- **Scenario ID:** REL-QS-001
- **Scenario name:** Authority-preserving dependency outage
- **Quality category:** REL
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip5_contract
- **Source stakeholders:** STK-001 through STK-005; STK-008 through STK-011
- **Source concern categories:** REL-001 through REL-003; COR-001; BUS-001
- **Source requirements and decisions:** PRD-002; PRD-022; PI-004; PI-010; proposed system context and source-of-truth matrix
- **Related protected assets:** ASSET-001 through ASSET-028
- **Related roles:** ROLE-001 through ROLE-024
- **Related actions:** ACTION-001 through ACTION-040
- **Related trust boundaries:** TB-001 through TB-020
- **Related abuse cases:** ABUSE-017; ABUSE-019 through ABUSE-024; ABUSE-027
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-008 through CONFLICT-022
- **Stimulus source:** BumpBox, Solana, source platform, network, or dependency outage
- **Stimulus:** Makes one or more systems unavailable or unable to produce a trustworthy observation.
- **Environment:** Normal or degraded operation before or after transaction submission.
- **Affected system or artifact:** Private-source workflow, settlement workflow, user status, observation, and recovery.
- **Expected response:** Independent authorities MUST remain intact and no component may fabricate a result.
- **Response measure:** model_property
- **Acceptance threshold or parameterized criterion:** Every failure-independence case has an explicit unavailable/unknown or independently operable response with zero fabricated authority transfer.
- **Architecture-static check:** FIT-005, FIT-006, FIT-015 through FIT-017, FIT-021, FIT-026, FIT-027, and FIT-038 trace failure behavior.
- **Future verification family:** fault_injection
- **Evidence artifact required:** AIP-5 dependency contract plus AIP-6/AIP-7 fault-injection and degraded-operation evidence.
- **Blocking decisions:** AIP-5 boundary contracts; AIP-6 integration; AIP-7 operational design.
- **Residual risk:** Concurrent failures can delay all useful progress even while authority remains correct.
- **Later owning phase or ADR:** AIP-5, AIP-6, and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No availability percentage, retry interval, or production SLO is selected.

### REL-QS-002 — RPC stale, unavailable, or disagreeing observation

- **Scenario ID:** REL-QS-002
- **Scenario name:** RPC stale, unavailable, or disagreeing observation
- **Quality category:** REL
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip6_integration
- **Source stakeholders:** STK-001 through STK-004; STK-008; STK-010; STK-011
- **Source concern categories:** REL-001 through REL-003; COR-001; OPS-001
- **Source requirements and decisions:** CONFLICT-009; CONFLICT-016; TB-005; proposed source-of-truth matrix
- **Related protected assets:** ASSET-011 through ASSET-016; ASSET-023 through ASSET-025
- **Related roles:** ROLE-012; ROLE-014; ROLE-015; ROLE-023
- **Related actions:** ACTION-029 through ACTION-032; ACTION-038 through ACTION-040
- **Related trust boundaries:** TB-005; TB-012 through TB-014
- **Related abuse cases:** ABUSE-017; ABUSE-019 through ABUSE-021
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; RESP-012 through RESP-018; DATA-037 through DATA-049; FLOW-012 through FLOW-021; CONFLICT-008 through CONFLICT-018
- **Stimulus source:** Unavailable, stale, partitioned, or disagreeing RPC observations
- **Stimulus:** Cannot establish a consistent authoritative transaction/account observation.
- **Environment:** Submission follow-up, status display, reconciliation, or durable-effect gating.
- **Affected system or artifact:** User-visible status, index projection, reconciliation, and downstream action.
- **Expected response:** The system MUST preserve unavailable or unknown status and support later alternate observation.
- **Response measure:** recovery_metric
- **Acceptance threshold or parameterized criterion:** Recovery behavior and freshness remain parameterized by RPC_INDEX_RPO_RTO; no fabricated finality or fixed time target is permitted.
- **Architecture-static check:** FIT-015, FIT-017, FIT-028, FIT-029, FIT-038, and FIT-040 trace observation and recovery limits.
- **Future verification family:** fault_injection
- **Evidence artifact required:** AIP-6 fault traces and AIP-7 recovery records against owner-approved RPC_INDEX_RPO_RTO.
- **Blocking decisions:** RPC_INDEX_RPO_RTO; ADR-0016; AIP-6; AIP-7.
- **Residual risk:** Correlated providers or prolonged network failure can prevent timely convergence.
- **Later owning phase or ADR:** ADR-0016, AIP-6, and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No RPC vendor, RPO, RTO, retry interval, or confirmation duration is selected.

### REL-QS-003 — Wallet and frontend failure isolation

- **Scenario ID:** REL-QS-003
- **Scenario name:** Wallet and frontend failure isolation
- **Quality category:** REL
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip6_integration
- **Source stakeholders:** STK-001 through STK-004; STK-009; STK-010
- **Source concern categories:** REL-001 through REL-003; SEC-001; USE-001
- **Source requirements and decisions:** TB-003; TB-004; TB-014; proposed system context and trust model
- **Related protected assets:** ASSET-001 through ASSET-006; ASSET-015; ASSET-016; ASSET-025
- **Related roles:** ROLE-001; ROLE-002; ROLE-012; ROLE-013; ROLE-023
- **Related actions:** ACTION-001 through ACTION-032
- **Related trust boundaries:** TB-003; TB-004; TB-014
- **Related abuse cases:** ABUSE-015; ABUSE-016; ABUSE-021; ABUSE-028
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-008 through CONFLICT-018
- **Stimulus source:** Unavailable wallet, broken frontend, or lost client session
- **Stimulus:** Prevents construction, signature, submission, or display.
- **Environment:** Before signing, during submission, or while observing an existing agreement.
- **Affected system or artifact:** User access, transaction intent, signing, status display, and authoritative state.
- **Expected response:** Wallet or frontend failure MUST NOT mutate authoritative truth; alternate operation remains a later requirement.
- **Response measure:** recovery_metric
- **Acceptance threshold or parameterized criterion:** Failure yields no unauthorized durable effect; owner-approved AIP-6 recovery criteria remain pending.
- **Architecture-static check:** FIT-015, FIT-017, FIT-022, FIT-026, FIT-027, FIT-036, and FIT-038 preserve isolation and later ownership.
- **Future verification family:** end_to_end_test
- **Evidence artifact required:** AIP-6 failure-path tests and user-facing recovery/status evidence.
- **Blocking decisions:** AIP-6 wallet/frontend implementation and later recovery requirements.
- **Residual risk:** Loss of the only usable interface can deny practical access even when protocol state is safe.
- **Later owning phase or ADR:** AIP-6 and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No wallet vendor, alternative client, recovery time, or UX threshold is selected.

### REL-QS-004 — Indexer and read-model rebuildability

- **Scenario ID:** REL-QS-004
- **Scenario name:** Indexer and read-model rebuildability
- **Quality category:** REL
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip7_operational
- **Source stakeholders:** STK-001 through STK-004; STK-008; STK-010; STK-011
- **Source concern categories:** REL-001 through REL-003; COR-001; OPS-001; COMP-001
- **Source requirements and decisions:** PRD-018; PRD-019; ASSET-024; ASSET-025; proposed source-of-truth matrix
- **Related protected assets:** ASSET-011 through ASSET-016; ASSET-023 through ASSET-025
- **Related roles:** ROLE-014; ROLE-015; ROLE-022; ROLE-023
- **Related actions:** ACTION-029 through ACTION-032; ACTION-038 through ACTION-040
- **Related trust boundaries:** TB-005; TB-012 through TB-014
- **Related abuse cases:** ABUSE-017; ABUSE-019 through ABUSE-021
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; RESP-012 through RESP-018; DATA-037 through DATA-049; FLOW-012 through FLOW-021; CONFLICT-008 through CONFLICT-022
- **Stimulus source:** Indexer crash, read-model loss, schema migration, history gap, or operator error
- **Stimulus:** Destroys or corrupts derived projection state.
- **Environment:** Recovery after outage or detected divergence.
- **Affected system or artifact:** Indexer cursor, read model, reconciliation state, and user-visible projection.
- **Expected response:** Indexer and read-model outage MUST permit rebuild from finalized authoritative state.
- **Response measure:** recovery_metric
- **Acceptance threshold or parameterized criterion:** A later drill rebuilds a reconciled projection under RPC_INDEX_RPO_RTO; no RPO/RTO value is selected here.
- **Architecture-static check:** FIT-015, FIT-017, FIT-028, FIT-029, and FIT-038 require rebuildability and authority separation.
- **Future verification family:** operational_drill
- **Evidence artifact required:** AIP-7 indexed-state rebuild drill, reconciliation report, gap detection, and post-rebuild comparison.
- **Blocking decisions:** ADR-0016; AIP-5 event/reconciliation contract; AIP-6 indexer; RPC_INDEX_RPO_RTO.
- **Residual risk:** Unavailable historical data or unsupported versions may prevent complete reconstruction.
- **Later owning phase or ADR:** ADR-0016, AIP-5, AIP-6, and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No database, indexer, cursor, queue, or retry implementation is selected.

### REL-QS-005 — Adapter, evidence-store, and future LuKul outage isolation

- **Scenario ID:** REL-QS-005
- **Scenario name:** Adapter, evidence-store, and future LuKul outage isolation
- **Quality category:** REL
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip5_contract
- **Source stakeholders:** STK-001 through STK-005; STK-012; STK-013
- **Source concern categories:** REL-001 through REL-003; BUS-001; PRIV-001
- **Source requirements and decisions:** TB-001; TB-002; TB-015; TB-019; accepted LuKul isolation
- **Related protected assets:** ASSET-017 through ASSET-022
- **Related roles:** ROLE-018; ROLE-021; ROLE-022
- **Related actions:** ACTION-038 through ACTION-040
- **Related trust boundaries:** TB-001; TB-002; TB-015; TB-019
- **Related abuse cases:** ABUSE-022 through ABUSE-024; ABUSE-027
- **Related facts, data, flows, or conflicts:** DATA-001 through DATA-018; DATA-044 through DATA-049; FLOW-001; FLOW-002; FLOW-019 through FLOW-021; CONFLICT-019
- **Stimulus source:** Unavailable adapter, private evidence store, source platform, or disabled future LuKul integration
- **Stimulus:** Stops producing intent/evidence or becomes inaccessible.
- **Environment:** Source workflow, future adapter operation, dispute handling, or settlement observation.
- **Affected system or artifact:** Private source truth, adapter intent, evidence availability, and public settlement.
- **Expected response:** The outage MUST NOT alter settlement, and the private source MUST remain independently operable.
- **Response measure:** model_property
- **Acceptance threshold or parameterized criterion:** Every outage path preserves zero financial authority for adapters/evidence systems and documents unavailable private evidence without fabricated truth.
- **Architecture-static check:** FIT-015, FIT-017, FIT-018, FIT-021, FIT-026, FIT-027, and FIT-033 trace isolation.
- **Future verification family:** fault_injection
- **Evidence artifact required:** AIP-5 boundary tests and AIP-7 outage exercise evidence using sanitized synthetic inputs.
- **Blocking decisions:** AIP-5 contracts and AIP-7 operational procedures.
- **Residual risk:** Evidence unavailability may block or impair a later fair dispute process.
- **Later owning phase or ADR:** AIP-5 and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No LuKul access, integration, evidence store, or recovery duration is authorized.

### REL-QS-006 — Fee-sponsor route isolation

- **Scenario ID:** REL-QS-006
- **Scenario name:** Fee-sponsor route isolation
- **Quality category:** REL
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** stretch
- **Verification horizon:** aip6_integration
- **Source stakeholders:** STK-001 through STK-004; STK-009; STK-010
- **Source concern categories:** REL-001; SEC-001; USE-001
- **Source requirements and decisions:** PRD-039; TB-018; proposed trust and authority specifications
- **Related protected assets:** ASSET-015; ASSET-016
- **Related roles:** ROLE-013; ROLE-018
- **Related actions:** ACTION-021 through ACTION-028; ACTION-038
- **Related trust boundaries:** TB-004; TB-018
- **Related abuse cases:** ABUSE-023; ABUSE-028
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-031; DATA-037 through DATA-043; FLOW-014 through FLOW-018; CONFLICT-008 through CONFLICT-011
- **Stimulus source:** Unavailable, refusing, compromised, or underfunded fee sponsor
- **Stimulus:** Cannot or will not pay transaction fees.
- **Environment:** Optional future sponsored submission route.
- **Affected system or artifact:** Submission availability and fee funding, but not required role authorization or settlement entitlement.
- **Expected response:** Fee-sponsor outage MUST NOT replace required authorization and MUST affect only the sponsored route.
- **Response measure:** model_property
- **Acceptance threshold or parameterized criterion:** Every sponsored path retains all required product signatures; sponsor outage changes fee availability only.
- **Architecture-static check:** FIT-009, FIT-010, FIT-017, FIT-022, FIT-026, FIT-027, and FIT-036 preserve the boundary.
- **Future verification family:** fault_injection
- **Evidence artifact required:** Future sponsorship design and AIP-6 failure-path test results.
- **Blocking decisions:** Future fee-sponsorship owner decision and AIP-6 implementation.
- **Residual risk:** Users without fee funding may experience denial even though authority remains intact.
- **Later owning phase or ADR:** Future fee-sponsorship decision and AIP-6
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** Fee sponsorship is stretch scope and is not walletless or authorization-free.

### REL-QS-007 — Duplicate and out-of-order observation idempotence

- **Scenario ID:** REL-QS-007
- **Scenario name:** Duplicate and out-of-order observation idempotence
- **Quality category:** REL
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip5_contract
- **Source stakeholders:** STK-003; STK-004; STK-008; STK-010; STK-011
- **Source concern categories:** REL-001 through REL-003; COR-001; COMP-001
- **Source requirements and decisions:** FLOW-012 through FLOW-021; CONFLICT-008 through CONFLICT-022; reconciliation rules
- **Related protected assets:** ASSET-011 through ASSET-016; ASSET-023 through ASSET-025
- **Related roles:** ROLE-014; ROLE-015; ROLE-022; ROLE-023
- **Related actions:** ACTION-029 through ACTION-032; ACTION-038 through ACTION-040
- **Related trust boundaries:** TB-005; TB-012 through TB-014; TB-020
- **Related abuse cases:** ABUSE-017; ABUSE-019 through ABUSE-021
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; RESP-012 through RESP-018; DATA-037 through DATA-049; FLOW-012 through FLOW-021; CONFLICT-008 through CONFLICT-022
- **Stimulus source:** RPC replay, PubSub reordering, indexer restart, adapter retry, or migration process
- **Stimulus:** Delivers the same observation repeatedly or in a different order.
- **Environment:** Indexing, reconciliation, retry, rebuild, or migration.
- **Affected system or artifact:** Derived read model, reconciliation evidence, and downstream durable-effect eligibility.
- **Expected response:** Duplicate or out-of-order observations MUST NOT duplicate authoritative effects.
- **Response measure:** model_property
- **Acceptance threshold or parameterized criterion:** AIP-5 idempotency/revision properties yield one reconciled interpretation for every equivalent observation multiset.
- **Architecture-static check:** FIT-005, FIT-015, FIT-017, FIT-026, FIT-027, FIT-033, and FIT-038 trace the requirement.
- **Future verification family:** property_test
- **Evidence artifact required:** AIP-5 ordering/idempotency property tests and AIP-6 integration traces.
- **Blocking decisions:** AIP-5 event identity, revision, and idempotency contract.
- **Residual risk:** Ambiguous event identity or history gaps may prevent deterministic deduplication.
- **Later owning phase or ADR:** AIP-5 and AIP-6
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No idempotency algorithm, cursor, queue, or retry policy is selected.

### REL-QS-008 — Missing history detection and rebuild

- **Scenario ID:** REL-QS-008
- **Scenario name:** Missing history detection and rebuild
- **Quality category:** REL
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip6_integration
- **Source stakeholders:** STK-003; STK-004; STK-008; STK-010; STK-011
- **Source concern categories:** REL-001 through REL-003; COR-001; OPS-001
- **Source requirements and decisions:** CONFLICT-012; CONFLICT-013; CONFLICT-022; proposed source-of-truth matrix
- **Related protected assets:** ASSET-023 through ASSET-025; ASSET-027
- **Related roles:** ROLE-014; ROLE-015; ROLE-022; ROLE-023
- **Related actions:** ACTION-029 through ACTION-032; ACTION-038 through ACTION-040
- **Related trust boundaries:** TB-005; TB-012 through TB-014; TB-017; TB-020
- **Related abuse cases:** ABUSE-017; ABUSE-019 through ABUSE-021; ABUSE-025
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; RESP-012 through RESP-018; DATA-037 through DATA-049; FLOW-012 through FLOW-021; CONFLICT-012; CONFLICT-013; CONFLICT-022
- **Stimulus source:** Subscription gap, unavailable history, decoder mismatch, or indexer restart
- **Stimulus:** Leaves a missing event or discontinuity in observed history.
- **Environment:** Live indexing, catch-up, migration, or disaster recovery.
- **Affected system or artifact:** History completeness, read model, reconciliation state, and durable downstream decisions.
- **Expected response:** Missing event or history gaps MUST be detected and rebuilt from current authoritative state.
- **Response measure:** recovery_metric
- **Acceptance threshold or parameterized criterion:** Gap detection is complete for the later contract and rebuild meets RPC_INDEX_RPO_RTO without inventing missing truth.
- **Architecture-static check:** FIT-005, FIT-017, FIT-028, FIT-029, and FIT-038 route conflict and recovery coverage.
- **Future verification family:** operational_drill
- **Evidence artifact required:** AIP-6 gap/rebuild integration evidence and AIP-7 recovery drill report.
- **Blocking decisions:** AIP-5 event/reconciliation contract; AIP-6 indexer; RPC_INDEX_RPO_RTO.
- **Residual risk:** Unavailable history plus unsupported current state may leave reconciliation blocked.
- **Later owning phase or ADR:** AIP-5, AIP-6, and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** Events do not replace authoritative account reconciliation.

### REL-QS-009 — Resolver disappearance and authority-key loss

- **Scenario ID:** REL-QS-009
- **Scenario name:** Resolver disappearance and authority-key loss
- **Quality category:** REL
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip3_model
- **Source stakeholders:** STK-001; STK-002; STK-004; STK-006; STK-007; STK-011
- **Source concern categories:** REL-002; REL-003; SEC-002; GOV-001
- **Source requirements and decisions:** ABUSE-006; ABUSE-011; ABUSE-014; proposed trust model and authority lifecycle
- **Related protected assets:** ASSET-001 through ASSET-010; ASSET-028
- **Related roles:** ROLE-004 through ROLE-007
- **Related actions:** ACTION-008 through ACTION-020; ACTION-033 through ACTION-037
- **Related trust boundaries:** TB-008 through TB-010; TB-017
- **Related abuse cases:** ABUSE-006; ABUSE-011; ABUSE-014
- **Related facts, data, flows, or conflicts:** FACT-009 through FACT-031; RESP-006 through RESP-014; DATA-022 through DATA-043; FLOW-010 through FLOW-018; CONFLICT-006 through CONFLICT-011; CONFLICT-019 through CONFLICT-022
- **Stimulus source:** Unavailable resolver or lost administrator/upgrade controller
- **Stimulus:** Fails to act or permanently loses authority during a funded or governed lifecycle.
- **Environment:** Challenged claim, policy administration, upgrade need, or incident recovery.
- **Affected system or artifact:** Agreement liveness, bounded exits, policy continuity, executable logic, and recovery.
- **Expected response:** Loss or disappearance MUST fail within explicit later-defined bounds without invented recovery.
- **Response measure:** model_property
- **Acceptance threshold or parameterized criterion:** RESOLVER_TIMEOUT_RULE, ADMINISTRATOR_POWER_SET, and UPGRADE_GOVERNANCE_MODEL identify owner-approved failure/loss behavior before verification.
- **Architecture-static check:** FIT-010, FIT-016, FIT-022, FIT-029, FIT-031, FIT-038, and FIT-040 preserve unresolved authority-loss treatment.
- **Future verification family:** model_check
- **Evidence artifact required:** AIP-3 liveness model, AIP-4 governance design, and AIP-7 authority-loss exercises.
- **Blocking decisions:** ADR-0010; ADR-0011; ADR-0017; AIP-3; AIP-4; AIP-7.
- **Residual risk:** Funds or governance may remain stranded; upgrade recovery is not assumed.
- **Later owning phase or ADR:** ADR-0010, ADR-0011, ADR-0017, AIP-3, AIP-4, and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No timeout result, duration, rotation, revocation, multisig, timelock, or recovery path is selected.

### REL-QS-010 — Bounded exit from every funded state

- **Scenario ID:** REL-QS-010
- **Scenario name:** Bounded exit from every funded state
- **Quality category:** REL
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip3_model
- **Source stakeholders:** STK-001; STK-002; STK-004; STK-006; STK-011
- **Source concern categories:** REL-002; REL-003; COR-001; SEC-001
- **Source requirements and decisions:** PRD-015; PRD-016; PI-008; ASSET-028; proposed trust model
- **Related protected assets:** ASSET-001 through ASSET-006; ASSET-012 through ASSET-014; ASSET-028
- **Related roles:** ROLE-001 through ROLE-006; ROLE-009 through ROLE-011
- **Related actions:** ACTION-001 through ACTION-028
- **Related trust boundaries:** TB-006 through TB-011
- **Related abuse cases:** ABUSE-001 through ABUSE-015
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-024; RESP-001 through RESP-011; DATA-019 through DATA-036; FLOW-008 through FLOW-014; CONFLICT-001 through CONFLICT-011
- **Stimulus source:** Party, resolver, unavailable authority, clock progression, or permissionless caller
- **Stimulus:** Leaves controlled value in any later-defined funded state.
- **Environment:** Normal, disputed, expired, cancelled, unavailable, or recovery conditions.
- **Affected system or artifact:** Controlled principal, client refund, provider payout, liveness, and terminality.
- **Expected response:** Every funded state MUST have a later-proven bounded exit.
- **Response measure:** model_property
- **Acceptance threshold or parameterized criterion:** BOUNDED_EXIT_PROOF_CRITERIA covers 100% of reachable funded states after RESOLVER_TIMEOUT_RULE is owner-approved.
- **Architecture-static check:** FIT-010, FIT-011, FIT-016, FIT-022, FIT-026, FIT-027, FIT-029, FIT-031, and FIT-032 require later proof ownership.
- **Future verification family:** model_check
- **Evidence artifact required:** AIP-3 reachability/liveness proof plus AIP-4 financial-exit property evidence.
- **Blocking decisions:** RESOLVER_TIMEOUT_RULE; BOUNDED_EXIT_PROOF_CRITERIA; ADR-0010; AIP-3; AIP-4.
- **Residual risk:** Until the timeout result and state model are accepted, a funded state may remain indefinitely blocked.
- **Later owning phase or ADR:** ADR-0010, AIP-3, and AIP-4
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No resolver-timeout outcome, duration, cancellation semantic, terminal state, or accounting equation is selected.

## 11. Operability scenarios

### OPS-QS-001 — Program identity and version evidence

- **Scenario ID:** OPS-QS-001
- **Scenario name:** Program identity and version evidence
- **Quality category:** OPS
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip6_integration
- **Source stakeholders:** STK-003; STK-004; STK-007; STK-008; STK-010; STK-011
- **Source concern categories:** OPS-001; OPS-002; SEC-002; COMP-001
- **Source requirements and decisions:** ASSET-026; deployment FACT records; proposed trust model
- **Related protected assets:** ASSET-007; ASSET-026; ASSET-027
- **Related roles:** ROLE-016; ROLE-017; ROLE-019; ROLE-020
- **Related actions:** ACTION-033 through ACTION-037
- **Related trust boundaries:** TB-010; TB-017
- **Related abuse cases:** ABUSE-012; ABUSE-013; ABUSE-025
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-031; RESP-010 through RESP-014; DATA-037 through DATA-043; FLOW-014 through FLOW-018; CONFLICT-019 through CONFLICT-022
- **Stimulus source:** Client, operator, reviewer, or monitoring system
- **Stimulus:** Needs to establish the executing program identity and supported version.
- **Environment:** Before signing, deployment verification, runtime observation, or incident investigation.
- **Affected system or artifact:** Program identity, executable logic, client compatibility, and release provenance.
- **Expected response:** Current program ID and executable version MUST be verifiable against approved deployment evidence.
- **Response measure:** runtime_metric
- **Acceptance threshold or parameterized criterion:** AIP-6 defines owner-approved identity/version evidence; every supported environment maps to one reviewed artifact.
- **Architecture-static check:** FIT-005, FIT-022, FIT-026, FIT-027, FIT-035, and FIT-037 require identity/version traceability.
- **Future verification family:** integration_test
- **Evidence artifact required:** Program ID, executable hash/version, approved artifact hash, deployment receipt, and verification output.
- **Blocking decisions:** AIP-6 framework, toolchain, deployment, and provenance design.
- **Residual risk:** Compromised observation or release evidence can falsely bind identity to bytes.
- **Later owning phase or ADR:** AIP-6 and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No program ID, version number, deployment command, cluster, or toolchain is selected.

### OPS-QS-002 — Visible logical authorities with controller caveat

- **Scenario ID:** OPS-QS-002
- **Scenario name:** Visible logical authorities with controller caveat
- **Quality category:** OPS
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip6_integration
- **Source stakeholders:** STK-001 through STK-004; STK-006 through STK-011
- **Source concern categories:** OPS-001; OPS-002; SEC-002; GOV-001
- **Source requirements and decisions:** ASSET-008 through ASSET-010; authority lifecycle; proposed trust and authority specifications
- **Related protected assets:** ASSET-008 through ASSET-010
- **Related roles:** ROLE-004 through ROLE-007; ROLE-014; ROLE-015
- **Related actions:** ACTION-008 through ACTION-020; ACTION-033 through ACTION-037
- **Related trust boundaries:** TB-008 through TB-010; TB-012 through TB-014; TB-017
- **Related abuse cases:** ABUSE-005 through ABUSE-014; ABUSE-019 through ABUSE-021
- **Related facts, data, flows, or conflicts:** FACT-009 through FACT-038; RESP-006 through RESP-018; DATA-022 through DATA-049; FLOW-010 through FLOW-021; CONFLICT-006 through CONFLICT-022
- **Stimulus source:** User, monitor, operator, reviewer, or incident responder
- **Stimulus:** Inspects upgrade authority, protocol administrator, or agreement resolver.
- **Environment:** Pre-signing review, monitoring, governance, or incident response.
- **Affected system or artifact:** Authority visibility, user trust, operations, and governance evidence.
- **Expected response:** Current logical authorities MUST be visible without implying controller identity or independence.
- **Response measure:** runtime_metric
- **Acceptance threshold or parameterized criterion:** AIP-6 exposes the relevant addresses/roles and an explicit controller-independence limitation; no identity claim is inferred.
- **Architecture-static check:** FIT-017, FIT-022, FIT-026, FIT-027, FIT-037, FIT-038, and FIT-040 preserve visibility and caveats.
- **Future verification family:** integration_test
- **Evidence artifact required:** Read-only authority display/integration evidence plus owner-controlled governance records.
- **Blocking decisions:** ADMINISTRATOR_POWER_SET; UPGRADE_GOVERNANCE_MODEL; AIP-4; AIP-6.
- **Residual risk:** Observed address inequality cannot prove separate controllers, custodians, or beneficial owners.
- **Later owning phase or ADR:** AIP-4, AIP-6, and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No identity verification, KYC, custody arrangement, multisig, or timelock is selected.

### OPS-QS-003 — Visible freshness and reconciliation state

- **Scenario ID:** OPS-QS-003
- **Scenario name:** Visible freshness and reconciliation state
- **Quality category:** OPS
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip6_integration
- **Source stakeholders:** STK-001 through STK-004; STK-008 through STK-011
- **Source concern categories:** OPS-001; OPS-002; COR-001; REL-001; USE-001
- **Source requirements and decisions:** ASSET-024; ASSET-025; TB-012 through TB-014; proposed source-of-truth matrix
- **Related protected assets:** ASSET-023 through ASSET-025
- **Related roles:** ROLE-012; ROLE-014; ROLE-015; ROLE-022; ROLE-023
- **Related actions:** ACTION-029 through ACTION-032; ACTION-038 through ACTION-040
- **Related trust boundaries:** TB-005; TB-012 through TB-014
- **Related abuse cases:** ABUSE-017; ABUSE-019 through ABUSE-021
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; RESP-012 through RESP-018; DATA-037 through DATA-049; FLOW-012 through FLOW-021; CONFLICT-008 through CONFLICT-022
- **Stimulus source:** User, support operator, automation, or incident responder
- **Stimulus:** Reads a projected status whose age or reconciliation completeness is uncertain.
- **Environment:** Normal observation, degraded RPC/indexer operation, or recovery.
- **Affected system or artifact:** Read-model status, user decisions, reconciliation, and incident communications.
- **Expected response:** Read-model freshness and reconciliation status MUST be visible.
- **Response measure:** runtime_metric
- **Acceptance threshold or parameterized criterion:** AIP-6 display/telemetry meets RPC_INDEX_RPO_RTO and never presents stale or unreconciled data as authoritative final truth.
- **Architecture-static check:** FIT-017, FIT-028, FIT-029, FIT-036, and FIT-038 route status/freshness evidence.
- **Future verification family:** integration_test
- **Evidence artifact required:** AIP-6 freshness/reconciliation integration traces and AIP-7 monitoring records.
- **Blocking decisions:** ADR-0016; RPC_INDEX_RPO_RTO; AIP-6; AIP-7.
- **Residual risk:** A visible but misunderstood freshness marker may still mislead users.
- **Later owning phase or ADR:** ADR-0016, AIP-6, AIP-7, and user research
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No freshness duration, RPO, RTO, polling interval, or SLO is selected.

### OPS-QS-004 — Unsupported decoder visibility and fail-closed behavior

- **Scenario ID:** OPS-QS-004
- **Scenario name:** Unsupported decoder visibility and fail-closed behavior
- **Quality category:** OPS
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip6_integration
- **Source stakeholders:** STK-003; STK-004; STK-007; STK-008; STK-010; STK-011
- **Source concern categories:** OPS-001; COMP-001; COR-001
- **Source requirements and decisions:** COR-QS-005; version FACT/DATA records; proposed source-of-truth matrix
- **Related protected assets:** ASSET-023 through ASSET-027
- **Related roles:** ROLE-012; ROLE-014 through ROLE-017; ROLE-022; ROLE-023
- **Related actions:** ACTION-029 through ACTION-040
- **Related trust boundaries:** TB-005; TB-010; TB-012 through TB-017
- **Related abuse cases:** ABUSE-017; ABUSE-019 through ABUSE-021; ABUSE-025
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; DATA-037 through DATA-049; FLOW-012 through FLOW-021; CONFLICT-015; CONFLICT-019 through CONFLICT-022
- **Stimulus source:** Unsupported program/account/event version or outdated decoder
- **Stimulus:** Attempts decode, display, reconciliation, or downstream action.
- **Environment:** Client, RPC, indexer, read model, or incident tooling.
- **Affected system or artifact:** Compatibility, status truth, derived projections, and durable-effect gating.
- **Expected response:** Unsupported decoder or version state MUST fail closed and expose incompatibility.
- **Response measure:** binary_architecture_rule
- **Acceptance threshold or parameterized criterion:** Unsupported decode paths emit explicit incompatibility and authorize zero durable downstream effects.
- **Architecture-static check:** FIT-003 through FIT-005, FIT-022, FIT-026 through FIT-028, FIT-035, and FIT-037 trace version safety.
- **Future verification family:** integration_test
- **Evidence artifact required:** AIP-6 unsupported-version fixtures and fail-closed integration-test output.
- **Blocking decisions:** AIP-4 version policy and AIP-6 decoder/client/indexer implementation.
- **Residual risk:** A decoder may accept a syntactically compatible but semantically changed version.
- **Later owning phase or ADR:** AIP-4 and AIP-6
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No layout, schema, version number, or decoder technology is selected.

### OPS-QS-005 — Authority-change and deployment provenance

- **Scenario ID:** OPS-QS-005
- **Scenario name:** Authority-change and deployment provenance
- **Quality category:** OPS
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip7_operational
- **Source stakeholders:** STK-004; STK-006; STK-007; STK-011; STK-016; STK-017
- **Source concern categories:** OPS-001; OPS-002; SEC-002; GOV-001
- **Source requirements and decisions:** TB-010; TB-017; ABUSE-025; proposed trust model
- **Related protected assets:** ASSET-007 through ASSET-010; ASSET-026; ASSET-027
- **Related roles:** ROLE-004 through ROLE-007; ROLE-016; ROLE-017; ROLE-019; ROLE-020
- **Related actions:** ACTION-008 through ACTION-020; ACTION-033 through ACTION-037
- **Related trust boundaries:** TB-008 through TB-010; TB-017
- **Related abuse cases:** ABUSE-005 through ABUSE-014; ABUSE-025; ABUSE-026
- **Related facts, data, flows, or conflicts:** FACT-009 through FACT-031; RESP-006 through RESP-014; DATA-022 through DATA-043; FLOW-010 through FLOW-018; CONFLICT-006 through CONFLICT-011; CONFLICT-019 through CONFLICT-022
- **Stimulus source:** Authority controller, deployment operator, release operator, or monitor
- **Stimulus:** Changes an authority or deploys/replaces executable bytes.
- **Environment:** Governance transition, deployment, upgrade, recovery, or incident response.
- **Affected system or artifact:** Authority lifecycle, executable identity, release provenance, and auditability.
- **Expected response:** Authority changes and deployed artifacts MUST generate durable provenance evidence.
- **Response measure:** external_assurance
- **Acceptance threshold or parameterized criterion:** Every owner-approved authority/deployment event maps to reviewable provenance under UPGRADE_GOVERNANCE_MODEL and SECURITY_ASSURANCE_SCOPE.
- **Architecture-static check:** FIT-005, FIT-010, FIT-017, FIT-022, FIT-024, FIT-029, FIT-037, FIT-038, and FIT-040 require traceability.
- **Future verification family:** integration_test
- **Evidence artifact required:** Authority before/after evidence, approvals, artifact hashes, deployment receipt, monitor record, and external review.
- **Blocking decisions:** ADMINISTRATOR_POWER_SET; UPGRADE_GOVERNANCE_MODEL; AIP-4; AIP-6; AIP-7.
- **Residual risk:** Compromised evidence systems or controllers may produce plausible but false records.
- **Later owning phase or ADR:** AIP-4, AIP-6, AIP-7, and external security review
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No authority rotation instruction, custody product, deployment procedure, or monitoring vendor is selected.

### OPS-QS-006 — Incident-state and financial-truth separation

- **Scenario ID:** OPS-QS-006
- **Scenario name:** Incident-state and financial-truth separation
- **Quality category:** OPS
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip7_operational
- **Source stakeholders:** STK-001 through STK-004; STK-007; STK-008; STK-010; STK-011
- **Source concern categories:** OPS-001; OPS-002; COR-001; REL-001; GOV-001
- **Source requirements and decisions:** PI-006; PI-007; reconciliation rules; proposed source-of-truth and trust specifications
- **Related protected assets:** ASSET-001 through ASSET-006; ASSET-023 through ASSET-027
- **Related roles:** ROLE-014 through ROLE-017; ROLE-022; ROLE-023
- **Related actions:** ACTION-029 through ACTION-040
- **Related trust boundaries:** TB-005; TB-012 through TB-017
- **Related abuse cases:** ABUSE-017; ABUSE-019 through ABUSE-021; ABUSE-025; ABUSE-026
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; RESP-012 through RESP-018; DATA-037 through DATA-049; FLOW-012 through FLOW-021; CONFLICT-008 through CONFLICT-022
- **Stimulus source:** Incident responder, monitoring system, operator, reconciler, or automation
- **Stimulus:** Declares an incident status or attempts an automated repair based on operational data.
- **Environment:** Degraded operation, detected divergence, outage, or security response.
- **Affected system or artifact:** Incident communications, read model, settlement truth, and downstream financial effects.
- **Expected response:** Incident status MUST NOT masquerade as settlement truth, and operations MUST NOT automatically repair financial truth.
- **Response measure:** binary_architecture_rule
- **Acceptance threshold or parameterized criterion:** Operational roles have zero financial-authority cells and every repair path rebuilds derived state only.
- **Architecture-static check:** FIT-006 through FIT-010, FIT-015, FIT-017, FIT-022, FIT-026, FIT-027, FIT-030, and FIT-038 enforce separation.
- **Future verification family:** operational_drill
- **Evidence artifact required:** AIP-7 incident exercise proving derived-state recovery without settlement mutation.
- **Blocking decisions:** AIP-5 reconciliation contract and AIP-7 incident-response design.
- **Residual risk:** Humans may take incorrect manual financial actions outside the automated operational boundary.
- **Later owning phase or ADR:** AIP-5 and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No incident tool, automatic remediation, pause behavior, or operational SLO is selected.

## 12. Usability and signing-comprehension scenarios

### USE-QS-001 — Transaction and observation lifecycle comprehension

- **Scenario ID:** USE-QS-001
- **Scenario name:** Transaction and observation lifecycle comprehension
- **Quality category:** USE
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** user_research
- **Source stakeholders:** STK-001 through STK-003; STK-009; STK-010
- **Source concern categories:** USE-001; USE-002; COR-001; OPS-001
- **Source requirements and decisions:** PRD-034; PRD-038; qualified status vocabulary; proposed source-of-truth matrix
- **Related protected assets:** ASSET-011 through ASSET-016; ASSET-023 through ASSET-025
- **Related roles:** ROLE-001; ROLE-002; ROLE-012 through ROLE-015; ROLE-023
- **Related actions:** ACTION-001 through ACTION-032
- **Related trust boundaries:** TB-003 through TB-005; TB-012 through TB-014
- **Related abuse cases:** ABUSE-015 through ABUSE-017; ABUSE-019 through ABUSE-021; ABUSE-028
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; RESP-012 through RESP-018; DATA-037 through DATA-049; FLOW-012 through FLOW-021; CONFLICT-008 through CONFLICT-018
- **Stimulus source:** User observing proposed intent, submission, chain processing, or derived status
- **Stimulus:** Must interpret intent, submitted, processed, confirmed, finalized, indexed, and reconciled states.
- **Environment:** Transaction preparation, pending status, success display, recovery, or support.
- **Affected system or artifact:** User mental model, retry behavior, downstream action, and status presentation.
- **Expected response:** Users SHOULD distinguish intent, submitted, processed, confirmed, finalized, indexed, and reconciled.
- **Response measure:** user_comprehension
- **Acceptance threshold or parameterized criterion:** USER_COMPREHENSION_THRESHOLD remains owner-selected after research; no percentage is proposed.
- **Architecture-static check:** FIT-028, FIT-029, FIT-036, and FIT-039 require complete vocabulary and future study.
- **Future verification family:** user_research
- **Evidence artifact required:** Research protocol, participant sample rationale, task results, misconceptions, and owner-selected threshold record.
- **Blocking decisions:** ADR-0016; USER_COMPREHENSION_THRESHOLD; AIP-6 UI; user research.
- **Residual risk:** Users may act on a nonfinal or unreconciled status even when labels are technically correct.
- **Later owning phase or ADR:** ADR-0016, AIP-6, project owner, and user research
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** This scenario is unmeasured and does not assert a comprehension rate.

### USE-QS-002 — Pre-signing network and role comprehension

- **Scenario ID:** USE-QS-002
- **Scenario name:** Pre-signing network and role comprehension
- **Quality category:** USE
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** user_research
- **Source stakeholders:** STK-001 through STK-003; STK-009
- **Source concern categories:** USE-001; USE-002; SEC-001
- **Source requirements and decisions:** PRD-030; PRD-031; PRD-036; TB-003; TB-004
- **Related protected assets:** ASSET-001 through ASSET-006; ASSET-015; ASSET-016
- **Related roles:** ROLE-001; ROLE-002; ROLE-012; ROLE-013
- **Related actions:** ACTION-001 through ACTION-028
- **Related trust boundaries:** TB-003; TB-004
- **Related abuse cases:** ABUSE-015; ABUSE-016; ABUSE-028
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-031; DATA-019 through DATA-043; FLOW-003 through FLOW-018; CONFLICT-008 through CONFLICT-011
- **Stimulus source:** Client or provider asked to authorize a transaction
- **Stimulus:** Receives a signing request with a network and acting logical role.
- **Environment:** Before wallet signature in localnet or explicitly approved devnet.
- **Affected system or artifact:** Signing comprehension, role authorization, network safety, and transaction intent.
- **Expected response:** Network and acting role MUST be visible before signing and SHOULD be understood by the signer.
- **Response measure:** user_comprehension
- **Acceptance threshold or parameterized criterion:** USER_COMPREHENSION_THRESHOLD remains pending; wrong-network and hidden-role presentation acceptance count is zero.
- **Architecture-static check:** FIT-017, FIT-029, FIT-036, and FIT-039 route display and comprehension evidence.
- **Future verification family:** user_research
- **Evidence artifact required:** AIP-6 signing preview plus task-based user-research findings.
- **Blocking decisions:** AIP-6 signing implementation and USER_COMPREHENSION_THRESHOLD.
- **Residual risk:** A malicious wallet or habituated user may ignore accurate network/role presentation.
- **Later owning phase or ADR:** AIP-6, project owner, and user research
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No wallet vendor, UI design, or numeric comprehension threshold is selected.

### USE-QS-003 — Pre-signing amount, direction, and destination comprehension

- **Scenario ID:** USE-QS-003
- **Scenario name:** Pre-signing amount, direction, and destination comprehension
- **Quality category:** USE
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** user_research
- **Source stakeholders:** STK-001 through STK-003; STK-009
- **Source concern categories:** USE-001; USE-002; SEC-001; COR-001
- **Source requirements and decisions:** PRD-033; signing trust boundary; proposed authority matrix
- **Related protected assets:** ASSET-001 through ASSET-006; ASSET-012; ASSET-013; ASSET-015; ASSET-016
- **Related roles:** ROLE-001; ROLE-002; ROLE-012; ROLE-013
- **Related actions:** ACTION-001 through ACTION-013; ACTION-021 through ACTION-028
- **Related trust boundaries:** TB-003; TB-004; TB-006 through TB-011
- **Related abuse cases:** ABUSE-001 through ABUSE-005; ABUSE-015; ABUSE-016; ABUSE-018; ABUSE-028
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-024; RESP-001 through RESP-011; DATA-019 through DATA-036; FLOW-003 through FLOW-014; CONFLICT-001 through CONFLICT-011
- **Stimulus source:** Client or provider asked to authorize a value-affecting transaction
- **Stimulus:** Receives a signing request involving amount, direction, provider payout, or client refund destination.
- **Environment:** Before wallet signature.
- **Affected system or artifact:** Financial intent, destination integrity, signing comprehension, and loss prevention.
- **Expected response:** Amount, direction, provider payout, and client refund destination MUST be visible before signing and SHOULD be understood.
- **Response measure:** user_comprehension
- **Acceptance threshold or parameterized criterion:** USER_COMPREHENSION_THRESHOLD remains pending; AIP-4 defines authoritative amounts/destinations before AIP-6 presentation testing.
- **Architecture-static check:** FIT-011 through FIT-016, FIT-029, FIT-032, FIT-036, and FIT-039 require future binding and comprehension evidence.
- **Future verification family:** user_research
- **Evidence artifact required:** AIP-4 destination/accounting specification, AIP-6 signing preview, and user task results.
- **Blocking decisions:** AIP-4 accounting/destination design; AIP-6 signing UI; USER_COMPREHENSION_THRESHOLD.
- **Residual risk:** Users may still approve a correctly displayed but unwanted or socially engineered transaction.
- **Later owning phase or ADR:** AIP-4, AIP-6, project owner, and user research
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No amount, account list, token mechanics, wallet UI, or percentage threshold is selected.

### USE-QS-004 — Signature semantics comprehension

- **Scenario ID:** USE-QS-004
- **Scenario name:** Signature semantics comprehension
- **Quality category:** USE
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** user_research
- **Source stakeholders:** STK-001 through STK-004; STK-009; STK-011
- **Source concern categories:** USE-001; USE-002; SEC-001; GOV-002
- **Source requirements and decisions:** Trust vocabulary; TB-003; TB-004; proposed trust model
- **Related protected assets:** ASSET-015; ASSET-016; ASSET-017; ASSET-018
- **Related roles:** ROLE-001 through ROLE-003; ROLE-012; ROLE-013; ROLE-021
- **Related actions:** ACTION-001 through ACTION-028; ACTION-038
- **Related trust boundaries:** TB-003; TB-004; TB-019
- **Related abuse cases:** ABUSE-015; ABUSE-016; ABUSE-018; ABUSE-028
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-031; DATA-001 through DATA-043; FLOW-003 through FLOW-018; CONFLICT-001 through CONFLICT-011
- **Stimulus source:** Wallet, frontend, custodian, source platform, or signer
- **Stimulus:** Presents or interprets a valid cryptographic signature.
- **Environment:** Transaction construction, authorization, support, dispute, or review.
- **Affected system or artifact:** Authorization meaning, service truth, identity claims, informed consent, and user trust.
- **Expected response:** Users SHOULD understand that a signature authorizes bytes rather than service truth, identity, or informed consent.
- **Response measure:** user_comprehension
- **Acceptance threshold or parameterized criterion:** USER_COMPREHENSION_THRESHOLD remains pending; all product claims preserve the narrower byte-authorization meaning.
- **Architecture-static check:** FIT-017, FIT-022, FIT-029, FIT-036, and FIT-039 route terminology and future comprehension evidence.
- **Future verification family:** user_research
- **Evidence artifact required:** AIP-6 wallet preview/transaction bytes and a user-research misconception report.
- **Blocking decisions:** AIP-6 signing implementation and USER_COMPREHENSION_THRESHOLD.
- **Residual risk:** Wallet presentation and human social trust can still create false confidence.
- **Later owning phase or ADR:** AIP-6, project owner, and user research
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** Cryptographic validity is not proof of comprehension, informed consent, identity, or service truth.

### USE-QS-005 — Challenge and resolver-limit comprehension

- **Scenario ID:** USE-QS-005
- **Scenario name:** Challenge and resolver-limit comprehension
- **Quality category:** USE
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** user_research
- **Source stakeholders:** STK-001; STK-002; STK-004; STK-006; STK-009
- **Source concern categories:** USE-001; USE-002; SEC-001; GOV-001
- **Source requirements and decisions:** PRD-035; resolver role and trust-boundary records; proposed ADR-0007
- **Related protected assets:** ASSET-001 through ASSET-006; ASSET-011 through ASSET-014; ASSET-028
- **Related roles:** ROLE-001 through ROLE-004; ROLE-012; ROLE-013
- **Related actions:** ACTION-004 through ACTION-012
- **Related trust boundaries:** TB-003; TB-004; TB-007; TB-008
- **Related abuse cases:** ABUSE-004 through ABUSE-008; ABUSE-016; ABUSE-018
- **Related facts, data, flows, or conflicts:** FACT-009 through FACT-018; RESP-005 through RESP-009; DATA-022 through DATA-036; FLOW-009 through FLOW-013; CONFLICT-001 through CONFLICT-008
- **Stimulus source:** User deciding whether to challenge, respond, or rely on resolver action
- **Stimulus:** Receives challenge terms and resolver authority disclosure.
- **Environment:** Before relevant signature and during challenged-claim status review.
- **Affected system or artifact:** Challenge decision, liveness expectations, resolver trust, and financial outcome understanding.
- **Expected response:** Challenge consequences and resolver powers and limits SHOULD be accurately understood.
- **Response measure:** user_comprehension
- **Acceptance threshold or parameterized criterion:** USER_COMPREHENSION_THRESHOLD remains pending until ADR-0010 and AIP-3 define the behavior to study.
- **Architecture-static check:** FIT-014, FIT-016, FIT-022, FIT-029, FIT-031, FIT-036, and FIT-039 preserve bounded resolver disclosure.
- **Future verification family:** user_research
- **Evidence artifact required:** Accepted later resolver policy, AIP-6 presentation, and challenge/resolver comprehension study.
- **Blocking decisions:** ADR-0010; GATE-ADR0007-001; AIP-3; USER_COMPREHENSION_THRESHOLD.
- **Residual risk:** Disclosure cannot prove resolver neutrality or eliminate coercion/collusion concerns.
- **Later owning phase or ADR:** ADR-0010, AIP-3, AIP-6, project owner, and user research
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No challenge duration, resolver timeout result, or trust percentage is selected.

### USE-QS-006 — Public-metadata linkability comprehension

- **Scenario ID:** USE-QS-006
- **Scenario name:** Public-metadata linkability comprehension
- **Quality category:** USE
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** user_research
- **Source stakeholders:** STK-001 through STK-005; STK-009; STK-012; STK-013
- **Source concern categories:** USE-002; PRIV-001; PRIV-002
- **Source requirements and decisions:** PRD-028; public DATA records; proposed on-chain/off-chain boundary
- **Related protected assets:** ASSET-001 through ASSET-006; ASSET-021; ASSET-023; ASSET-024
- **Related roles:** ROLE-001; ROLE-002; ROLE-012 through ROLE-015; ROLE-023
- **Related actions:** ACTION-001 through ACTION-032; ACTION-038 through ACTION-040
- **Related trust boundaries:** TB-003 through TB-014
- **Related abuse cases:** ABUSE-020; ABUSE-022; ABUSE-024
- **Related facts, data, flows, or conflicts:** DATA-019 through DATA-043; FLOW-003 through FLOW-018; CONFLICT-008 through CONFLICT-018
- **Stimulus source:** User viewing privacy disclosure before public interaction
- **Stimulus:** Must decide whether to expose address, amount, mint, timing, and relationship metadata.
- **Environment:** Before proposal, funding, claim, or other public transaction.
- **Affected system or artifact:** Privacy expectations, public-chain participation, and future linkability.
- **Expected response:** Users SHOULD understand public metadata linkability.
- **Response measure:** user_comprehension
- **Acceptance threshold or parameterized criterion:** USER_COMPREHENSION_THRESHOLD remains pending; all disclosures enumerate the material public metadata classes.
- **Architecture-static check:** FIT-019, FIT-020, FIT-029, FIT-036, FIT-039, and FIT-040 route disclosure and review.
- **Future verification family:** user_research
- **Evidence artifact required:** AIP-6 privacy disclosure, external privacy review, and task-based comprehension evidence.
- **Blocking decisions:** AIP-6 UX; USER_COMPREHENSION_THRESHOLD; external privacy review.
- **Residual risk:** Understanding does not prevent third-party correlation or irreversible public history.
- **Later owning phase or ADR:** AIP-6, project owner, user research, and external privacy review
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No anonymity, confidentiality, or deletion guarantee is made.

### USE-QS-007 — Fee-sponsorship representation boundary

- **Scenario ID:** USE-QS-007
- **Scenario name:** Fee-sponsorship representation boundary
- **Quality category:** USE
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** stretch
- **Verification horizon:** architecture_static
- **Source stakeholders:** STK-001 through STK-004; STK-009; STK-010
- **Source concern categories:** USE-001; USE-002; SEC-001; REL-001
- **Source requirements and decisions:** PRD-029; PRD-039; TB-018; proposed trust model
- **Related protected assets:** ASSET-015; ASSET-016
- **Related roles:** ROLE-013; ROLE-018
- **Related actions:** ACTION-021 through ACTION-028; ACTION-038
- **Related trust boundaries:** TB-004; TB-018
- **Related abuse cases:** ABUSE-023; ABUSE-028
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-031; DATA-037 through DATA-043; FLOW-014 through FLOW-018; CONFLICT-008 through CONFLICT-011
- **Stimulus source:** Product copy, frontend, fee sponsor, or operator
- **Stimulus:** Describes an optional sponsored transaction route.
- **Environment:** Architecture, UI, support, or future sponsored transaction flow.
- **Affected system or artifact:** Wallet expectations, authorization comprehension, fee responsibility, and access.
- **Expected response:** Fee sponsorship MUST NOT be represented as walletless or authorization-free.
- **Response measure:** manual_review
- **Acceptance threshold or parameterized criterion:** Every sponsorship statement preserves required wallet/signature authority; misleading walletless/authorization-free claims equal zero.
- **Architecture-static check:** FIT-009, FIT-010, FIT-017, FIT-022, FIT-026, FIT-027, FIT-029, and FIT-036 preserve the boundary.
- **Future verification family:** manual_architecture_review
- **Evidence artifact required:** Architecture/copy review and future AIP-6 signing-flow evidence.
- **Blocking decisions:** Future fee-sponsorship decision and AIP-6 implementation.
- **Residual risk:** Users may still misunderstand fee payer as token owner or protocol authority.
- **Later owning phase or ADR:** Future fee-sponsorship decision and AIP-6
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** This stretch scenario selects no sponsor, wallet, fee amount, or transaction flow.

### USE-QS-008 — Stale, unavailable, rejected, and ambiguous submission distinction

- **Scenario ID:** USE-QS-008
- **Scenario name:** Stale, unavailable, rejected, and ambiguous submission distinction
- **Quality category:** USE
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** user_research
- **Source stakeholders:** STK-001 through STK-004; STK-008 through STK-010
- **Source concern categories:** USE-001; USE-002; COR-001; REL-001; OPS-001
- **Source requirements and decisions:** PRD-034; PRD-038; conflict records; proposed source-of-truth matrix
- **Related protected assets:** ASSET-011 through ASSET-016; ASSET-023 through ASSET-025
- **Related roles:** ROLE-001; ROLE-002; ROLE-012 through ROLE-015; ROLE-023
- **Related actions:** ACTION-001 through ACTION-032
- **Related trust boundaries:** TB-003 through TB-005; TB-012 through TB-014
- **Related abuse cases:** ABUSE-015 through ABUSE-017; ABUSE-019 through ABUSE-021
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; RESP-012 through RESP-018; DATA-037 through DATA-049; FLOW-012 through FLOW-021; CONFLICT-008 through CONFLICT-018
- **Stimulus source:** User or support operator observing an incomplete or failed transaction lifecycle
- **Stimulus:** Sees stale, unavailable, rejected, or ambiguous-submission status.
- **Environment:** Submission, retry, RPC outage, index lag, or reconciliation.
- **Affected system or artifact:** Retry decisions, duplicate-risk perception, status comprehension, and support response.
- **Expected response:** Stale, unavailable, rejected, and ambiguous-submission states MUST remain distinguishable and SHOULD be understood.
- **Response measure:** user_comprehension
- **Acceptance threshold or parameterized criterion:** USER_COMPREHENSION_THRESHOLD and RPC_INDEX_RPO_RTO remain pending; no ambiguous state is labeled success.
- **Architecture-static check:** FIT-028, FIT-029, FIT-036, FIT-038, and FIT-039 route vocabulary, runtime, and research evidence.
- **Future verification family:** user_research
- **Evidence artifact required:** AIP-6 status UX, fault-path traces, and user-research results.
- **Blocking decisions:** ADR-0016; AIP-6; RPC_INDEX_RPO_RTO; USER_COMPREHENSION_THRESHOLD.
- **Residual risk:** Users may retry an ambiguously submitted action and create additional fees or confusion.
- **Later owning phase or ADR:** ADR-0016, AIP-6, AIP-7, project owner, and user research
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No retry interval, blockhash duration, latency, or comprehension percentage is selected.

## 13. Compatibility and maintainability scenarios

### COMP-QS-001 — Complete backend conformance and no premature second backend

- **Scenario ID:** COMP-QS-001
- **Scenario name:** Complete backend conformance and no premature second backend
- **Quality category:** COMP
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** architecture_static
- **Source stakeholders:** STK-003 through STK-005; STK-008; STK-011
- **Source concern categories:** COMP-001; COMP-002; BUS-002; GOV-001
- **Source requirements and decisions:** ADR-0021; proposed ADR-0006; settlement-backend conformance research
- **Related protected assets:** ASSET-001 through ASSET-016; ASSET-023 through ASSET-027
- **Related roles:** ROLE-012; ROLE-014 through ROLE-018; ROLE-022; ROLE-023
- **Related actions:** ACTION-001 through ACTION-040
- **Related trust boundaries:** TB-001 through TB-020
- **Related abuse cases:** ABUSE-017; ABUSE-019 through ABUSE-027
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022
- **Stimulus source:** Architecture author or future backend/migration proposer
- **Stimulus:** Introduces a replacement backend or a second MVP backend.
- **Environment:** MVP architecture or future migration planning.
- **Affected system or artifact:** Product semantics, source authority, settlement authority, compatibility, and implementation scope.
- **Expected response:** Backend replacement MUST require complete conformance, while MVP MUST implement no second backend.
- **Response measure:** static_consistency
- **Acceptance threshold or parameterized criterion:** MVP backend count remains one; every future replacement maps 100% of conformance obligations before migration authority.
- **Architecture-static check:** FIT-005, FIT-016, FIT-017, FIT-021, FIT-022, FIT-026, FIT-027, and FIT-030 trace scope and conformance.
- **Future verification family:** traceability_check
- **Evidence artifact required:** AIP-2C owner disposition and future complete conformance/migration review.
- **Blocking decisions:** GATE-ADR0006-001 and future backend/migration ADR.
- **Residual risk:** Superficial interface compatibility can hide semantic or reconciliation divergence.
- **Later owning phase or ADR:** ADR-0006, AIP-2C, and future backend/migration governance
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No second backend, adapter, database, framework, or migration implementation is selected.

### COMP-QS-002 — Unsupported account or event version rejection

- **Scenario ID:** COMP-QS-002
- **Scenario name:** Unsupported account or event version rejection
- **Quality category:** COMP
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip6_integration
- **Source stakeholders:** STK-003; STK-004; STK-007; STK-008; STK-010; STK-011
- **Source concern categories:** COMP-001; COMP-002; COR-001; OPS-001
- **Source requirements and decisions:** Versioning concerns; COR-QS-005; proposed source-of-truth matrix
- **Related protected assets:** ASSET-023 through ASSET-027
- **Related roles:** ROLE-012; ROLE-014 through ROLE-017; ROLE-022; ROLE-023
- **Related actions:** ACTION-029 through ACTION-040
- **Related trust boundaries:** TB-005; TB-010; TB-012 through TB-017
- **Related abuse cases:** ABUSE-017; ABUSE-019 through ABUSE-021; ABUSE-025
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; DATA-037 through DATA-049; FLOW-012 through FLOW-021; CONFLICT-015; CONFLICT-019 through CONFLICT-022
- **Stimulus source:** Unsupported account/event producer, upgraded program, or outdated consumer
- **Stimulus:** Presents a version outside the later supported set.
- **Environment:** Decode, indexing, reconciliation, client interaction, or migration.
- **Affected system or artifact:** Account/event interpretation, read model, client behavior, and durable downstream effects.
- **Expected response:** Unsupported account or event versions MUST fail closed.
- **Response measure:** binary_architecture_rule
- **Acceptance threshold or parameterized criterion:** Unsupported version acceptance count is zero across all later client/indexer/adapter compatibility tests.
- **Architecture-static check:** FIT-003 through FIT-005, FIT-022, FIT-026, FIT-027, FIT-035, and FIT-037 require version checks.
- **Future verification family:** integration_test
- **Evidence artifact required:** AIP-4 version contract and AIP-6 negative compatibility-test output.
- **Blocking decisions:** AIP-4 versioning and AIP-6 implementation.
- **Residual risk:** Incorrectly declared compatibility may decode valid bytes with wrong semantics.
- **Later owning phase or ADR:** AIP-4 and AIP-6
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No account/event version, layout, schema, or decoder is selected.

### COMP-QS-003 — Program, client, and indexer version mismatch detection

- **Scenario ID:** COMP-QS-003
- **Scenario name:** Program, client, and indexer version mismatch detection
- **Quality category:** COMP
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip6_integration
- **Source stakeholders:** STK-003; STK-004; STK-007; STK-008; STK-010; STK-011
- **Source concern categories:** COMP-001; COMP-002; OPS-001; SEC-002
- **Source requirements and decisions:** ASSET-026; deployment/version facts; proposed trust model
- **Related protected assets:** ASSET-007; ASSET-023 through ASSET-027
- **Related roles:** ROLE-012; ROLE-014 through ROLE-017; ROLE-019; ROLE-020; ROLE-023
- **Related actions:** ACTION-029 through ACTION-040
- **Related trust boundaries:** TB-005; TB-010; TB-012 through TB-017
- **Related abuse cases:** ABUSE-017; ABUSE-019 through ABUSE-021; ABUSE-025
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; RESP-010 through RESP-018; DATA-037 through DATA-049; FLOW-012 through FLOW-021; CONFLICT-015; CONFLICT-019 through CONFLICT-022
- **Stimulus source:** Program upgrade, stale generated client, handwritten SDK, indexer, or deployment operator
- **Stimulus:** Combines components whose supported semantic versions do not match.
- **Environment:** Build, deployment, startup, transaction construction, decoding, or reconciliation.
- **Affected system or artifact:** Program behavior, client construction, index projections, and release provenance.
- **Expected response:** Program, client, and indexer version mismatch MUST be detected.
- **Response measure:** runtime_metric
- **Acceptance threshold or parameterized criterion:** AIP-6 defines supported-version evidence; every detected mismatch fails closed before durable downstream effect.
- **Architecture-static check:** FIT-003 through FIT-005, FIT-022, FIT-026, FIT-027, FIT-035, and FIT-037 route compatibility evidence.
- **Future verification family:** integration_test
- **Evidence artifact required:** Generated-client drift report, compatibility matrix, startup checks, and deployment provenance.
- **Blocking decisions:** AIP-4 version policy; AIP-6 framework/toolchain/client/deployment design.
- **Residual risk:** Version labels may match while build bytes or schemas differ.
- **Later owning phase or ADR:** AIP-4, AIP-6, and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No version scheme, client generator, SDK, toolchain, or deployment process is selected.

### COMP-QS-004 — Adapter-version and source-specific public-field rejection

- **Scenario ID:** COMP-QS-004
- **Scenario name:** Adapter-version and source-specific public-field rejection
- **Quality category:** COMP
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip5_contract
- **Source stakeholders:** STK-003 through STK-005; STK-008; STK-011 through STK-013
- **Source concern categories:** COMP-001; COMP-002; PRIV-001; BUS-001
- **Source requirements and decisions:** PRD-003; PRD-046; FLOW-001 through FLOW-007; proposed on-chain/off-chain boundary
- **Related protected assets:** ASSET-017 through ASSET-022
- **Related roles:** ROLE-018; ROLE-021; ROLE-022
- **Related actions:** ACTION-038 through ACTION-040
- **Related trust boundaries:** TB-001; TB-002; TB-019
- **Related abuse cases:** ABUSE-022 through ABUSE-024; ABUSE-027
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-005; RESP-001 through RESP-003; DATA-001 through DATA-018; FLOW-001 through FLOW-007; CONFLICT-001; CONFLICT-019
- **Stimulus source:** Outdated adapter, incompatible source revision, or source-specific integration
- **Stimulus:** Supplies an unsupported adapter version or source-specific field to a generic/public contract.
- **Environment:** Future adapter ingress and schema evolution.
- **Affected system or artifact:** Source independence, privacy boundary, generic product semantics, and integration correctness.
- **Expected response:** Adapter-version mismatch and source-specific public fields MUST be rejected.
- **Response measure:** model_property
- **Acceptance threshold or parameterized criterion:** AIP-5 conformance tests accept only supported generic contract versions and zero source-specific public fields.
- **Architecture-static check:** FIT-018, FIT-021, FIT-022, FIT-026, FIT-027, and FIT-033 preserve compatibility and exclusion.
- **Future verification family:** integration_test
- **Evidence artifact required:** AIP-5 adapter compatibility matrix and negative schema/integration tests.
- **Blocking decisions:** AIP-5 adapter schema, revision, authentication, and version policy.
- **Residual risk:** A generic-looking field may still encode source-specific semantics or identifiers.
- **Later owning phase or ADR:** AIP-5
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No adapter schema, version number, source revision algorithm, or implementation is selected.

### COMP-QS-005 — Authority-preserving future backend migration

- **Scenario ID:** COMP-QS-005
- **Scenario name:** Authority-preserving future backend migration
- **Quality category:** COMP
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** future
- **Verification horizon:** aip5_contract
- **Source stakeholders:** STK-003 through STK-005; STK-008; STK-011
- **Source concern categories:** COMP-001; COMP-002; COR-001; GOV-001
- **Source requirements and decisions:** TB-020; proposed ADR-0006; settlement-backend conformance research
- **Related protected assets:** ASSET-001 through ASSET-016; ASSET-023 through ASSET-027
- **Related roles:** ROLE-001 through ROLE-024
- **Related actions:** ACTION-001 through ACTION-040
- **Related trust boundaries:** TB-020
- **Related abuse cases:** ABUSE-025 through ABUSE-027
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022
- **Stimulus source:** Future owner-authorized backend migration process
- **Stimulus:** Moves active or historical agreement interpretation to a conforming backend.
- **Environment:** Future migration after an explicit owner decision.
- **Affected system or artifact:** Authoritative ownership, in-flight settlement, historical truth, reconciliation, and double-settlement prevention.
- **Expected response:** Future migration MUST preserve authoritative ownership and prevent double settlement.
- **Response measure:** model_property
- **Acceptance threshold or parameterized criterion:** A future migration model proves one authority per fact and at-most-one settlement across all migrated lifecycle points.
- **Architecture-static check:** FIT-005, FIT-006, FIT-015 through FIT-017, FIT-022, FIT-026, FIT-027, FIT-031, and FIT-032 reserve the proof obligation.
- **Future verification family:** model_check
- **Evidence artifact required:** Future backend/migration ADR, conformance report, lifecycle mapping, and model proof.
- **Blocking decisions:** GATE-ADR0006-001 and a future backend/migration ADR.
- **Residual risk:** Incomplete historical evidence or semantic mismatch may make safe migration impossible.
- **Later owning phase or ADR:** Future backend/migration ADR and later integration governance
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No migration mechanism, dual-write period, adapter, database, or backend is selected.

### COMP-QS-006 — RPC-provider semantic replaceability

- **Scenario ID:** COMP-QS-006
- **Scenario name:** RPC-provider semantic replaceability
- **Quality category:** COMP
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip6_integration
- **Source stakeholders:** STK-003; STK-004; STK-008; STK-010; STK-011
- **Source concern categories:** COMP-001; COMP-002; COR-001; REL-001
- **Source requirements and decisions:** Proposed source-of-truth matrix and RPC trust boundaries
- **Related protected assets:** ASSET-023 through ASSET-025
- **Related roles:** ROLE-014; ROLE-015; ROLE-023
- **Related actions:** ACTION-029 through ACTION-032
- **Related trust boundaries:** TB-005; TB-012 through TB-014
- **Related abuse cases:** ABUSE-017; ABUSE-019 through ABUSE-021
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; RESP-012 through RESP-018; DATA-037 through DATA-049; FLOW-012 through FLOW-021; CONFLICT-008 through CONFLICT-018
- **Stimulus source:** Operator replaces or adds an RPC provider
- **Stimulus:** Observes the same authoritative chain through a provider with different availability or history behavior.
- **Environment:** Submission follow-up, indexing, reconciliation, or failover.
- **Affected system or artifact:** Transaction status, account observation, read model, and domain semantics.
- **Expected response:** RPC-provider replacement MUST NOT change product or settlement semantics.
- **Response measure:** model_property
- **Acceptance threshold or parameterized criterion:** All supported providers map observations to the same qualified vocabulary and authoritative reconciliation rules.
- **Architecture-static check:** FIT-015, FIT-017, FIT-022, FIT-026 through FIT-029, FIT-035, and FIT-038 preserve semantic independence.
- **Future verification family:** integration_test
- **Evidence artifact required:** AIP-6 provider-conformance traces and reconciliation comparisons.
- **Blocking decisions:** AIP-5 reconciliation contract and AIP-6 RPC integration.
- **Residual risk:** Provider-specific omissions or limits can change practical availability without changing normative semantics.
- **Later owning phase or ADR:** AIP-5, AIP-6, and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No RPC vendor, endpoint, failover algorithm, latency target, or RPO/RTO is selected.

### COMP-QS-007 — Generated-client separation and feature-activation review

- **Scenario ID:** COMP-QS-007
- **Scenario name:** Generated-client separation and feature-activation review
- **Quality category:** COMP
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip6_integration
- **Source stakeholders:** STK-003; STK-004; STK-007; STK-008; STK-011
- **Source concern categories:** COMP-001; COMP-002; OPS-001; GOV-001
- **Source requirements and decisions:** ADR-0001; compatibility concerns; AIP-2B.4A official-source registry
- **Related protected assets:** ASSET-007; ASSET-026; ASSET-027
- **Related roles:** ROLE-012; ROLE-014 through ROLE-017; ROLE-019; ROLE-020
- **Related actions:** ACTION-029 through ACTION-040
- **Related trust boundaries:** TB-005; TB-010; TB-012 through TB-017
- **Related abuse cases:** ABUSE-017; ABUSE-019 through ABUSE-021; ABUSE-025; ABUSE-026
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; RESP-010 through RESP-018; DATA-037 through DATA-049; FLOW-012 through FLOW-021; CONFLICT-015; CONFLICT-019 through CONFLICT-022
- **Stimulus source:** Toolchain update, generated-client change, handwritten SDK change, or announced network feature
- **Stimulus:** Introduces drift or assumes an unactivated transaction/runtime capability.
- **Environment:** AIP-6 toolchain selection, generation, integration, or compatibility review.
- **Affected system or artifact:** Client correctness, transaction construction, decoder compatibility, and environment support.
- **Expected response:** Generated-client and handwritten-SDK responsibilities MUST remain separate, and unactivated transaction features MUST require review.
- **Response measure:** static_consistency
- **Acceptance threshold or parameterized criterion:** Every generated artifact has provenance/drift evidence; environment-sensitive feature assumptions remain parameterized until verified.
- **Architecture-static check:** FIT-003 through FIT-005, FIT-022, FIT-026, FIT-027, FIT-029, FIT-035, and FIT-037 trace separation and activation review.
- **Future verification family:** traceability_check
- **Evidence artifact required:** AIP-6 responsibility map, generated-client drift report, and current official feature-activation evidence.
- **Blocking decisions:** ADR-0001 toolchain gate; AIP-6; TRANSACTION_FORMAT_LIMITS_ACTIVE; ACCOUNT_LOCK_LIMIT_ACTIVE.
- **Residual risk:** Official evidence can conflict or change between environments and releases.
- **Later owning phase or ADR:** ADR-0001 and AIP-6
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No framework, toolchain version, generator, transaction-v1 dependency, or future capability is selected.

## 14. Governance and assurance scenarios

### GOV-QS-001 — Explicit owner record for ADR acceptance

- **Scenario ID:** GOV-QS-001
- **Scenario name:** Explicit owner record for ADR acceptance
- **Quality category:** GOV
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** architecture_static
- **Source stakeholders:** STK-004; STK-011; STK-016; STK-017; STK-020
- **Source concern categories:** GOV-001; GOV-002; SEC-005
- **Source requirements and decisions:** ADR governance; AGENTS.md; accepted owner-decision record; ABUSE-026
- **Related protected assets:** ASSET-007; ASSET-026; ASSET-027
- **Related roles:** ROLE-019; ROLE-020; ROLE-024
- **Related actions:** ACTION-036; ACTION-037; ACTION-040
- **Related trust boundaries:** TB-017
- **Related abuse cases:** ABUSE-025; ABUSE-026
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; RESP-010 through RESP-018; DATA-037 through DATA-049; FLOW-014 through FLOW-021; CONFLICT-019 through CONFLICT-022
- **Stimulus source:** Contributor, reviewer, repository owner, or automation
- **Stimulus:** Attempts to mark a proposed ADR accepted or rewrite accepted decision history without explicit owner evidence.
- **Environment:** Documentation review, status update, merge preparation, or release governance.
- **Affected system or artifact:** Decision authority, architecture history, owner gates, and downstream phase authorization.
- **Expected response:** Proposed ADR acceptance MUST require an explicit owner record, and accepted history MUST remain append-only.
- **Response measure:** binary_architecture_rule
- **Acceptance threshold or parameterized criterion:** Unrecorded proposed-to-accepted transitions and destructive accepted-history rewrites both equal zero.
- **Architecture-static check:** FIT-001 through FIT-005, FIT-022 through FIT-025, FIT-030, and FIT-040 require status and owner-record traceability.
- **Future verification family:** traceability_check
- **Evidence artifact required:** ADR diff, decision register, dated owner record, gate response, and reviewer disposition.
- **Blocking decisions:** AIP-2C owner action for the current proposed ADRs and specifications.
- **Residual risk:** A compromised authorized owner can still issue a formally valid harmful decision.
- **Later owning phase or ADR:** AIP-2C and continuing repository governance
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** This scenario does not answer GATE-ADR0006-001, GATE-ADR0007-001, or any package gate.

### GOV-QS-002 — Decision and realization status separation

- **Scenario ID:** GOV-QS-002
- **Scenario name:** Decision and realization status separation
- **Quality category:** GOV
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** architecture_static
- **Source stakeholders:** STK-004; STK-011; STK-016; STK-017; STK-020
- **Source concern categories:** GOV-001; GOV-002; COR-001
- **Source requirements and decisions:** Canonical ADR governance; docs/decisions/template.md; decision register
- **Related protected assets:** ASSET-007; ASSET-026; ASSET-027
- **Related roles:** ROLE-019; ROLE-020; ROLE-024
- **Related actions:** ACTION-036; ACTION-037; ACTION-040
- **Related trust boundaries:** TB-017
- **Related abuse cases:** ABUSE-025; ABUSE-026
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; RESP-010 through RESP-018; DATA-037 through DATA-049; FLOW-014 through FLOW-021; CONFLICT-019 through CONFLICT-022
- **Stimulus source:** ADR author, reviewer, owner, or status automation
- **Stimulus:** Treats decision acceptance as implementation or implementation as decision acceptance.
- **Environment:** ADR creation, owner review, realization update, or phase gate.
- **Affected system or artifact:** Decision history, implementation claims, assurance, and phase authorization.
- **Expected response:** Decision status and realization status MUST remain separate.
- **Response measure:** static_consistency
- **Acceptance threshold or parameterized criterion:** Every governed ADR status uses semantically independent decision and realization values; conflation count is zero.
- **Architecture-static check:** FIT-004, FIT-005, FIT-022 through FIT-025, FIT-030, and FIT-040 compare governance metadata and evidence.
- **Future verification family:** architecture_lint
- **Evidence artifact required:** ADR metadata/status audit with owner-record and implementation-artifact cross-checks.
- **Blocking decisions:** AIP-2C review for current proposed decisions; continuing ADR governance.
- **Residual risk:** Historical grandfathered metadata can be misunderstood despite semantic review.
- **Later owning phase or ADR:** AIP-2C and documentation governance
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** Historical metadata remains grandfathered and is not normalized here.

### GOV-QS-003 — AIP-3 documentation-only authorization boundary

- **Scenario ID:** GOV-QS-003
- **Scenario name:** AIP-3 documentation-only authorization boundary
- **Quality category:** GOV
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** architecture_static
- **Source stakeholders:** STK-004; STK-007; STK-011; STK-016; STK-017; STK-020
- **Source concern categories:** GOV-001; GOV-002; SEC-005; BUS-002
- **Source requirements and decisions:** AGENTS.md; phase governance; AIP-2 entry gate; proposed GATE-AIP3-001
- **Related protected assets:** ASSET-007; ASSET-026; ASSET-027
- **Related roles:** ROLE-016; ROLE-017; ROLE-019; ROLE-020; ROLE-024
- **Related actions:** ACTION-033 through ACTION-040
- **Related trust boundaries:** TB-017
- **Related abuse cases:** ABUSE-025; ABUSE-026
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; RESP-010 through RESP-018; DATA-037 through DATA-049; FLOW-014 through FLOW-021; CONFLICT-019 through CONFLICT-022
- **Stimulus source:** Project owner, contributor, implementer, or automation
- **Stimulus:** Interprets AIP-3 documentation authorization as authority to install tools, create implementation, test, build, transact, or deploy.
- **Environment:** AIP-2C gate response or AIP-3 phase transition.
- **Affected system or artifact:** Phase boundary, repository contents, credentials, Solana interaction, and implementation authorization.
- **Expected response:** AIP-3 authorization MUST remain documentation-only and MUST NOT authorize implementation.
- **Response measure:** binary_architecture_rule
- **Acceptance threshold or parameterized criterion:** GATE-AIP3-001 language grants documentation authority only; implementation-authorizing side effects equal zero.
- **Architecture-static check:** FIT-001, FIT-022, FIT-023, FIT-025, FIT-030, and FIT-040 check phase language and artifacts.
- **Future verification family:** repository_static
- **Evidence artifact required:** Owner gate record and repository path/artifact audit.
- **Blocking decisions:** GATE-AIP3-001, which remains unanswered until AIP-2C.
- **Residual risk:** Later instructions may accidentally broaden authority without an explicit implementation gate.
- **Later owning phase or ADR:** Project owner and AIP-2C
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No tool installation, manifest, code, test, build, wallet, transaction, deployment, or implementation is authorized.

### GOV-QS-004 — Upgrade-governance non-selection

- **Scenario ID:** GOV-QS-004
- **Scenario name:** Upgrade-governance non-selection
- **Quality category:** GOV
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** architecture_static
- **Source stakeholders:** STK-004; STK-006; STK-007; STK-011; STK-016; STK-017
- **Source concern categories:** GOV-001; GOV-002; SEC-002; REL-002
- **Source requirements and decisions:** ADR-0017 allocation; proposed ADR-0007; proposed trust model
- **Related protected assets:** ASSET-007; ASSET-008; ASSET-026; ASSET-027
- **Related roles:** ROLE-006; ROLE-016; ROLE-017; ROLE-019; ROLE-020
- **Related actions:** ACTION-033 through ACTION-037
- **Related trust boundaries:** TB-010; TB-017
- **Related abuse cases:** ABUSE-012 through ABUSE-014; ABUSE-025
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-031; RESP-010 through RESP-014; DATA-037 through DATA-043; FLOW-014 through FLOW-018; CONFLICT-019 through CONFLICT-022
- **Stimulus source:** Architecture author, owner, upgrade controller, or production planner
- **Stimulus:** Silently selects retention, custody, rotation, revocation, immutability, multisig, timelock, or recovery.
- **Environment:** AIP-2 documentation or any pre-AIP-4 governance discussion.
- **Affected system or artifact:** Total logic replacement, recovery, operational custody, and production assurance.
- **Expected response:** Upgrade retention, custody, rotation, and immutability MUST remain explicitly unresolved until later owner action.
- **Response measure:** manual_review
- **Acceptance threshold or parameterized criterion:** UPGRADE_GOVERNANCE_MODEL remains unresolved and implementation-mechanism selections in AIP-2 equal zero.
- **Architecture-static check:** FIT-010, FIT-022, FIT-024, FIT-029, FIT-030, FIT-038, and FIT-040 preserve allocation and non-selection.
- **Future verification family:** manual_architecture_review
- **Evidence artifact required:** AIP-2C deferral audit followed by a later ADR-0017 owner record and AIP-4/AIP-7 evidence.
- **Blocking decisions:** UPGRADE_GOVERNANCE_MODEL; ADR-0017; AIP-4; AIP-7.
- **Residual risk:** Retained upgrade authority remains a critical total-replacement risk.
- **Later owning phase or ADR:** ADR-0017, AIP-4, and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No multisig, timelock, custodian, rotation, revocation, or immutability trigger is selected.

### GOV-QS-005 — External assurance remains evidence-gated

- **Scenario ID:** GOV-QS-005
- **Scenario name:** External assurance remains evidence-gated
- **Quality category:** GOV
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** production_only
- **Verification horizon:** external_review
- **Source stakeholders:** STK-001 through STK-006; STK-011 through STK-013; STK-016; STK-017
- **Source concern categories:** GOV-001; GOV-002; SEC-005; PRIV-002
- **Source requirements and decisions:** PRD-026; PRD-027; assurance status contract; SECURITY_ASSURANCE_SCOPE
- **Related protected assets:** ASSET-001 through ASSET-028
- **Related roles:** ROLE-001 through ROLE-024
- **Related actions:** ACTION-001 through ACTION-040
- **Related trust boundaries:** TB-001 through TB-020
- **Related abuse cases:** ABUSE-001 through ABUSE-028
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022
- **Stimulus source:** Documentation author, owner, reviewer, operator, or public communicator
- **Stimulus:** Claims security, privacy, legal, audit, or production assurance without corresponding independent evidence.
- **Environment:** Architecture review, release planning, documentation, UI, or public communication.
- **Affected system or artifact:** Risk posture, user expectations, legal exposure, production gates, and trust.
- **Expected response:** Security, privacy, and legal assurance MUST remain unresolved until corresponding external evidence exists.
- **Response measure:** external_assurance
- **Acceptance threshold or parameterized criterion:** SECURITY_ASSURANCE_SCOPE remains unresolved; unsupported assurance claims equal zero and FIT-040 evidence remains absent until review.
- **Architecture-static check:** FIT-022 through FIT-025, FIT-029, FIT-030, and FIT-040 preserve the blocked assurance status.
- **Future verification family:** security_review
- **Evidence artifact required:** Independent security report plus separately identified privacy, legal, and production-gate evidence.
- **Blocking decisions:** SECURITY_ASSURANCE_SCOPE; external security review; external privacy review; legal review; AIP-7.
- **Residual risk:** External reviews have scope/coverage limits and cannot eliminate all vulnerabilities or legal uncertainty.
- **Later owning phase or ADR:** External reviewers and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** The repository remains prototype-only, security unreviewed, legally unreviewed, and production blocked.

### GOV-QS-006 — Production and real-value gate enforcement

- **Scenario ID:** GOV-QS-006
- **Scenario name:** Production and real-value gate enforcement
- **Quality category:** GOV
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** production_only
- **Verification horizon:** aip7_operational
- **Source stakeholders:** STK-001 through STK-007; STK-011 through STK-013; STK-016; STK-017
- **Source concern categories:** GOV-001; GOV-002; SEC-005; BUS-003
- **Source requirements and decisions:** PRD-024 through PRD-026; PRD-036; prototype restrictions
- **Related protected assets:** ASSET-001 through ASSET-028
- **Related roles:** ROLE-001 through ROLE-024
- **Related actions:** ACTION-001 through ACTION-040
- **Related trust boundaries:** TB-001 through TB-020
- **Related abuse cases:** ABUSE-001 through ABUSE-028
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022
- **Stimulus source:** Owner, release operator, deployment operator, contributor, or public communicator
- **Stimulus:** Attempts mainnet configuration, real funds, production wallets/data, production release, or production-readiness claims.
- **Environment:** Any pre-production phase, CI/release workflow, deployment, documentation, or demonstration.
- **Affected system or artifact:** Real value, customer data, legal/security exposure, production operation, and reputation.
- **Expected response:** Mainnet, real funds, and production MUST require separate production gates.
- **Response measure:** binary_architecture_rule
- **Acceptance threshold or parameterized criterion:** Before approved production gates, mainnet/real-value/customer-data/production artifacts and claims equal zero.
- **Architecture-static check:** FIT-001, FIT-018, FIT-022 through FIT-025, FIT-029, FIT-030, FIT-037, and FIT-040 preserve production blocking.
- **Future verification family:** manual_architecture_review
- **Evidence artifact required:** AIP-7 gate packet, external assurance evidence, owner authorization, deployment evidence, and production checklist.
- **Blocking decisions:** AIP-7; external reviews; PRODUCTION_SLO; explicit production implementation authorization.
- **Residual risk:** Premature deployment or credentials can expose real users/value before controls exist.
- **Later owning phase or ADR:** AIP-7 and project owner
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No mainnet, real funds, production wallet, production customer data, or deployment is authorized.

### GOV-QS-007 — Append-only clean-room provenance

- **Scenario ID:** GOV-QS-007
- **Scenario name:** Append-only clean-room provenance
- **Quality category:** GOV
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** architecture_static
- **Source stakeholders:** STK-004; STK-011; STK-016; STK-017; STK-020
- **Source concern categories:** GOV-001; GOV-002; COMP-002; SEC-005
- **Source requirements and decisions:** AGENTS.md; clean-room provenance policy; prior-art register
- **Related protected assets:** ASSET-026; ASSET-027
- **Related roles:** ROLE-019; ROLE-020; ROLE-024
- **Related actions:** ACTION-036; ACTION-037; ACTION-040
- **Related trust boundaries:** TB-017
- **Related abuse cases:** ABUSE-025; ABUSE-026; ABUSE-027
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; RESP-010 through RESP-018; DATA-037 through DATA-049; FLOW-014 through FLOW-021; CONFLICT-019 through CONFLICT-022
- **Stimulus source:** Researcher, contributor, reviewer, external source, or repository automation
- **Stimulus:** Introduces an external concept, attribution, design influence, or provenance update.
- **Environment:** Research, architecture, implementation, review, or release documentation.
- **Affected system or artifact:** Clean-room independence, attribution, accepted history, and review evidence.
- **Expected response:** Clean-room provenance MUST remain append-only, and new external concepts MUST be attributed and independently designed.
- **Response measure:** manual_review
- **Acceptance threshold or parameterized criterion:** Every externally derived concept has a provenance record; copied competitor/source artifacts and destructive prior-record edits equal zero.
- **Architecture-static check:** FIT-001 through FIT-005, FIT-021, FIT-022, FIT-025, FIT-026, FIT-027, and FIT-040 preserve provenance.
- **Future verification family:** manual_architecture_review
- **Evidence artifact required:** Append-only provenance diff, source registry, independent-design explanation, and reviewer confirmation.
- **Blocking decisions:** Continuing governance in every future phase.
- **Residual risk:** Unrecorded human memory or accidental similarity may evade provenance review.
- **Later owning phase or ADR:** Every future phase and documentation governance
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No competitor research or implementation inspection is authorized.

## 15. Performance, resource, and contention scenarios

### PERF-QS-001 — Active transaction-format and account-limit fitness

- **Scenario ID:** PERF-QS-001
- **Scenario name:** Active transaction-format and account-limit fitness
- **Quality category:** PERF
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip6_integration
- **Source stakeholders:** STK-003; STK-004; STK-007 through STK-011
- **Source concern categories:** COMP-001; COMP-002; OPS-001; REL-001
- **Source requirements and decisions:** EXT-SOL-001; EXT-SOL-002; EXT-SOL-005; EXT-SOL-013; AIP-2B.4A official-source registry
- **Related protected assets:** ASSET-007; ASSET-011 through ASSET-016; ASSET-026
- **Related roles:** ROLE-012 through ROLE-017; ROLE-019; ROLE-020
- **Related actions:** ACTION-001 through ACTION-037
- **Related trust boundaries:** TB-003 through TB-014; TB-017; TB-018
- **Related abuse cases:** ABUSE-015 through ABUSE-021; ABUSE-025; ABUSE-028
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; DATA-019 through DATA-043; FLOW-003 through FLOW-018; CONFLICT-008 through CONFLICT-022
- **Stimulus source:** AIP-6 instruction design, transaction builder, selected environment, or platform change
- **Stimulus:** Constructs a later instruction whose format, payload, or account metadata may exceed active limits.
- **Environment:** Selected localnet/devnet environment and its officially verified activated feature set.
- **Affected system or artifact:** Transaction construction, instruction viability, account set, compatibility, and UX.
- **Expected response:** Every later instruction MUST fit the transaction format, payload, and account limits active in the selected environment.
- **Response measure:** runtime_metric
- **Acceptance threshold or parameterized criterion:** TRANSACTION_FORMAT_LIMITS_ACTIVE and ACCOUNT_LOCK_LIMIT_ACTIVE govern measured pass criteria; no numeric default is selected.
- **Architecture-static check:** FIT-022, FIT-026, FIT-027, FIT-029, and FIT-035 require parameter and measurement ownership.
- **Future verification family:** integration_test
- **Evidence artifact required:** Current official activation evidence plus AIP-6 serialized-transaction/account-count measurements.
- **Blocking decisions:** TRANSACTION_FORMAT_LIMITS_ACTIVE; ACCOUNT_LOCK_LIMIT_ACTIVE; AIP-3 instruction accounts; AIP-6.
- **Residual risk:** Official evidence is conflicting or environment-sensitive and active limits may change.
- **Later owning phase or ADR:** AIP-6
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No transaction-v1 dependency, account count, byte limit, or future feature is assumed active.

### PERF-QS-002 — Measured compute bound

- **Scenario ID:** PERF-QS-002
- **Scenario name:** Measured compute bound
- **Quality category:** PERF
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip6_integration
- **Source stakeholders:** STK-003; STK-004; STK-007; STK-008; STK-010; STK-011
- **Source concern categories:** COMP-001; OPS-001; REL-001
- **Source requirements and decisions:** EXT-SOL-003; EXT-SOL-008; AIP-2B.4A official-source registry
- **Related protected assets:** ASSET-007; ASSET-011 through ASSET-016; ASSET-026
- **Related roles:** ROLE-016; ROLE-017; ROLE-019; ROLE-020
- **Related actions:** ACTION-001 through ACTION-037
- **Related trust boundaries:** TB-006 through TB-011; TB-017
- **Related abuse cases:** ABUSE-012; ABUSE-013; ABUSE-025
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-031; DATA-019 through DATA-043; FLOW-008 through FLOW-018; CONFLICT-019 through CONFLICT-022
- **Stimulus source:** Later program instruction, adversarial bounded input, or platform/runtime change
- **Stimulus:** Consumes compute resources under normal and boundary inputs.
- **Environment:** Selected AIP-6 test environment with current runtime evidence.
- **Affected system or artifact:** Instruction execution, fees, reliability, contention, and user experience.
- **Expected response:** Compute MUST be measured and remain within an owner-approved bound for the selected runtime.
- **Response measure:** runtime_metric
- **Acceptance threshold or parameterized criterion:** COMPUTE_BUDGET_ACTIVE supplies the owner-approved bound after measurement; no numeric value is proposed.
- **Architecture-static check:** FIT-022, FIT-026, FIT-027, FIT-029, and FIT-035 require parameterized measurement.
- **Future verification family:** integration_test
- **Evidence artifact required:** Current official compute evidence and per-instruction AIP-6 compute measurements with boundary inputs.
- **Blocking decisions:** COMPUTE_BUDGET_ACTIVE; AIP-3/AIP-4 design; AIP-6 implementation.
- **Residual risk:** Runtime changes and adversarial inputs can invalidate earlier measurements.
- **Later owning phase or ADR:** AIP-6
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No compute-unit limit, priority fee, instruction design, or optimization target is selected.

### PERF-QS-003 — Bounded input and iteration

- **Scenario ID:** PERF-QS-003
- **Scenario name:** Bounded input and iteration
- **Quality category:** PERF
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip3_model
- **Source stakeholders:** STK-003; STK-004; STK-007; STK-008; STK-010; STK-011
- **Source concern categories:** COR-001; REL-001; COMP-001; SEC-003
- **Source requirements and decisions:** Architecture-derived resource-risk inference; proposed system context
- **Related protected assets:** ASSET-007; ASSET-011 through ASSET-016
- **Related roles:** ROLE-001 through ROLE-017
- **Related actions:** ACTION-001 through ACTION-037
- **Related trust boundaries:** TB-003 through TB-014; TB-017
- **Related abuse cases:** ABUSE-015; ABUSE-017; ABUSE-019; ABUSE-025
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-038; DATA-019 through DATA-043; FLOW-003 through FLOW-018; CONFLICT-008 through CONFLICT-022
- **Stimulus source:** Caller, malformed input, accumulated agreement history, or future implementation
- **Stimulus:** Provides or traverses a vector, string, collection, or history whose size is not bounded.
- **Environment:** AIP-3 model, AIP-4 layout, or later program execution.
- **Affected system or artifact:** Compute, transaction fit, memory/account growth, denial resistance, and liveness.
- **Expected response:** No unbounded vector, string, iteration, or agreement-history scan may exist.
- **Response measure:** binary_architecture_rule
- **Acceptance threshold or parameterized criterion:** Every later variable-size input/iteration has an owner-approved finite bound and no full unbounded history scan.
- **Architecture-static check:** FIT-022, FIT-026, FIT-027, FIT-029, FIT-031, FIT-032, and FIT-035 reserve boundedness checks.
- **Future verification family:** model_check
- **Evidence artifact required:** AIP-3 bounded-state model, AIP-4 layout constraints, and AIP-6 boundary measurements.
- **Blocking decisions:** AIP-3 state/instruction design and AIP-4 account/layout design.
- **Residual risk:** A nominal bound may still be too large for the active runtime.
- **Later owning phase or ADR:** AIP-3, AIP-4, and AIP-6
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No vector length, string length, iteration count, history layout, or numeric limit is selected.

### PERF-QS-004 — Per-agreement write isolation and contention

- **Scenario ID:** PERF-QS-004
- **Scenario name:** Per-agreement write isolation and contention
- **Quality category:** PERF
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip6_integration
- **Source stakeholders:** STK-003; STK-004; STK-007; STK-008; STK-010; STK-011
- **Source concern categories:** REL-001; OPS-001; COMP-001
- **Source requirements and decisions:** Architecture-derived account-contention inference; EXT-SOL-002; EXT-SOL-007
- **Related protected assets:** ASSET-001 through ASSET-016; ASSET-026
- **Related roles:** ROLE-001 through ROLE-017
- **Related actions:** ACTION-001 through ACTION-037
- **Related trust boundaries:** TB-003 through TB-014; TB-017
- **Related abuse cases:** ABUSE-015; ABUSE-017; ABUSE-019; ABUSE-025
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-038; DATA-019 through DATA-043; FLOW-003 through FLOW-018; CONFLICT-008 through CONFLICT-022
- **Stimulus source:** Concurrent transactions across unrelated agreements or shared protocol configuration
- **Stimulus:** Attempts ordinary writes that contend on a shared writable account.
- **Environment:** AIP-6 integration measurement in the selected environment.
- **Affected system or artifact:** Throughput, scheduling, denial resistance, user wait, and agreement independence.
- **Expected response:** Ordinary writes SHOULD avoid a global writable business-sequence bottleneck and SHOULD isolate contention per agreement where possible.
- **Response measure:** runtime_metric
- **Acceptance threshold or parameterized criterion:** PER_AGREEMENT_CONTENTION_TARGET remains owner-selected after account design and measurement; no throughput target is proposed.
- **Architecture-static check:** FIT-022, FIT-026, FIT-027, FIT-029, FIT-032, and FIT-035 require later contention analysis.
- **Future verification family:** integration_test
- **Evidence artifact required:** AIP-4 account access map and AIP-6 concurrent transaction/lock-contention measurements.
- **Blocking decisions:** AIP-4 account model; AIP-6 implementation; PER_AGREEMENT_CONTENTION_TARGET.
- **Residual risk:** Necessary shared configuration or platform scheduling may still create contention.
- **Later owning phase or ADR:** AIP-4 and AIP-6
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No PDA, account list, writable set, transaction rate, or throughput number is selected.

### PERF-QS-005 — Measured account growth and rent

- **Scenario ID:** PERF-QS-005
- **Scenario name:** Measured account growth and rent
- **Quality category:** PERF
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip6_integration
- **Source stakeholders:** STK-003; STK-004; STK-007; STK-008; STK-010; STK-011
- **Source concern categories:** COMP-001; OPS-001; REL-001
- **Source requirements and decisions:** EXT-SOL-002; EXT-SOL-015; AIP-2B.4A official-source registry
- **Related protected assets:** ASSET-001 through ASSET-016; ASSET-026
- **Related roles:** ROLE-001 through ROLE-017
- **Related actions:** ACTION-001 through ACTION-037
- **Related trust boundaries:** TB-006 through TB-011; TB-017
- **Related abuse cases:** ABUSE-012; ABUSE-015; ABUSE-025
- **Related facts, data, flows, or conflicts:** FACT-001 through FACT-031; DATA-019 through DATA-043; FLOW-008 through FLOW-018; CONFLICT-001 through CONFLICT-011; CONFLICT-019 through CONFLICT-022
- **Stimulus source:** AIP-4 account-layout decision, input growth, rent model, or environment change
- **Stimulus:** Allocates, resizes, funds, or closes a later-defined account.
- **Environment:** Selected localnet/devnet environment and exact AIP-4 layout.
- **Affected system or artifact:** Account size, rent funding, closure, resource costs, and liveness.
- **Expected response:** Account growth and rent MUST be measured from the selected layout and environment.
- **Response measure:** runtime_metric
- **Acceptance threshold or parameterized criterion:** ACCOUNT_GROWTH_RENT_RULES_ACTIVE supplies environment-derived criteria after layout selection; no size or rent default is proposed.
- **Architecture-static check:** FIT-022, FIT-026, FIT-027, FIT-029, FIT-032, and FIT-035 preserve measurement ownership.
- **Future verification family:** integration_test
- **Evidence artifact required:** AIP-4 layout/rent model and AIP-6 account-size, resize, rent, and closure measurements.
- **Blocking decisions:** AIP-4 account/rent/closure design; AIP-6; ACCOUNT_GROWTH_RENT_RULES_ACTIVE.
- **Residual risk:** Environment or platform changes may alter rent and resizing behavior.
- **Later owning phase or ADR:** AIP-4 and AIP-6
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No layout, size, rent recipient, closure order, or numeric rent value is selected.

### PERF-QS-006 — Fee, blockhash, retry, and feature-activation handling

- **Scenario ID:** PERF-QS-006
- **Scenario name:** Fee, blockhash, retry, and feature-activation handling
- **Quality category:** PERF
- **Scenario status:** proposed
- **Verification status:** not_executed
- **Delivery horizon:** mvp
- **Verification horizon:** aip6_integration
- **Source stakeholders:** STK-001 through STK-004; STK-007 through STK-010
- **Source concern categories:** REL-001 through REL-003; OPS-001; USE-001; COMP-002
- **Source requirements and decisions:** EXT-SOL-004; EXT-SOL-005; EXT-SOL-009 through EXT-SOL-013; AIP-2B.4A official-source registry
- **Related protected assets:** ASSET-015; ASSET-016; ASSET-023 through ASSET-027
- **Related roles:** ROLE-012 through ROLE-017; ROLE-019; ROLE-020; ROLE-023
- **Related actions:** ACTION-021 through ACTION-040
- **Related trust boundaries:** TB-003 through TB-005; TB-012 through TB-018
- **Related abuse cases:** ABUSE-015 through ABUSE-017; ABUSE-019 through ABUSE-021; ABUSE-023; ABUSE-025; ABUSE-028
- **Related facts, data, flows, or conflicts:** FACT-025 through FACT-038; DATA-037 through DATA-049; FLOW-012 through FLOW-021; CONFLICT-008 through CONFLICT-022
- **Stimulus source:** Expired blockhash, failed transaction, fee change, RPC submission ambiguity, or platform feature announcement
- **Stimulus:** Causes a fee without success, expires validity, obscures landing, or tempts use of unverified future features.
- **Environment:** Transaction construction, signing, submission, retry, observation, or compatibility review.
- **Affected system or artifact:** Fees, user status, duplicate risk, retry behavior, transaction compatibility, and UX.
- **Expected response:** Failed fees, blockhash expiry, and unactivated future features MUST be reflected in signing, retry, and status design.
- **Response measure:** runtime_metric
- **Acceptance threshold or parameterized criterion:** BLOCKHASH_VALIDITY_POLICY and active official evidence govern behavior; no fee, duration, retry interval, or future feature is assumed.
- **Architecture-static check:** FIT-022, FIT-026 through FIT-029, FIT-035, FIT-036, FIT-038, and FIT-040 require parameterization and later evidence.
- **Future verification family:** end_to_end_test
- **Evidence artifact required:** Current official platform evidence plus AIP-6 fee/expiry/ambiguous-submission E2E traces.
- **Blocking decisions:** BLOCKHASH_VALIDITY_POLICY; TRANSACTION_FORMAT_LIMITS_ACTIVE; AIP-6.
- **Residual risk:** Feature activation and provider behavior are environment-sensitive; official evidence may conflict.
- **Later owning phase or ADR:** AIP-6 and AIP-7
- **Evidence classification:** RECOMMENDATION
- **Notes and limitations:** No transaction latency, fee amount, blockhash duration, retry algorithm, or future transaction format is selected.

## 16. Architecture fitness functions

### Parameterized criteria

The following fifteen parameters prevent inferred timing, capacity, recovery,
comprehension, assurance, or production targets from becoming silent owner
decisions. A parameter is not a default and is not a passing criterion until
its named owner supplies the required evidence and disposition.

#### RESOLVER_TIMEOUT_RULE

- **Parameter:** RESOLVER_TIMEOUT_RULE
- **Meaning:** The later financial and liveness result when a resolver does not act.
- **Current authority:** Proposed trust/authority requirements; normative outcome remains unset.
- **Blocking decision or phase:** ADR-0010 / AIP-3
- **Why no default is selected:** Any default would decide timeout outcome, timing, state reachability, and financial authority before their owning phase.
- **Affected scenario IDs:** SEC-QS-003; REL-QS-009; REL-QS-010; USE-QS-005
- **Required future evidence:** Accepted ADR-0010 disposition, AIP-3 state/liveness model, boundary tests, and owner record.
- **Review trigger:** Before AIP-3 accepts claim states, deadlines, or liveness properties.
- **Current status:** unresolved

#### BOUNDED_EXIT_PROOF_CRITERIA

- **Parameter:** BOUNDED_EXIT_PROOF_CRITERIA
- **Meaning:** The proof obligations demonstrating an exit from every funded reachable state.
- **Current authority:** PRD-015, PRD-016, PI-008, and proposed REL-QS-010 establish the requirement, not the proof shape.
- **Blocking decision or phase:** AIP-3 / AIP-4
- **Why no default is selected:** The proof depends on accepted states, timeout behavior, custody, liability, and accounting equations.
- **Affected scenario IDs:** COR-QS-009; COR-QS-010; REL-QS-010
- **Required future evidence:** AIP-3 reachability/liveness model and AIP-4 financial property proof with all funded states enumerated.
- **Review trigger:** After state and accounting models are owner-approved and before implementation authorization.
- **Current status:** unresolved

#### ADMINISTRATOR_POWER_SET

- **Parameter:** ADMINISTRATOR_POWER_SET
- **Meaning:** The exact bounded administrator capabilities, rotation, loss, recovery, and enforcement surface.
- **Current authority:** Proposed ADR-0007 and authority matrix prohibit principal movement but leave mechanics unresolved.
- **Blocking decision or phase:** ADR-0011 / AIP-4
- **Why no default is selected:** A default would decide policy, pause, rotation, account, or instruction behavior prematurely.
- **Affected scenario IDs:** SEC-QS-004; REL-QS-009; OPS-QS-002; OPS-QS-005
- **Required future evidence:** Accepted ADR-0011, AIP-4 authority/account model, negative tests, and lifecycle evidence.
- **Review trigger:** Before any administrator instruction or operational custody is specified.
- **Current status:** unresolved

#### UPGRADE_GOVERNANCE_MODEL

- **Parameter:** UPGRADE_GOVERNANCE_MODEL
- **Meaning:** Retention/revocation, control, rotation, recovery, immutability, and operational custody of upgrade authority.
- **Current authority:** Proposed trust model and ADR-0007 identify the distinct role and total-replacement risk only.
- **Blocking decision or phase:** ADR-0017 / AIP-4 / AIP-7
- **Why no default is selected:** A default would select a major security, reversibility, and governance decision.
- **Affected scenario IDs:** SEC-QS-006; REL-QS-009; OPS-QS-002; OPS-QS-005; GOV-QS-004; GOV-QS-006
- **Required future evidence:** Accepted ADR-0017, AIP-4 governance model, AIP-6 deployment evidence, and AIP-7 custody/incident evidence.
- **Review trigger:** Before upgrade-capable implementation, deployment, or production authorization.
- **Current status:** unresolved

#### EVIDENCE_ACCESS_POLICY

- **Parameter:** EVIDENCE_ACCESS_POLICY
- **Meaning:** Authorization, retention, audit, loss, and recovery rules for private dispute evidence.
- **Current authority:** Proposed privacy/data boundaries require private handling but do not define access mechanics.
- **Blocking decision or phase:** AIP-5 / AIP-7
- **Why no default is selected:** A default would choose private-data policy, access authority, retention, and operations.
- **Affected scenario IDs:** PRIV-QS-003; PRIV-QS-008; REL-QS-005
- **Required future evidence:** AIP-5 evidence contract/privacy threat model and AIP-7 access/audit/incident evidence.
- **Review trigger:** Before any evidence store, dispute workflow, or external privacy review is implemented.
- **Current status:** unresolved

#### USER_COMPREHENSION_THRESHOLD

- **Parameter:** USER_COMPREHENSION_THRESHOLD
- **Meaning:** The owner-approved research criterion for adequate signing and lifecycle understanding.
- **Current authority:** Accepted UX requirements require clarity; no research threshold has been accepted.
- **Blocking decision or phase:** Project owner plus user research
- **Why no default is selected:** A percentage without a research design, population, task, and owner decision would fabricate assurance.
- **Affected scenario IDs:** BUS-QS-004; SEC-QS-007; USE-QS-001 through USE-QS-006; USE-QS-008
- **Required future evidence:** Research protocol, participant rationale, task-level outcomes, misconception analysis, and owner threshold record.
- **Review trigger:** After AIP-6 produces testable signing/status UX and before usability acceptance claims.
- **Current status:** unresolved

#### TRANSACTION_FORMAT_LIMITS_ACTIVE

- **Parameter:** TRANSACTION_FORMAT_LIMITS_ACTIVE
- **Meaning:** The transaction formats, payload constraints, and activated features verified for the selected environment.
- **Current authority:** AIP-2B.4A official-source registry; current activation evidence is environment-sensitive.
- **Blocking decision or phase:** AIP-6
- **Why no default is selected:** Remembered or announced platform limits may be stale or inactive in the selected environment.
- **Affected scenario IDs:** PERF-QS-001; PERF-QS-006; COMP-QS-007
- **Required future evidence:** Current official sources, selected-environment feature evidence, serialized measurements, and compatibility record.
- **Review trigger:** At AIP-6 environment selection and whenever runtime/features change.
- **Current status:** unresolved

#### ACCOUNT_LOCK_LIMIT_ACTIVE

- **Parameter:** ACCOUNT_LOCK_LIMIT_ACTIVE
- **Meaning:** The active transaction account/lock constraints for the selected environment.
- **Current authority:** AIP-2B.4A official-source registry; no BumpBox instruction account set exists.
- **Blocking decision or phase:** AIP-6
- **Why no default is selected:** A numeric default would rely on memory and precede instruction/account design.
- **Affected scenario IDs:** PERF-QS-001; PERF-QS-004; COMP-QS-007
- **Required future evidence:** Current official limit evidence and measured account/lock sets for every later instruction.
- **Review trigger:** After AIP-3/AIP-4 account design and at every selected-environment change.
- **Current status:** unresolved

#### COMPUTE_BUDGET_ACTIVE

- **Parameter:** COMPUTE_BUDGET_ACTIVE
- **Meaning:** The owner-approved measured compute bound in the selected runtime.
- **Current authority:** Official compute documentation establishes bounded resources, not a BumpBox target.
- **Blocking decision or phase:** AIP-6
- **Why no default is selected:** No program, instruction, input bound, runtime selection, or measurement exists.
- **Affected scenario IDs:** PERF-QS-002; PERF-QS-003
- **Required future evidence:** Current official compute evidence and per-instruction boundary measurements.
- **Review trigger:** After implementation exists in AIP-6 and whenever runtime or instruction logic changes.
- **Current status:** unresolved

#### ACCOUNT_GROWTH_RENT_RULES_ACTIVE

- **Parameter:** ACCOUNT_GROWTH_RENT_RULES_ACTIVE
- **Meaning:** The measured size, growth, resize, rent, and closure criteria for selected layouts/environment.
- **Current authority:** Official sources make rent environment/data-length dependent; BumpBox layouts are undefined.
- **Blocking decision or phase:** AIP-4 / AIP-6
- **Why no default is selected:** A default would invent account layouts, sizes, rent values, recipients, and closure behavior.
- **Affected scenario IDs:** COR-QS-007; COR-QS-010; PERF-QS-005
- **Required future evidence:** AIP-4 layout/rent/closure decisions and AIP-6 environment measurements.
- **Review trigger:** After AIP-4 account layouts are accepted and whenever environment economics change.
- **Current status:** unresolved

#### BLOCKHASH_VALIDITY_POLICY

- **Parameter:** BLOCKHASH_VALIDITY_POLICY
- **Meaning:** The current validity evidence and UX/retry treatment for transaction blockhash expiry.
- **Current authority:** Official RPC sources expose validity state without authorizing a fixed duration or retry policy.
- **Blocking decision or phase:** AIP-6
- **Why no default is selected:** A duration or retry default would be environment-sensitive and would choose implementation behavior.
- **Affected scenario IDs:** REL-QS-002; USE-QS-008; PERF-QS-006
- **Required future evidence:** Current official RPC evidence plus AIP-6 expiry, ambiguous-submission, fee, and retry tests.
- **Review trigger:** At AIP-6 transaction-flow design and whenever RPC/runtime semantics change.
- **Current status:** unresolved

#### PER_AGREEMENT_CONTENTION_TARGET

- **Parameter:** PER_AGREEMENT_CONTENTION_TARGET
- **Meaning:** The owner-approved contention and isolation target for ordinary agreement writes.
- **Current authority:** Architecture inference favors isolation; no account model or workload exists.
- **Blocking decision or phase:** AIP-6
- **Why no default is selected:** A throughput or contention number would precede account design and representative measurement.
- **Affected scenario IDs:** PERF-QS-004
- **Required future evidence:** AIP-4 access map and AIP-6 concurrent workload/lock measurements with owner disposition.
- **Review trigger:** After AIP-4 account design and representative AIP-6 measurement.
- **Current status:** unresolved

#### RPC_INDEX_RPO_RTO

- **Parameter:** RPC_INDEX_RPO_RTO
- **Meaning:** Recovery-point and recovery-time criteria for RPC observation, indexing, and rebuild.
- **Current authority:** Proposed reliability/operability requirements demand visible degradation and rebuildability only.
- **Blocking decision or phase:** AIP-7
- **Why no default is selected:** No provider, indexer, storage, operating environment, workload, or owner SLO exists.
- **Affected scenario IDs:** SEC-QS-009; REL-QS-002; REL-QS-004; REL-QS-008; OPS-QS-003; USE-QS-008
- **Required future evidence:** AIP-6 baseline measurements, AIP-7 drills, operational risk assessment, and owner-approved targets.
- **Review trigger:** Before devnet readiness or operational acceptance.
- **Current status:** unresolved

#### SECURITY_ASSURANCE_SCOPE

- **Parameter:** SECURITY_ASSURANCE_SCOPE
- **Meaning:** The independent security-review scope, evidence, exclusions, severity handling, and acceptance authority.
- **Current authority:** Current assurance is prototype-only and security unreviewed.
- **Blocking decision or phase:** External review / AIP-7
- **Why no default is selected:** A self-selected scope would not provide independent assurance and implementation does not exist.
- **Affected scenario IDs:** SEC-QS-001 through SEC-QS-012; PRIV-QS-001 through PRIV-QS-009; GOV-QS-005; GOV-QS-006
- **Required future evidence:** Implemented-system scope, threat model, independent report, remediation evidence, and owner disposition.
- **Review trigger:** After relevant implementation and before any production gate.
- **Current status:** unresolved

#### PRODUCTION_SLO

- **Parameter:** PRODUCTION_SLO
- **Meaning:** Production availability, recovery, performance, support, and monitoring objectives.
- **Current authority:** No production system or production authority exists.
- **Blocking decision or phase:** Production governance
- **Why no default is selected:** Any value would be a fabricated SLO without workload, operations, legal/security review, or owner approval.
- **Affected scenario IDs:** REL-QS-001 through REL-QS-010; OPS-QS-001 through OPS-QS-006; GOV-QS-005; GOV-QS-006; PERF-QS-001 through PERF-QS-006
- **Required future evidence:** Production architecture, measured baselines, external assurance, operational drills, and explicit owner approval.
- **Review trigger:** Only during production governance after prior gates are complete.
- **Current status:** production_only / threshold_pending

### Threshold discipline

AIP-2 uses exact zero or 100% thresholds only for architecture-exact exclusions
or completeness: zero blank/invalid authority cells; zero prohibited public
fields; zero administrator withdrawal/redirection, submitter release/redirection,
resolver arbitrary amount/destination, or operational financial powers; and
100% classification of protected actions, lifecycle authority assignment,
critical/high scenario coverage, and later-owner assignment.

Challenge/resolver durations, transaction/confirmation/indexing latency, RPO,
RTO, throughput, compute/account/payload limits, queue/retry intervals,
availability, comprehension percentages, and production SLOs MUST use the
parameters above. An inferred or measured value becomes normative only through
its named owner and evidence.

### Fitness-function status

The following records specify future checks. They do not implement a script or
establish that any assertion has passed. Even an
`executable_now_read_only` function remains `not_executed` as normative
verification evidence in this specification.

### FIT-001 — Authorized path set

- **Fitness-function ID:** FIT-001
- **Name:** Authorized path set
- **Purpose:** Prevent out-of-scope repository mutation.
- **Linked scenario IDs:** GOV-QS-001; GOV-QS-007
- **Linked source requirements or architecture IDs:** AGENTS.md; active bounded work order
- **Verification horizon:** architecture_static
- **Execution type:** repository_static
- **Automated or manual:** automated
- **Inputs:** Authorized path manifest and Git changed-path set.
- **Assertion:** Zero unauthorized path changes.
- **Pass criterion:** Changed-path set equals the exact authorized set; extra and missing paths both equal zero.
- **Failure output:** Unexpected, missing, deleted, or status-mismatched paths.
- **Evidence artifact:** Read-only Git name-status output and reviewed path comparison.
- **False-positive or false-negative limitation:** Cannot prove semantic correctness within an authorized path.
- **Blocking decisions:** not_applicable — repository paths are inspectable without later decisions.
- **Later owning phase:** Documentation governance
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-002 — Repository text format

- **Fitness-function ID:** FIT-002
- **Name:** Repository text format
- **Purpose:** Keep repository text deterministic and reviewable.
- **Linked scenario IDs:** GOV-QS-007
- **Linked source requirements or architecture IDs:** .editorconfig; .gitattributes; repository governance
- **Verification horizon:** architecture_static
- **Execution type:** repository_static
- **Automated or manual:** automated
- **Inputs:** Every repository text file and changed-blob bytes.
- **Assertion:** UTF-8, LF, exactly one final newline, no BOM, and no trailing whitespace.
- **Pass criterion:** All inspected text files satisfy every format rule; violations equal zero.
- **Failure output:** Path, byte offset/line, and violated format rule.
- **Evidence artifact:** Encoding, newline, BOM, EOF, and whitespace scan output.
- **False-positive or false-negative limitation:** Valid formatting does not validate content or Markdown semantics.
- **Blocking decisions:** not_applicable — repository bytes are inspectable now.
- **Later owning phase:** Documentation governance
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-003 — Internal link and anchor resolution

- **Fitness-function ID:** FIT-003
- **Name:** Internal link and anchor resolution
- **Purpose:** Prevent broken documentation navigation.
- **Linked scenario IDs:** COMP-QS-002; COMP-QS-003
- **Linked source requirements or architecture IDs:** Repository Markdown and documentation governance
- **Verification horizon:** architecture_static
- **Execution type:** architecture_lint
- **Automated or manual:** automated
- **Inputs:** Markdown links, relative targets, headings, and generated anchor rules.
- **Assertion:** All internal links and checked anchors resolve.
- **Pass criterion:** Broken file targets and checked-anchor misses both equal zero.
- **Failure output:** Source path/line, target, normalized anchor, and failure reason.
- **Evidence artifact:** Link and anchor resolution report.
- **False-positive or false-negative limitation:** Renderer-specific anchor normalization can differ; external URL availability is not proven.
- **Blocking decisions:** not_applicable — repository links are statically inspectable.
- **Later owning phase:** Documentation governance
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-004 — Stable-ID namespace integrity

- **Fitness-function ID:** FIT-004
- **Name:** Stable-ID namespace integrity
- **Purpose:** Keep traceability identifiers collision-free and historically stable.
- **Linked scenario IDs:** COR-QS-001; GOV-QS-001
- **Linked source requirements or architecture IDs:** All stable-ID inventories; scenario namespace correction
- **Verification horizon:** architecture_static
- **Execution type:** architecture_lint
- **Automated or manual:** automated
- **Inputs:** Defined stable-ID families and required ranges.
- **Assertion:** Stable IDs are unique, continuous, and namespace-safe.
- **Pass criterion:** Duplicates, gaps, unexpected IDs, and concern/scenario collisions all equal zero.
- **Failure output:** Family, expected range, duplicate/gap/extra ID, and locations.
- **Evidence artifact:** Stable-ID inventory and range report.
- **False-positive or false-negative limitation:** Continuity does not prove records are correct or complete in meaning.
- **Blocking decisions:** not_applicable — current IDs are inspectable.
- **Later owning phase:** Architecture governance
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-005 — Stable-ID cross-reference resolution

- **Fitness-function ID:** FIT-005
- **Name:** Stable-ID cross-reference resolution
- **Purpose:** Prevent dangling or mistyped architecture traceability.
- **Linked scenario IDs:** COR-QS-001; COR-QS-004
- **Linked source requirements or architecture IDs:** All architecture stable-ID definitions and references
- **Verification horizon:** architecture_static
- **Execution type:** traceability_check
- **Automated or manual:** automated
- **Inputs:** Stable-ID definition set and all textual references/ranges.
- **Assertion:** Every stable-ID cross-reference resolves.
- **Pass criterion:** Unresolved exact IDs and invalid ranges equal zero.
- **Failure output:** Referencing path/record, token/range, and missing definition.
- **Evidence artifact:** Definition/reference graph report.
- **False-positive or false-negative limitation:** A resolved reference may still be semantically irrelevant.
- **Blocking decisions:** not_applicable — definitions and references are inspectable.
- **Later owning phase:** Architecture governance
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-006 — One authority per material fact

- **Fitness-function ID:** FIT-006
- **Name:** One authority per material fact
- **Purpose:** Protect single-source authority at every lifecycle point.
- **Linked scenario IDs:** COR-QS-001
- **Linked source requirements or architecture IDs:** FACT-001 through FACT-038; RESP-001 through RESP-018
- **Verification horizon:** architecture_static
- **Execution type:** architecture_lint
- **Automated or manual:** automated
- **Inputs:** Material-fact and responsibility records, lifecycle points, and authority fields.
- **Assertion:** Every material fact/lifecycle point has one authority.
- **Pass criterion:** 100% of named lifecycle points have exactly one nonblank authority.
- **Failure output:** Fact/responsibility, lifecycle point, and missing or competing authority.
- **Evidence artifact:** Authority-completeness matrix.
- **False-positive or false-negative limitation:** Static assignment does not prove later enforcement or source correctness.
- **Blocking decisions:** AIP-2C acceptance remains pending but static completeness is inspectable.
- **Later owning phase:** AIP-2C
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-007 — Authority-matrix cell completeness

- **Fitness-function ID:** FIT-007
- **Name:** Authority-matrix cell completeness
- **Purpose:** Ensure every role/action combination is classified.
- **Linked scenario IDs:** SEC-QS-001 through SEC-QS-005
- **Linked source requirements or architecture IDs:** ROLE-001 through ROLE-024; ACTION-001 through ACTION-040; proposed authority matrix
- **Verification horizon:** architecture_static
- **Execution type:** architecture_lint
- **Automated or manual:** automated
- **Inputs:** The 40-by-24 authority matrix.
- **Assertion:** Authority matrix contains zero blank cells.
- **Pass criterion:** Exactly 960 cells exist and blank-cell count is zero.
- **Failure output:** Missing row/column coordinate or blank cell.
- **Evidence artifact:** Matrix dimension and blank-cell report.
- **False-positive or false-negative limitation:** A populated cell can still use wrong evidence or semantics.
- **Blocking decisions:** ADR-0007 / AIP-2C acceptance remains pending.
- **Later owning phase:** ADR-0007 / AIP-2C
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-008 — Authority-cell vocabulary

- **Fitness-function ID:** FIT-008
- **Name:** Authority-cell vocabulary
- **Purpose:** Prevent ambiguous permission states.
- **Linked scenario IDs:** SEC-QS-001 through SEC-QS-005
- **Linked source requirements or architecture IDs:** Proposed authority-matrix permission vocabulary
- **Verification horizon:** architecture_static
- **Execution type:** architecture_lint
- **Automated or manual:** automated
- **Inputs:** All 960 authority-matrix cells and allowed-value set.
- **Assertion:** Authority cells use only approved vocabulary.
- **Pass criterion:** Invalid or prose-valued cells equal zero; totals sum to 960.
- **Failure output:** Cell coordinate, observed value, and permitted values.
- **Evidence artifact:** Permission-value distribution and invalid-cell report.
- **False-positive or false-negative limitation:** Vocabulary validity does not establish evidence or enforcement.
- **Blocking decisions:** ADR-0007 / AIP-2C acceptance remains pending.
- **Later owning phase:** ADR-0007 / AIP-2C
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-009 — Allowed-cell accepted-evidence traceability

- **Fitness-function ID:** FIT-009
- **Name:** Allowed-cell accepted-evidence traceability
- **Purpose:** Prevent proposed or inferred authority from appearing accepted.
- **Linked scenario IDs:** SEC-QS-001 through SEC-QS-005
- **Linked source requirements or architecture IDs:** Accepted product requirements and all `allowed` authority cells
- **Verification horizon:** architecture_static
- **Execution type:** traceability_check
- **Automated or manual:** automated
- **Inputs:** Every `allowed` cell and its evidence citations.
- **Assertion:** Every `allowed` cell traces to accepted evidence.
- **Pass criterion:** All 12 `allowed` cells have direct accepted-requirement traceability; unsupported count is zero.
- **Failure output:** Role/action coordinate and missing or non-accepted evidence.
- **Evidence artifact:** Allowed-cell evidence table.
- **False-positive or false-negative limitation:** Accepted documentation does not prove instruction-level enforcement.
- **Blocking decisions:** ADR-0007 / AIP-2C acceptance remains pending.
- **Later owning phase:** ADR-0007 / AIP-2C
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-010 — Unresolved-cell later ownership

- **Fitness-function ID:** FIT-010
- **Name:** Unresolved-cell later ownership
- **Purpose:** Keep unresolved authority visible and assigned.
- **Linked scenario IDs:** SEC-QS-001 through SEC-QS-006; REL-QS-010
- **Linked source requirements or architecture IDs:** Proposed authority matrix and later-phase allocation
- **Verification horizon:** architecture_static
- **Execution type:** traceability_check
- **Automated or manual:** automated
- **Inputs:** Every unresolved authority cell and later-owner field.
- **Assertion:** Every unresolved authority cell names a later owner.
- **Pass criterion:** 100% of unresolved cells identify an ADR/phase/governance owner; blanks equal zero.
- **Failure output:** Cell coordinate, unresolved value, and missing/invalid owner.
- **Evidence artifact:** Unresolved-cell ownership report.
- **False-positive or false-negative limitation:** Named ownership does not ensure the decision will be timely or accepted.
- **Blocking decisions:** Later owner decisions remain unresolved by design.
- **Later owning phase:** Architecture governance
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-011 — Financial-discretion field completeness

- **Fitness-function ID:** FIT-011
- **Name:** Financial-discretion field completeness
- **Purpose:** Expose every chooser and discretion surface for value-affecting actions.
- **Linked scenario IDs:** COR-QS-007 through COR-QS-010
- **Linked source requirements or architecture IDs:** Financial-discretion catalogue; ACTION-001 through ACTION-040
- **Verification horizon:** architecture_static
- **Execution type:** architecture_lint
- **Automated or manual:** automated
- **Inputs:** Every action with non-none financial effect and its financial-discretion record.
- **Assertion:** Every financial action names eligibility, amount, destination, and discretion.
- **Pass criterion:** All 33 required records contain every chooser/discretion field and a later owner.
- **Failure output:** Action ID and missing, blank, or inconsistent field.
- **Evidence artifact:** Financial-discretion completeness report.
- **False-positive or false-negative limitation:** Complete design records do not prove accounting or handler behavior.
- **Blocking decisions:** AIP-2C acceptance remains pending.
- **Later owning phase:** AIP-2C
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-012 — Administrator financial negative authority

- **Fitness-function ID:** FIT-012
- **Name:** Administrator financial negative authority
- **Purpose:** Protect agreement principal and destinations from administrator discretion.
- **Linked scenario IDs:** SEC-QS-004
- **Linked source requirements or architecture IDs:** PRD-013; ROLE-005; negative-authority catalogue
- **Verification horizon:** architecture_static
- **Execution type:** architecture_lint
- **Automated or manual:** automated
- **Inputs:** Administrator row, financial actions, negative-authority records, and evidence.
- **Assertion:** Administrator has zero principal-withdrawal or redirection authority.
- **Pass criterion:** Administrator withdrawal, payout redirection, and refund redirection allowed-cell counts are zero.
- **Failure output:** Action/cell or prose statement granting prohibited administrator power.
- **Evidence artifact:** Administrator negative-authority report.
- **False-positive or false-negative limitation:** Static prohibition does not prove program or upgrade enforcement.
- **Blocking decisions:** ADR-0007 remains proposed; enforcement waits for AIP-3/AIP-4.
- **Later owning phase:** ADR-0007
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-013 — Claim-submitter financial negative authority

- **Fitness-function ID:** FIT-013
- **Name:** Claim-submitter financial negative authority
- **Purpose:** Keep submitter authority proposal/cancellation-only.
- **Linked scenario IDs:** SEC-QS-002
- **Linked source requirements or architecture IDs:** PRD-023; PI-009; ROLE-003; negative-authority catalogue
- **Verification horizon:** architecture_static
- **Execution type:** architecture_lint
- **Automated or manual:** automated
- **Inputs:** Claim-submitter row, protected actions, prohibitions, and evidence.
- **Assertion:** Claim submitter has zero release or redirection authority.
- **Pass criterion:** Submitter approve/reject/challenge/resolve/release/redirect/administer allowed-cell counts are zero.
- **Failure output:** Action/cell or statement granting a prohibited submitter capability.
- **Evidence artifact:** Submitter negative-authority report.
- **False-positive or false-negative limitation:** Static prohibition does not prove later signer/state guards.
- **Blocking decisions:** ADR-0007 remains proposed; enforcement waits for AIP-3.
- **Later owning phase:** ADR-0007
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-014 — Resolver discretion negative authority

- **Fitness-function ID:** FIT-014
- **Name:** Resolver discretion negative authority
- **Purpose:** Keep resolver power linked-claim-bounded.
- **Linked scenario IDs:** SEC-QS-003
- **Linked source requirements or architecture IDs:** PRD-011; PRD-014; ROLE-004; negative-authority catalogue
- **Verification horizon:** architecture_static
- **Execution type:** architecture_lint
- **Automated or manual:** automated
- **Inputs:** Resolver permissions, financial-discretion records, and negative authorities.
- **Assertion:** Resolver has zero arbitrary amount or destination authority.
- **Pass criterion:** Resolver arbitrary party/amount/mint/price/unit/destination discretion grants equal zero.
- **Failure output:** Action/cell or record granting arbitrary resolver selection.
- **Evidence artifact:** Resolver negative-authority report.
- **False-positive or false-negative limitation:** Cannot prove controller independence, neutrality, or later binary enforcement.
- **Blocking decisions:** ADR-0007 and AIP-3 remain pending.
- **Later owning phase:** ADR-0007
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-015 — Operational-system financial non-authority

- **Fitness-function ID:** FIT-015
- **Name:** Operational-system financial non-authority
- **Purpose:** Prevent observers and supporting systems from becoming settlement authorities.
- **Linked scenario IDs:** SEC-QS-009; COR-QS-002
- **Linked source requirements or architecture IDs:** PI-006; PI-007; ROLE-012 through ROLE-018; ROLE-022; ROLE-023
- **Verification horizon:** architecture_static
- **Execution type:** architecture_lint
- **Automated or manual:** automated
- **Inputs:** Operational/source roles, financial actions, permission matrix, and source-of-truth assignments.
- **Assertion:** Operational systems have zero financial authority.
- **Pass criterion:** Frontend, RPC, indexer, reconciler, adapter, source, evidence, and read-model financial allowed cells equal zero.
- **Failure output:** Role/action coordinate or authority assignment granting financial control.
- **Evidence artifact:** Operational negative-authority report.
- **False-positive or false-negative limitation:** Systems without authority can still mislead, censor, leak, or cause denial.
- **Blocking decisions:** ADR-0006 remains proposed but static non-authority is inspectable.
- **Later owning phase:** ADR-0006
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-016 — Critical/high scenario coverage

- **Fitness-function ID:** FIT-016
- **Name:** Critical/high scenario coverage
- **Purpose:** Ensure material asset and abuse risks have measurable proposed treatment.
- **Linked scenario IDs:** All SEC, PRIV, COR, and REL scenarios
- **Linked source requirements or architecture IDs:** ASSET-001 through ASSET-028; ABUSE-001 through ABUSE-028
- **Verification horizon:** architecture_static
- **Execution type:** traceability_check
- **Automated or manual:** automated
- **Inputs:** Critical/high asset and abuse inventories plus source-coverage matrix.
- **Assertion:** Every critical/high asset and abuse case has scenario coverage.
- **Pass criterion:** Coverage is 100%; critical/high `gap` count is zero.
- **Failure output:** Unmapped asset/abuse ID, criticality/severity, and missing scenario.
- **Evidence artifact:** Source-coverage matrix and gap report.
- **False-positive or false-negative limitation:** Traceability coverage does not demonstrate control effectiveness.
- **Blocking decisions:** not_applicable — proposed coverage can be statically inspected.
- **Later owning phase:** AIP-2B.4
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-017 — Trust-boundary treatment completeness

- **Fitness-function ID:** FIT-017
- **Name:** Trust-boundary treatment completeness
- **Purpose:** Ensure every crossing has explicit security and recovery treatment.
- **Linked scenario IDs:** SEC, PRIV, REL, and OPS scenarios
- **Linked source requirements or architecture IDs:** TB-001 through TB-020
- **Verification horizon:** architecture_static
- **Execution type:** architecture_lint
- **Automated or manual:** automated
- **Inputs:** All trust-boundary records and required field schema.
- **Assertion:** Every trust boundary has authentication, authorization, failure, and residual-risk treatment.
- **Pass criterion:** 100% of TB-001 through TB-020 contain every required nonblank field.
- **Failure output:** Boundary ID and missing/blank/invalid treatment field.
- **Evidence artifact:** Trust-boundary completeness report.
- **False-positive or false-negative limitation:** Documented controls may be incorrect or ineffective when implemented.
- **Blocking decisions:** AIP-2C acceptance remains pending.
- **Later owning phase:** AIP-2C
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-018 — Prohibited and secret data exclusion coverage

- **Fitness-function ID:** FIT-018
- **Name:** Prohibited and secret data exclusion coverage
- **Purpose:** Keep private/secret material out of public or repository artifacts.
- **Linked scenario IDs:** PRIV-QS-001 through PRIV-QS-003; PRIV-QS-009; SEC-QS-012
- **Linked source requirements or architecture IDs:** DATA-001 through DATA-049; AGENTS.md; SECURITY.md
- **Verification horizon:** architecture_static
- **Execution type:** architecture_lint
- **Automated or manual:** automated
- **Inputs:** Data-classification inventory, public fields, logging/fixture rules, and repository bytes.
- **Assertion:** Every prohibited or secret data item has an exclusion rule.
- **Pass criterion:** 100% prohibited/secret categories have an exclusion; unauthorized occurrences equal zero.
- **Failure output:** Data ID/category or repository path without exclusion/with prohibited occurrence.
- **Evidence artifact:** Data-exclusion traceability and repository scan report.
- **False-positive or false-negative limitation:** Static patterns can miss encoded, semantic, or future runtime leakage.
- **Blocking decisions:** AIP-2C acceptance remains pending; later enforcement waits for AIP-5/AIP-6.
- **Later owning phase:** AIP-2C
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-019 — Public-chain linkability disclosure

- **Fitness-function ID:** FIT-019
- **Name:** Public-chain linkability disclosure
- **Purpose:** Prevent misleading privacy expectations.
- **Linked scenario IDs:** PRIV-QS-006; PRIV-QS-007
- **Linked source requirements or architecture IDs:** Public DATA records; proposed privacy/trust specifications
- **Verification horizon:** architecture_static
- **Execution type:** repository_static
- **Automated or manual:** automated
- **Inputs:** Normative/public-facing repository statements and public data classifications.
- **Assertion:** Public-chain linkability is explicit.
- **Pass criterion:** Every relevant specification discloses address/amount/timing/relationship correlation; contradictory claims equal zero.
- **Failure output:** Missing disclosure or conflicting anonymity/unlinkability claim.
- **Evidence artifact:** Privacy-language scan and manual review notes.
- **False-positive or false-negative limitation:** Text matching cannot prove user comprehension or cover future UI copy.
- **Blocking decisions:** not_applicable — current documentation is inspectable.
- **Later owning phase:** Privacy architecture
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-020 — Commitment non-confidentiality language

- **Fitness-function ID:** FIT-020
- **Name:** Commitment non-confidentiality language
- **Purpose:** Prevent cryptographic overclaiming.
- **Linked scenario IDs:** PRIV-QS-004
- **Linked source requirements or architecture IDs:** PI-005; commitment DATA records; proposed trust model
- **Verification horizon:** architecture_static
- **Execution type:** repository_static
- **Automated or manual:** automated
- **Inputs:** Every repository statement about commitments.
- **Assertion:** Commitments are never described as confidentiality.
- **Pass criterion:** Affirmative confidentiality/anonymity/encryption/erasure claims for commitments equal zero; limitations are present.
- **Failure output:** Path/line and misleading or missing limitation.
- **Evidence artifact:** Commitment-language scan and reviewed context.
- **False-positive or false-negative limitation:** Static language cannot validate future encoding or entropy.
- **Blocking decisions:** not_applicable — current wording is inspectable.
- **Later owning phase:** Privacy architecture
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-021 — LuKul MVP dependency exclusion

- **Fitness-function ID:** FIT-021
- **Name:** LuKul MVP dependency exclusion
- **Purpose:** Preserve private-source independence and the explicit integration boundary.
- **Linked scenario IDs:** BUS-QS-001; PRIV-QS-001
- **Linked source requirements or architecture IDs:** PRD-002; PRD-022; PI-004; PI-010; AGENTS.md
- **Verification horizon:** architecture_static
- **Execution type:** repository_static
- **Automated or manual:** automated
- **Inputs:** Repository dependency statements, diagrams, paths, and authorized artifacts.
- **Assertion:** LuKul remains outside the MVP dependency graph.
- **Pass criterion:** Required LuKul runtime/build/data dependencies and LuKul-access artifacts both equal zero.
- **Failure output:** Path, link, diagram edge, or statement creating a current LuKul dependency.
- **Evidence artifact:** Repository dependency/path scan and architecture review.
- **False-positive or false-negative limitation:** Cannot inspect or prove behavior of external private systems, which remain inaccessible.
- **Blocking decisions:** not_applicable — the accepted isolation rule is inspectable.
- **Later owning phase:** Accepted owner boundary
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-022 — Later-phase mechanism non-selection

- **Fitness-function ID:** FIT-022
- **Name:** Later-phase mechanism non-selection
- **Purpose:** Prevent AIP-2 quality drafting from silently deciding later architecture.
- **Linked scenario IDs:** All categories
- **Linked source requirements or architecture IDs:** AGENTS.md; phase allocations; proposed structural specifications
- **Verification horizon:** architecture_static
- **Execution type:** manual_architecture_review
- **Automated or manual:** manual
- **Inputs:** All AIP-2 artifacts, normative statements, parameters, and later-phase allocation.
- **Assertion:** No later-phase mechanism is silently selected.
- **Pass criterion:** Every later mechanism is absent or explicitly deferred/parameterized to its authorized owner.
- **Failure output:** Path/section, selected mechanism, authoritative owner, and leakage classification.
- **Evidence artifact:** Manual later-phase deferral audit.
- **False-positive or false-negative limitation:** Subtle implied design choices may escape review; reviewer judgment is required.
- **Blocking decisions:** not_applicable — current prose can be reviewed now.
- **Later owning phase:** AIP-2C
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-023 — Scenario verification-status guard

- **Fitness-function ID:** FIT-023
- **Name:** Scenario verification-status guard
- **Purpose:** Prevent proposed requirements from becoming false assurance.
- **Linked scenario IDs:** GOV-QS-001 through GOV-QS-003
- **Linked source requirements or architecture IDs:** Scenario status and verification model; AIP-2B.4B work order
- **Verification horizon:** architecture_static
- **Execution type:** architecture_lint
- **Automated or manual:** automated
- **Inputs:** All scenario records and normative status/claim text.
- **Assertion:** No scenario is marked verified, passing, satisfied, or implemented.
- **Pass criterion:** All 81 scenarios are proposed/not_executed and affirmative achieved-status claims equal zero.
- **Failure output:** Scenario/path, prohibited status or claim, and observed context.
- **Evidence artifact:** Scenario-status and public-claim scan.
- **False-positive or false-negative limitation:** Cannot prevent future readers from misinterpreting an explicitly proposed requirement.
- **Blocking decisions:** not_applicable — current scenario status is inspectable.
- **Later owning phase:** AIP-2B.4
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-024 — Proposed-ADR owner-record guard

- **Fitness-function ID:** FIT-024
- **Name:** Proposed-ADR owner-record guard
- **Purpose:** Preserve owner authority over architecture decisions.
- **Linked scenario IDs:** GOV-QS-001
- **Linked source requirements or architecture IDs:** ADR governance; decision register; owner records
- **Verification horizon:** architecture_static
- **Execution type:** traceability_check
- **Automated or manual:** automated
- **Inputs:** All ADR metadata, status changes, gates, and owner-decision records.
- **Assertion:** No proposed ADR is accepted without an owner record.
- **Pass criterion:** Every accepted-status transition has explicit owner evidence; unauthorized transitions equal zero.
- **Failure output:** ADR ID, status, missing owner record/gate, and changed path.
- **Evidence artifact:** ADR/status/owner-record traceability report.
- **False-positive or false-negative limitation:** Cannot assess whether an authorized owner decision is substantively wise.
- **Blocking decisions:** not_applicable — current governance evidence is inspectable.
- **Later owning phase:** ADR governance
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-025 — Implementation authorization guard

- **Fitness-function ID:** FIT-025
- **Name:** Implementation authorization guard
- **Purpose:** Keep documentation authority distinct from implementation authority.
- **Linked scenario IDs:** GOV-QS-003; GOV-QS-006
- **Linked source requirements or architecture IDs:** AGENTS.md; AIP-2 entry gate; architecture status contracts
- **Verification horizon:** architecture_static
- **Execution type:** repository_static
- **Automated or manual:** automated
- **Inputs:** Repository artifacts, phase statements, gates, and implementation-authority fields.
- **Assertion:** Program implementation remains unauthorized.
- **Pass criterion:** Implementation authority remains None/unauthorized and implementation artifacts/actions equal zero.
- **Failure output:** Path, artifact, statement, or gate that grants/embodies implementation authority.
- **Evidence artifact:** Repository artifact and phase-status report.
- **False-positive or false-negative limitation:** Cannot observe work performed outside the repository and authorized systems.
- **Blocking decisions:** not_applicable — current repository state is inspectable.
- **Later owning phase:** Project owner
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-026 — Scenario record schema completeness

- **Fitness-function ID:** FIT-026
- **Name:** Scenario record schema completeness
- **Purpose:** Make every scenario deterministic and reviewable.
- **Linked scenario IDs:** All 81 scenarios
- **Linked source requirements or architecture IDs:** Scenario record schema and fixed catalogue
- **Verification horizon:** architecture_static
- **Execution type:** architecture_lint
- **Automated or manual:** automated
- **Inputs:** All scenario headings, ordered fields, status values, and vocabularies.
- **Assertion:** Every scenario contains every required field and permitted status.
- **Pass criterion:** Exactly 81 records each contain exactly 31 ordered nonblank fields and valid enumerated values.
- **Failure output:** Scenario ID, missing/extra/out-of-order/blank field, or invalid value.
- **Evidence artifact:** Scenario schema validation report.
- **False-positive or false-negative limitation:** Syntactic completeness does not prove traceability relevance or requirement quality.
- **Blocking decisions:** not_applicable — scenario records are inspectable.
- **Later owning phase:** AIP-2B.4
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-027 — Scenario traceability completeness

- **Fitness-function ID:** FIT-027
- **Name:** Scenario traceability completeness
- **Purpose:** Prevent useful-sounding scenarios without authority or verification ownership.
- **Linked scenario IDs:** All 81 scenarios
- **Linked source requirements or architecture IDs:** Traceability model; all accepted/proposed AIP-2 inputs
- **Verification horizon:** architecture_static
- **Execution type:** traceability_check
- **Automated or manual:** automated
- **Inputs:** All scenario records and the 81-row primary traceability matrix.
- **Assertion:** Every scenario has complete source, stakeholder, and verification traceability.
- **Pass criterion:** Each scenario maps to a source, stakeholder/owner, one or more FIT records, and a later verification owner.
- **Failure output:** Scenario ID and missing or unresolved traceability dimension.
- **Evidence artifact:** Scenario traceability completeness report.
- **False-positive or false-negative limitation:** Direct links do not prove the scenario covers every material nuance of a source.
- **Blocking decisions:** not_applicable — proposed traceability is inspectable.
- **Later owning phase:** AIP-2B.4
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-028 — Finality and observation vocabulary consistency

- **Fitness-function ID:** FIT-028
- **Name:** Finality and observation vocabulary consistency
- **Purpose:** Prevent user-visible and durable effects from collapsing distinct states.
- **Linked scenario IDs:** COR-QS-003; COR-QS-004; USE-QS-001; USE-QS-008
- **Linked source requirements or architecture IDs:** PRD-018; PRD-034; PRD-038; proposed source-of-truth matrix
- **Verification horizon:** architecture_static
- **Execution type:** architecture_lint
- **Automated or manual:** automated
- **Inputs:** All normative uses of intent/submitted/processed/confirmed/finalized/indexed/reconciled/unknown.
- **Assertion:** Finality and observation vocabulary is consistent.
- **Pass criterion:** Definitions and uses preserve every required distinction; conflicting aliases equal zero.
- **Failure output:** Path/line, term, conflicting meaning, and authoritative definition.
- **Evidence artifact:** Terminology occurrence and consistency report.
- **False-positive or false-negative limitation:** Static wording does not prove runtime mappings or user comprehension.
- **Blocking decisions:** ADR-0016 remains unresolved for detailed implementation semantics.
- **Later owning phase:** ADR-0016
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-029 — Numeric-target authority and parameterization

- **Fitness-function ID:** FIT-029
- **Name:** Numeric-target authority and parameterization
- **Purpose:** Prevent invented thresholds and stale platform values.
- **Linked scenario IDs:** USE, PERF, and REL scenarios
- **Linked source requirements or architecture IDs:** Response-measure rules; parameter records; AIP-2B.4A source registry
- **Verification horizon:** architecture_static
- **Execution type:** architecture_lint
- **Automated or manual:** automated
- **Inputs:** All normative numeric/percentage/duration/capacity targets and parameter references.
- **Assertion:** Numeric targets are accepted, current-source-derived, or parameterized with an owner.
- **Pass criterion:** Unsupported normative numeric targets equal zero; each unresolved target names a parameter and owner.
- **Failure output:** Path/scenario, value, missing authority/source/parameter, and required owner.
- **Evidence artifact:** Numeric-target and parameter traceability report.
- **False-positive or false-negative limitation:** Cannot establish whether a future owner-selected threshold is sufficient.
- **Blocking decisions:** Named parameters remain unresolved by design.
- **Later owning phase:** Architecture governance
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-030 — AIP-2 completion and gate-packet completeness

- **Fitness-function ID:** FIT-030
- **Name:** AIP-2 completion and gate-packet completeness
- **Purpose:** Make the AIP-2C acceptance decision deterministic without answering it.
- **Linked scenario IDs:** GOV-QS-001 through GOV-QS-006
- **Linked source requirements or architecture IDs:** Nine AIP-2 artifacts; ADR gates; proposed package gates
- **Verification horizon:** architecture_static
- **Execution type:** manual_architecture_review
- **Automated or manual:** manual
- **Inputs:** Nine-row completion matrix, seventeen closure conditions, five gate syntaxes, risks, and deferrals.
- **Assertion:** AIP-2 completion matrix and unanswered gate packet are complete.
- **Pass criterion:** All nine artifacts, seventeen conditions, and five unanswered gates are present with explicit blocking status.
- **Failure output:** Missing artifact/condition/gate, answered gate, or ambiguous authorization boundary.
- **Evidence artifact:** AIP-2C readiness review checklist.
- **False-positive or false-negative limitation:** Completeness does not substitute for the owner's substantive dispositions.
- **Blocking decisions:** AIP-2C has not begun and every gate remains unanswered.
- **Later owning phase:** AIP-2C
- **Current executability:** executable_now_read_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-031 — State reachability and authorization properties

- **Fitness-function ID:** FIT-031
- **Name:** State reachability and authorization properties
- **Purpose:** Verify later state transitions, negative authority, liveness, and permissionless eligibility.
- **Linked scenario IDs:** SEC-QS-001 through SEC-QS-005; REL-QS-010
- **Linked source requirements or architecture IDs:** Proposed authority matrix; future AIP-3 state/instruction specifications
- **Verification horizon:** aip3_model
- **Execution type:** model_check
- **Automated or manual:** automated
- **Inputs:** Accepted AIP-3 states, transitions, signers/accounts, deadlines, authorization, and terminality model.
- **Assertion:** State-model reachability and authorization properties hold.
- **Pass criterion:** All required transitions are covered; forbidden authority/reachability counterexamples and unbounded funded states equal zero.
- **Failure output:** Minimal counterexample path, violated role/property, and affected funded state.
- **Evidence artifact:** AIP-3 model-check report and transition/authorization coverage.
- **False-positive or false-negative limitation:** A model can omit implementation behaviors or platform mechanics.
- **Blocking decisions:** ADR-0007; ADR-0010; AIP-2C authorization; AIP-3 design decisions.
- **Later owning phase:** AIP-3
- **Current executability:** blocked_by_decision
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-032 — Financial property verification

- **Fitness-function ID:** FIT-032
- **Name:** Financial property verification
- **Purpose:** Verify conservation, destination binding, liability/surplus, and single release.
- **Linked scenario IDs:** COR-QS-007 through COR-QS-010
- **Linked source requirements or architecture IDs:** PI-001; PI-002; PI-008; PI-012; future AIP-4 accounting specification
- **Verification horizon:** aip4_accounting
- **Execution type:** property_test
- **Automated or manual:** automated
- **Inputs:** Accepted AIP-3 transition model and AIP-4 account, custody, liability, surplus, rent, and closure rules.
- **Assertion:** Financial conservation, destination binding, surplus, and double-release properties hold.
- **Pass criterion:** All generated/reachable financial paths satisfy accepted equations and negative-authority properties.
- **Failure output:** Counterexample inputs/state path, pre/post balances/liabilities, and violated property.
- **Evidence artifact:** AIP-4 property-test corpus and coverage/counterexample report.
- **False-positive or false-negative limitation:** Generators and models may omit platform or adversarial cases.
- **Blocking decisions:** AIP-3 state model; AIP-4 accounting/governance decisions; BOUNDED_EXIT_PROOF_CRITERIA.
- **Later owning phase:** AIP-4
- **Current executability:** blocked_by_decision
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-033 — Adapter contract and privacy-negative verification

- **Fitness-function ID:** FIT-033
- **Name:** Adapter contract and privacy-negative verification
- **Purpose:** Verify sanitized ingress, prohibited fields, identity, revision, and idempotency.
- **Linked scenario IDs:** PRIV-QS-001 through PRIV-QS-003; PRIV-QS-009; REL-QS-007
- **Linked source requirements or architecture IDs:** PRD-003; PRD-004; PRD-021; PRD-022; future AIP-5 contracts
- **Verification horizon:** aip5_contract
- **Execution type:** integration_test
- **Automated or manual:** automated
- **Inputs:** Accepted adapter schema, authentication, identifiers, revisions, idempotency, logging, and synthetic fixtures.
- **Assertion:** Adapter prohibited-field, identity, revision, and idempotency verification passes its accepted contract.
- **Pass criterion:** Prohibited-field acceptance, raw/private identifier leakage, and duplicate authoritative effects equal zero.
- **Failure output:** Sanitized failing fixture, field/path, revision/order, and observed unauthorized effect.
- **Evidence artifact:** AIP-5 negative-test and conformance report using synthetic data.
- **False-positive or false-negative limitation:** Schema tests may miss semantic leakage or compromised source truth.
- **Blocking decisions:** AIP-5 source/adapter/privacy decisions.
- **Later owning phase:** AIP-5
- **Current executability:** blocked_by_decision
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-034 — Commitment and nonce lifecycle verification

- **Fitness-function ID:** FIT-034
- **Name:** Commitment and nonce lifecycle verification
- **Purpose:** Verify later commitment determinism, domain separation, and nonce handling without privacy overclaim.
- **Linked scenario IDs:** PRIV-QS-004; PRIV-QS-005
- **Linked source requirements or architecture IDs:** PI-005; future AIP-5 commitment and nonce specification
- **Verification horizon:** aip5_contract
- **Execution type:** property_test
- **Automated or manual:** automated
- **Inputs:** Accepted commitment encoding/canonicalization/domain rules, nonce lifecycle, and synthetic golden vectors.
- **Assertion:** Commitment and nonce golden-vector and lifecycle properties hold.
- **Pass criterion:** Golden vectors match and accepted reuse/disclosure/loss properties produce no unhandled cases.
- **Failure output:** Vector/input mismatch, lifecycle counterexample, or violated privacy limitation.
- **Evidence artifact:** AIP-5 golden-vector corpus, property-test report, and privacy threat review.
- **False-positive or false-negative limitation:** Correct cryptography cannot provide confidentiality or prevent low-entropy guessing by itself.
- **Blocking decisions:** AIP-5 commitment/nonce decisions and external privacy review.
- **Later owning phase:** AIP-5
- **Current executability:** blocked_by_decision
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-035 — Transaction resource and compatibility measurements

- **Fitness-function ID:** FIT-035
- **Name:** Transaction resource and compatibility measurements
- **Purpose:** Establish environment-current transaction, account, compute, size, rent, and version fitness.
- **Linked scenario IDs:** PERF-QS-001 through PERF-QS-005; COMP-QS-002; COMP-QS-003; COMP-QS-007
- **Linked source requirements or architecture IDs:** EXT-SOL-001 through EXT-SOL-005; EXT-SOL-008; EXT-SOL-013; EXT-SOL-015; future AIP-6 implementation
- **Verification horizon:** aip6_integration
- **Execution type:** integration_test
- **Automated or manual:** automated
- **Inputs:** Selected environment, current official evidence, implemented instructions/accounts, clients/indexers, and boundary cases.
- **Assertion:** Transaction size, account count, compute, and version measurements meet owner-approved active criteria.
- **Pass criterion:** Every instruction/version case satisfies its parameterized active limits and fails closed when unsupported.
- **Failure output:** Instruction/version, measured resource, active criterion, environment, and incompatibility.
- **Evidence artifact:** AIP-6 resource measurement and compatibility report.
- **False-positive or false-negative limitation:** Measurements can become stale after runtime, feature, workload, or code changes.
- **Blocking decisions:** AIP-3/AIP-4 design; AIP-6 implementation; active-limit parameters.
- **Later owning phase:** AIP-6
- **Current executability:** blocked_by_decision
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-036 — Wallet preview and lifecycle UX verification

- **Fitness-function ID:** FIT-036
- **Name:** Wallet preview and lifecycle UX verification
- **Purpose:** Verify signing-origin, network, role, amount, destination, and status presentation.
- **Linked scenario IDs:** SEC-QS-007; SEC-QS-008; USE-QS-001 through USE-QS-008
- **Linked source requirements or architecture IDs:** PRD-030 through PRD-036; PRD-038; future AIP-6 UX/signing design
- **Verification horizon:** aip6_integration
- **Execution type:** end_to_end_test
- **Automated or manual:** automated
- **Inputs:** Implemented transaction builder, wallet interface, signing preview, status UI, and wrong-role/network fixtures.
- **Assertion:** Wallet preview, wrong-network, role, and lifecycle UX behave according to accepted requirements.
- **Pass criterion:** All machine-verifiable presentation/byte/status cases match; prohibited substitutions are rejected.
- **Failure output:** Fixture, expected bytes/presentation/status, actual result, and authority consequence.
- **Evidence artifact:** AIP-6 E2E traces, screenshots/structured captures, and transaction-byte comparison.
- **False-positive or false-negative limitation:** Automation cannot establish human comprehension or resist all malicious wallet behavior.
- **Blocking decisions:** AIP-3/AIP-4 semantics; AIP-6 implementation; ADR-0018.
- **Later owning phase:** AIP-6
- **Current executability:** blocked_by_decision
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-037 — Deployment provenance and generated-client drift

- **Fitness-function ID:** FIT-037
- **Name:** Deployment provenance and generated-client drift
- **Purpose:** Bind reviewed source/artifacts, generated interfaces, deployment, and observed program identity.
- **Linked scenario IDs:** SEC-QS-010; OPS-QS-001; OPS-QS-005; COMP-QS-003; COMP-QS-007
- **Linked source requirements or architecture IDs:** ASSET-026; ASSET-027; TB-017; future AIP-6/AIP-7 release governance
- **Verification horizon:** aip6_integration
- **Execution type:** integration_test
- **Automated or manual:** automated
- **Inputs:** Source revision, toolchain lock/evidence, generated artifacts, build output, approvals, deployment receipt, and observed identity.
- **Assertion:** Deployment artifact provenance and generated-client drift verification binds all reviewed artifacts.
- **Pass criterion:** All approved hashes/versions match; unexplained generated drift and deployment substitutions equal zero.
- **Failure output:** Artifact/revision mismatch, missing approval/provenance, or observed program identity difference.
- **Evidence artifact:** AIP-6 build/deployment provenance bundle and AIP-7 release record.
- **False-positive or false-negative limitation:** Reproducibility and hashes do not eliminate compiler, CI, credential, or human compromise.
- **Blocking decisions:** AIP-6 toolchain/workspace/deployment design and AIP-7 release authorization.
- **Later owning phase:** AIP-6 and AIP-7
- **Current executability:** blocked_by_decision
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-038 — Authority-loss and observation-recovery exercises

- **Fitness-function ID:** FIT-038
- **Name:** Authority-loss and observation-recovery exercises
- **Purpose:** Exercise outages, key loss, and derived-state rebuild without mutating settlement truth.
- **Linked scenario IDs:** REL-QS-002 through REL-QS-010; OPS-QS-002; OPS-QS-003
- **Linked source requirements or architecture IDs:** Proposed trust/lifecycle/reconciliation specifications; future AIP-7 operations
- **Verification horizon:** aip7_operational
- **Execution type:** operational_drill
- **Automated or manual:** manual
- **Inputs:** Implemented devnet systems, owner-approved runbooks, authority custody, monitoring, synthetic incidents, and recovery targets.
- **Assertion:** Authority-loss, RPC/indexer outage, and rebuild exercises preserve authority and produce required evidence.
- **Pass criterion:** Each approved drill detects the condition, follows authorized recovery, preserves financial truth, and records gaps.
- **Failure output:** Undetected condition, unauthorized mutation, unmet parameter, missing evidence, or unrecoverable state.
- **Evidence artifact:** AIP-7 drill logs, timelines, reconciliation results, owner observations, and remediation plan.
- **False-positive or false-negative limitation:** Exercises cover sampled scenarios and may not predict novel or production-scale failures.
- **Blocking decisions:** AIP-3 through AIP-6 designs/implementation, AIP-7 runbooks, and unresolved recovery parameters.
- **Later owning phase:** AIP-7
- **Current executability:** designed_not_implemented
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-039 — Signing and trust comprehension research

- **Fitness-function ID:** FIT-039
- **Name:** Signing and trust comprehension research
- **Purpose:** Measure human understanding without inventing a success percentage.
- **Linked scenario IDs:** USE-QS-001 through USE-QS-008; BUS-QS-004
- **Linked source requirements or architecture IDs:** Accepted UX requirements; proposed usability scenarios
- **Verification horizon:** user_research
- **Execution type:** user_research
- **Automated or manual:** manual
- **Inputs:** Testable AIP-6 UX, owner-approved protocol, participant criteria, tasks, interview guide, and ethics/privacy safeguards.
- **Assertion:** Signing, challenge, resolver, linkability, and wallet-friction research produces decision-ready comprehension evidence.
- **Pass criterion:** Research executes the approved protocol and supplies task-level findings for owner comparison to USER_COMPREHENSION_THRESHOLD.
- **Failure output:** Protocol deviation, missing population/task coverage, ambiguous evidence, or material misconception.
- **Evidence artifact:** Research plan, consent/privacy record, anonymized results, analysis, and owner disposition.
- **False-positive or false-negative limitation:** Samples may not generalize and measured comprehension can decay in real use.
- **Blocking decisions:** AIP-6 UX, accepted challenge/resolver policy, USER_COMPREHENSION_THRESHOLD, and owner research authorization.
- **Later owning phase:** Project owner and user research
- **Current executability:** blocked_by_decision
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

### FIT-040 — Production security assurance package

- **Fitness-function ID:** FIT-040
- **Name:** Production security assurance package
- **Purpose:** Gate production claims on independent security evidence plus explicit companion reviews.
- **Linked scenario IDs:** GOV-QS-005; GOV-QS-006; all SEC and PRIV scenarios
- **Linked source requirements or architecture IDs:** PRD-024 through PRD-027; SECURITY_ASSURANCE_SCOPE; production governance
- **Verification horizon:** external_review
- **Execution type:** security_review
- **Automated or manual:** manual
- **Inputs:** Implemented scoped system, threat model, test evidence, deployment/operations design, and reviewer access.
- **Assertion:** Security assurance includes required companion privacy, legal, and production-gate evidence.
- **Pass criterion:** Independent security review meets SECURITY_ASSURANCE_SCOPE and separate privacy/legal/production evidence receives explicit owner disposition.
- **Failure output:** Scope gap, unresolved critical/high finding, missing companion evidence, or absent owner decision.
- **Evidence artifact:** Primary security-review report plus separately identified privacy-review, legal-review, remediation, and production-gate records.
- **False-positive or false-negative limitation:** External review is time- and scope-bounded and cannot prove absence of all defects.
- **Blocking decisions:** Implementation; SECURITY_ASSURANCE_SCOPE; external reviews; AIP-7; explicit production authorization.
- **Later owning phase:** External reviewers and AIP-7
- **Current executability:** production_only
- **Current execution status:** not_executed
- **Evidence classification:** RECOMMENDATION

## 17. Future verification families

No future verification family is executable now. These allocations describe
required evidence and ownership; they do not start a later phase.

### AIP-3

- **Family name:** AIP-3
- **Scenarios served:** SEC-QS-001 through SEC-QS-005; COR-QS-009; REL-QS-009; REL-QS-010; PERF-QS-003
- **Required prior decisions:** AIP-2C authorization; ADR-0007 disposition; ADR-0010; accepted state, transition, deadline, permissionless-eligibility, and terminality decisions.
- **Required implementation or environment:** Accepted AIP-3 state/instruction model; no program implementation is required for model work.
- **Verification method:** State-model reachability, transition coverage, deadline-boundary analysis, authorization-negative tests, permissionless-eligibility tests, and terminality/liveness proofs.
- **Evidence produced:** State graph/model, property catalogue, traceability, coverage report, and counterexamples or proof output.
- **Failure condition:** A forbidden role/action is reachable, a required transition is unreachable, eligibility is caller-controlled, or a funded state lacks a proven exit.
- **Later owner:** AIP-3
- **Why it cannot execute now:** Exact states, transitions, instruction authority, deadlines, timeout behavior, and terminality are intentionally undefined.

### AIP-4

- **Family name:** AIP-4
- **Scenarios served:** SEC-QS-004; SEC-QS-006; COR-QS-007 through COR-QS-010; REL-QS-009; REL-QS-010; OPS-QS-002; OPS-QS-005; PERF-QS-004; PERF-QS-005
- **Required prior decisions:** Accepted AIP-3 model; ADR-0011; ADR-0017; token/mint, account, custody, liability, surplus, rent, closure, pause, versioning, and governance decisions.
- **Required implementation or environment:** Accepted AIP-4 financial/account model and future property-test environment.
- **Verification method:** Financial conservation properties; token-account substitution; mint/program validation; surplus/unsolicited-deposit, rent/closure, pause/safe-exit, upgrade-governance, and account/event-version tests.
- **Evidence produced:** Accounting equations, account/authority map, generated property cases, counterexamples, coverage, and owner-approved governance evidence.
- **Failure condition:** Value is created/lost/misdirected, a destination or token account is substitutable, a funded exit is absent, or governance/version properties fail.
- **Later owner:** AIP-4
- **Why it cannot execute now:** No account model, token mechanics, accounting equations, pause policy, administrator mechanics, or upgrade-governance decision exists.

### AIP-5

- **Family name:** AIP-5
- **Scenarios served:** BUS-QS-001; BUS-QS-006; PRIV-QS-001 through PRIV-QS-005; PRIV-QS-008; PRIV-QS-009; COR-QS-002; COR-QS-004; COR-QS-006; REL-QS-001; REL-QS-005; REL-QS-007; REL-QS-008; COMP-QS-004; COMP-QS-005
- **Required prior decisions:** Accepted AIP-3/AIP-4 semantics where relevant; source authentication, adapter schema, identifiers, revisions, idempotency, commitment, nonce, evidence-access, event-identity, and reconciliation decisions.
- **Required implementation or environment:** Sanitized asynchronous integration contract and synthetic fixtures; LuKul remains inaccessible and independent.
- **Verification method:** Adapter-schema negative tests, prohibited-field/PII tests, revision/idempotency properties, commitment golden vectors, nonce lifecycle tests, privacy threat review, and event-identity/reconciliation contract tests.
- **Evidence produced:** Contract/schema specification, synthetic fixture provenance, negative/property results, golden vectors, threat model, and reconciliation evidence.
- **Failure condition:** Prohibited/private data passes, revisions duplicate effects, commitment vectors diverge, nonce risks are untreated, or reconciliation fabricates authority.
- **Later owner:** AIP-5
- **Why it cannot execute now:** Adapter, commitment, nonce, evidence-access, event-identity, and reconciliation contracts are intentionally deferred.

### AIP-6

- **Family name:** AIP-6
- **Scenarios served:** BUS-QS-003; SEC-QS-007 through SEC-QS-010; PRIV-QS-009; COR-QS-004; COR-QS-005; REL-QS-002 through REL-QS-004; REL-QS-006; REL-QS-008; OPS-QS-001 through OPS-QS-005; USE-QS-001 through USE-QS-008; COMP-QS-002 through COMP-QS-004; COMP-QS-006; COMP-QS-007; PERF-QS-001 through PERF-QS-006
- **Required prior decisions:** Accepted prior models; ADR-0001/toolchain gate; framework/workspace, client generation, wallet/signing, RPC/indexer, deployment, and active platform-limit parameters.
- **Required implementation or environment:** Authorized localnet or explicitly approved devnet implementation and integration environment using synthetic/valueless data.
- **Verification method:** Toolchain compatibility, transaction size/account count/compute measurements, generated-client drift, wallet signing preview, RPC/indexer integration, deployment-artifact provenance, and E2E failure/status tests.
- **Evidence produced:** Build/compatibility records, resource measurements, byte previews, integration/E2E traces, generated-client diffs, and deployment provenance.
- **Failure condition:** A supported path exceeds active limits, versions drift, wrong bytes/network/role pass, RPC/indexer semantics diverge, or provenance cannot bind artifacts.
- **Later owner:** AIP-6
- **Why it cannot execute now:** No toolchain, framework, workspace, client, wallet, RPC/indexer, deployment, or program implementation is authorized.

### AIP-7

- **Family name:** AIP-7
- **Scenarios served:** BUS-QS-001; BUS-QS-003; SEC-QS-006; SEC-QS-009 through SEC-QS-012; PRIV-QS-008; REL-QS-001 through REL-QS-010; OPS-QS-001 through OPS-QS-006; GOV-QS-004 through GOV-QS-006
- **Required prior decisions:** Completed prior implementation/integration evidence; operational custody, monitoring, incident, release, devnet, external-review, and production-gate decisions.
- **Required implementation or environment:** Owner-authorized devnet/operational environment; production remains separately gated.
- **Verification method:** Incident-response, authority-loss, upgrade-compromise, and indexer-rebuild exercises; release-authorization checks; devnet and production-gate review.
- **Evidence produced:** Runbooks, drill timelines, alerts, reconciliation/rebuild results, custody/release records, gap remediation, and gate decisions.
- **Failure condition:** An incident is undetected, recovery mutates financial truth, authority loss is unhandled, release evidence fails, or a gate lacks required assurance.
- **Later owner:** AIP-7
- **Why it cannot execute now:** Operational systems, custody, monitoring, runbooks, release controls, devnet readiness, and implementation authorization do not exist.

### User research

- **Family name:** User research
- **Scenarios served:** BUS-QS-004; USE-QS-001 through USE-QS-006; USE-QS-008
- **Required prior decisions:** Owner-approved research scope, participant criteria, privacy/ethics safeguards, task definitions, and USER_COMPREHENSION_THRESHOLD.
- **Required implementation or environment:** A testable AIP-6 signing/status experience using synthetic, valueless scenarios.
- **Verification method:** Transaction-status, network/role/amount/destination, challenge-policy, resolver-trust, and wallet-friction studies.
- **Evidence produced:** Protocol, participant rationale, anonymized task observations, misconception analysis, limitations, and owner threshold disposition.
- **Failure condition:** Material concepts are misunderstood, sample/tasks are inadequate, privacy safeguards fail, or evidence cannot support an owner threshold.
- **Later owner:** Project owner and user research
- **Why it cannot execute now:** No testable UX, research authorization, participant protocol, or accepted comprehension threshold exists.

### External security review

- **Family name:** External security review
- **Scenarios served:** SEC-QS-001 through SEC-QS-012; GOV-QS-005; GOV-QS-006; security-relevant PRIV, COR, REL, OPS, COMP, and PERF scenarios
- **Required prior decisions:** SECURITY_ASSURANCE_SCOPE; implemented scoped system; threat model; remediation and release/governance authority.
- **Required implementation or environment:** Frozen review scope with source, artifacts, configuration, test evidence, and controlled environment access.
- **Verification method:** Independent architecture, program, integration, supply-chain, authority, and operational security review.
- **Evidence produced:** Signed/scoped review report, findings, severity, exclusions, remediation evidence, retest, and owner disposition.
- **Failure condition:** Scope is incomplete, a critical/high finding remains unresolved, evidence is unavailable, or owner disposition is absent.
- **Later owner:** Independent security reviewer and AIP-7
- **Why it cannot execute now:** There is no implementation, selected environment, accepted scope, or external reviewer engagement.

### External privacy review

- **Family name:** External privacy review
- **Scenarios served:** PRIV-QS-001 through PRIV-QS-009; USE-QS-006; GOV-QS-005; GOV-QS-006
- **Required prior decisions:** AIP-5 privacy/adapter/evidence contracts; AIP-6 data flows/UX; EVIDENCE_ACCESS_POLICY; review scope.
- **Required implementation or environment:** Implemented, sanitized data flows and documentation with no real customer/source data.
- **Verification method:** Independent data-minimization, linkability, commitments/nonces, logging/telemetry, evidence-access, retention, and disclosure review.
- **Evidence produced:** Data inventory, threat analysis, review report, gaps, remediation/retest, and owner disposition.
- **Failure condition:** Prohibited data can cross a boundary, public linkability is understated, access is overbroad, or material privacy risk lacks treatment.
- **Later owner:** Independent privacy reviewer and AIP-7
- **Why it cannot execute now:** Exact schemas, evidence policy, operational artifacts, UX, and review scope do not exist.

### Legal review

- **Family name:** Legal review
- **Scenarios served:** GOV-QS-005; GOV-QS-006; production-facing BUS, PRIV, and USE scenarios
- **Required prior decisions:** Defined product/operational scope, jurisdictions, public claims, evidence/data practices, and production intent.
- **Required implementation or environment:** Production-candidate documentation and operations; no real data or funds are required for review preparation.
- **Verification method:** Independent legal review of product claims, data handling, settlement terminology, user disclosures, and production obligations.
- **Evidence produced:** Scoped legal memorandum/advice record, assumptions, required changes, exclusions, and owner disposition.
- **Failure condition:** Material legal issue is unresolved, scope/assumptions are incomplete, or production claims exceed advice.
- **Later owner:** Qualified legal reviewer and project owner
- **Why it cannot execute now:** Production scope, jurisdictions, implementation, operations, and legal-review engagement are unresolved.

### Production-only verification

- **Family name:** Production-only verification
- **Scenarios served:** GOV-QS-005; GOV-QS-006; REL-QS-001 through REL-QS-010; OPS-QS-001 through OPS-QS-006; PERF-QS-001 through PERF-QS-006
- **Required prior decisions:** All architecture/implementation/assurance/operational gates; PRODUCTION_SLO; explicit production implementation and mainnet authorization.
- **Required implementation or environment:** Separately owner-authorized production environment after security, privacy, legal, and operational review.
- **Verification method:** Production monitoring, SLO evaluation, release checks, incident evidence, authority monitoring, and recurring assurance triggers.
- **Evidence produced:** Production gate record, monitoring/SLO evidence, incident/release logs, current authority/deployment identity, and review refreshes.
- **Failure condition:** A production gate or SLO fails, identity/authority is unverifiable, critical assurance expires, or unauthorized real-value behavior occurs.
- **Later owner:** Production governance and AIP-7
- **Why it cannot execute now:** Production, mainnet, real funds, production data, SLOs, and implementation authorization are all prohibited and absent.

## 18. Scenario and source traceability

This table is the authoritative scenario-level traceability model. A
`complete` value means the proposed row has complete source and verification
routing; it is not a verification result. `partial_with_reason` identifies a
complete architectural requirement whose executable evidence waits for the
named later owner. `blocked_by_decision` identifies a required owner decision.

| Scenario ID | Quality category | Source requirement or decision | Stakeholder IDs | Concern categories | Asset IDs | Role IDs | Action IDs | Trust-boundary IDs | Abuse IDs | Fact, data, flow, or conflict IDs | Fitness-function IDs | Blocking decisions | Later verification owner | Coverage status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BUS-QS-001 | BUS | PRD-001; PRD-002; PRD-022; PI-004; PI-010 | STK-001 through STK-005; STK-011; STK-020 | BUS-001 through BUS-003 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-017; ABUSE-022 through ABUSE-027 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-021; FIT-027 | AIP-5; AIP-7 | AIP-5 and AIP-7 | complete |
| BUS-QS-002 | BUS | ADR-0021; ADR-0006; COMP-001 | STK-001 through STK-005; STK-011; STK-020 | BUS-001 through BUS-003 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-017; ABUSE-022 through ABUSE-027 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-015; FIT-022; FIT-027; FIT-030 | GATE-ADR0006-001 | ADR-0006 and AIP-2C | blocked_by_decision |
| BUS-QS-003 | BUS | PRD-021; PRD-024; PRD-025; PRD-036 | STK-001 through STK-005; STK-011; STK-020 | BUS-001 through BUS-003 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-017; ABUSE-022 through ABUSE-027 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-018; FIT-021; FIT-025; FIT-027; FIT-040 | AIP-6; AIP-7 | AIP-6 and AIP-7 | complete |
| BUS-QS-004 | BUS | target-users-and-adoption.md; BUS-001 through BUS-003 | STK-001 through STK-005; STK-011; STK-020 | BUS-001 through BUS-003 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-017; ABUSE-022 through ABUSE-027 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-023; FIT-027; FIT-039 | OQ-VALIDATION-001; USER_COMPREHENSION_THRESHOLD | Project owner and user research | blocked_by_decision |
| BUS-QS-005 | BUS | accepted MVP/non-goals | STK-001 through STK-005; STK-011; STK-020 | BUS-001 through BUS-003 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-017; ABUSE-022 through ABUSE-027 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-022; FIT-025; FIT-027 | AIP-3; AIP-4 | AIP-3 and AIP-4 | complete |
| BUS-QS-006 | BUS | PRD-003; PRD-046; PI-004; ADR-0000 | STK-001 through STK-005; STK-011; STK-020 | BUS-001 through BUS-003 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-017; ABUSE-022 through ABUSE-027 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-018; FIT-021; FIT-027; FIT-033 | AIP-5 | AIP-5 | complete |
| SEC-QS-001 | SEC | PRD-008; PRD-012 through PRD-014; authority matrix | STK-001 through STK-020 | SEC-001 through SEC-005 | ASSET-001 through ASSET-016; ASSET-023 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-003 through TB-018 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-007 through FIT-009; FIT-016; FIT-031 | AIP-3 | AIP-3 | partial_with_reason |
| SEC-QS-002 | SEC | PRD-023; PI-009; ADR-0007 | STK-001 through STK-020 | SEC-001 through SEC-005 | ASSET-001 through ASSET-016; ASSET-023 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-003 through TB-018 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-007 through FIT-010; FIT-013; FIT-031 | GATE-ADR0007-001; AIP-3 | ADR-0007 and AIP-3 | blocked_by_decision |
| SEC-QS-003 | SEC | PRD-011; PRD-014; ROLE-004; TB-008 | STK-001 through STK-020 | SEC-001 through SEC-005 | ASSET-001 through ASSET-016; ASSET-023 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-003 through TB-018 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-007 through FIT-010; FIT-014; FIT-031 | ADR-0005; GATE-ADR0007-001; AIP-3 | ADR-0005, ADR-0007, ADR-0010, and AIP-3 | blocked_by_decision |
| SEC-QS-004 | SEC | PRD-013; ROLE-005; TB-009 | STK-001 through STK-020 | SEC-001 through SEC-005 | ASSET-001 through ASSET-016; ASSET-023 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-003 through TB-018 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-007 through FIT-012; FIT-032 | ADR-0011; AIP-4 | ADR-0011 and AIP-4 | blocked_by_decision |
| SEC-QS-005 | SEC | PI-011; ROLE-009 through ROLE-011 | STK-001 through STK-020 | SEC-001 through SEC-005 | ASSET-001 through ASSET-016; ASSET-023 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-003 through TB-018 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-007 through FIT-011; FIT-031 | AIP-3 | AIP-3 | partial_with_reason |
| SEC-QS-006 | SEC | ASSET-007; ASSET-008; ABUSE-012 through ABUSE-014 | STK-001 through STK-020 | SEC-001 through SEC-005 | ASSET-001 through ASSET-016; ASSET-023 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-003 through TB-018 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-010; FIT-016; FIT-038; FIT-040 | UPGRADE_GOVERNANCE_MODEL; ADR-0017; AIP-4; AIP-6; AIP-7 | ADR-0017, AIP-4, AIP-6, AIP-7, and external security review | blocked_by_decision |
| SEC-QS-007 | SEC | PRD-030; PRD-031; PRD-033; PRD-036 | STK-001 through STK-020 | SEC-001 through SEC-005 | ASSET-001 through ASSET-016; ASSET-023 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-003 through TB-018 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-017; FIT-029; FIT-036 | ADR-0018; AIP-6 | ADR-0018, AIP-6, and user research | blocked_by_decision |
| SEC-QS-008 | SEC | ABUSE-016; ABUSE-018; ABUSE-028 | STK-001 through STK-020 | SEC-001 through SEC-005 | ASSET-001 through ASSET-016; ASSET-023 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-003 through TB-018 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-007 through FIT-010; FIT-031; FIT-036 | GATE-ADR0007-001; AIP-3; AIP-6 | ADR-0007, AIP-3, AIP-6, and AIP-7 | blocked_by_decision |
| SEC-QS-009 | SEC | PI-006; PI-007; TB-005; TB-012 through TB-014 | STK-001 through STK-020 | SEC-001 through SEC-005 | ASSET-001 through ASSET-016; ASSET-023 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-003 through TB-018 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-015; FIT-017; FIT-028; FIT-038 | ADR-0016; AIP-5; AIP-6 | ADR-0016, AIP-5, AIP-6, and AIP-7 | partial_with_reason |
| SEC-QS-010 | SEC | ABUSE-025; ASSET-026; ASSET-027; TB-017 | STK-001 through STK-020 | SEC-001 through SEC-005 | ASSET-001 through ASSET-016; ASSET-023 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-003 through TB-018 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-022; FIT-025; FIT-037; FIT-040 | AIP-6; AIP-7; SECURITY_ASSURANCE_SCOPE | AIP-6 and AIP-7 | partial_with_reason |
| SEC-QS-011 | SEC | ABUSE-026; ADR governance; owner records | STK-001 through STK-020 | SEC-001 through SEC-005 | ASSET-001 through ASSET-016; ASSET-023 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-003 through TB-018 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-001 through FIT-005; FIT-024; FIT-030 | AIP-2C; AIP-7 | AIP-2C and AIP-7 | complete |
| SEC-QS-012 | SEC | AGENTS.md; SECURITY.md | STK-001 through STK-020 | SEC-001 through SEC-005 | ASSET-001 through ASSET-016; ASSET-023 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-003 through TB-018 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-001; FIT-002; FIT-018; FIT-040 | Continuous governance; AIP-6; AIP-7 | Documentation governance, AIP-6, and AIP-7 | complete |
| PRIV-QS-001 | PRIV | PRD-004; PRD-021; PRD-022; DATA-001 through DATA-018 | STK-001 through STK-005; STK-007; STK-008; STK-011 through STK-013 | PRIV-001; PRIV-002 | ASSET-017 through ASSET-025 | ROLE-001 through ROLE-004; ROLE-012 through ROLE-015; ROLE-018; ROLE-021 through ROLE-023 | ACTION-001 through ACTION-010; ACTION-029 through ACTION-032; ACTION-038 through ACTION-040 | TB-001 through TB-005; TB-007; TB-008; TB-012 through TB-015; TB-019 | ABUSE-007; ABUSE-019 through ABUSE-024; ABUSE-027 | DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-019 | FIT-018; FIT-021; FIT-033 | AIP-5 | AIP-5 | partial_with_reason |
| PRIV-QS-002 | PRIV | PRD-004; PRD-044; PRD-045; PI-003 | STK-001 through STK-005; STK-007; STK-008; STK-011 through STK-013 | PRIV-001; PRIV-002 | ASSET-017 through ASSET-025 | ROLE-001 through ROLE-004; ROLE-012 through ROLE-015; ROLE-018; ROLE-021 through ROLE-023 | ACTION-001 through ACTION-010; ACTION-029 through ACTION-032; ACTION-038 through ACTION-040 | TB-001 through TB-005; TB-007; TB-008; TB-012 through TB-015; TB-019 | ABUSE-007; ABUSE-019 through ABUSE-024; ABUSE-027 | DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-019 | FIT-018; FIT-019; FIT-033 | AIP-5 | AIP-5 and external privacy review | complete |
| PRIV-QS-003 | PRIV | PRD-004; PRD-045; DATA-006 through DATA-011 | STK-001 through STK-005; STK-007; STK-008; STK-011 through STK-013 | PRIV-001; PRIV-002 | ASSET-017 through ASSET-025 | ROLE-001 through ROLE-004; ROLE-012 through ROLE-015; ROLE-018; ROLE-021 through ROLE-023 | ACTION-001 through ACTION-010; ACTION-029 through ACTION-032; ACTION-038 through ACTION-040 | TB-001 through TB-005; TB-007; TB-008; TB-012 through TB-015; TB-019 | ABUSE-007; ABUSE-019 through ABUSE-024; ABUSE-027 | DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-019 | FIT-018; FIT-019; FIT-033 | AIP-5; EVIDENCE_ACCESS_POLICY | AIP-5 and AIP-7 | partial_with_reason |
| PRIV-QS-004 | PRIV | PI-005; DATA-012 through DATA-015 | STK-001 through STK-005; STK-007; STK-008; STK-011 through STK-013 | PRIV-001; PRIV-002 | ASSET-017 through ASSET-025 | ROLE-001 through ROLE-004; ROLE-012 through ROLE-015; ROLE-018; ROLE-021 through ROLE-023 | ACTION-001 through ACTION-010; ACTION-029 through ACTION-032; ACTION-038 through ACTION-040 | TB-001 through TB-005; TB-007; TB-008; TB-012 through TB-015; TB-019 | ABUSE-007; ABUSE-019 through ABUSE-024; ABUSE-027 | DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-019 | FIT-019; FIT-020; FIT-034; FIT-040 | AIP-5; external privacy review | AIP-5 and external privacy review | partial_with_reason |
| PRIV-QS-005 | PRIV | ASSET-020; DATA-013 through DATA-015 | STK-001 through STK-005; STK-007; STK-008; STK-011 through STK-013 | PRIV-001; PRIV-002 | ASSET-017 through ASSET-025 | ROLE-001 through ROLE-004; ROLE-012 through ROLE-015; ROLE-018; ROLE-021 through ROLE-023 | ACTION-001 through ACTION-010; ACTION-029 through ACTION-032; ACTION-038 through ACTION-040 | TB-001 through TB-005; TB-007; TB-008; TB-012 through TB-015; TB-019 | ABUSE-007; ABUSE-019 through ABUSE-024; ABUSE-027 | DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-019 | FIT-020; FIT-034 | AIP-5 | AIP-5 and external privacy review | blocked_by_decision |
| PRIV-QS-006 | PRIV | PRD-028; public DATA records | STK-001 through STK-005; STK-007; STK-008; STK-011 through STK-013 | PRIV-001; PRIV-002 | ASSET-017 through ASSET-025 | ROLE-001 through ROLE-004; ROLE-012 through ROLE-015; ROLE-018; ROLE-021 through ROLE-023 | ACTION-001 through ACTION-010; ACTION-029 through ACTION-032; ACTION-038 through ACTION-040 | TB-001 through TB-005; TB-007; TB-008; TB-012 through TB-015; TB-019 | ABUSE-007; ABUSE-019 through ABUSE-024; ABUSE-027 | DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-019 | FIT-019; FIT-036; FIT-040 | AIP-6; external privacy review | AIP-6 and external privacy review | complete |
| PRIV-QS-007 | PRIV | ASSET-024; public-chain privacy rules | STK-001 through STK-005; STK-007; STK-008; STK-011 through STK-013 | PRIV-001; PRIV-002 | ASSET-017 through ASSET-025 | ROLE-001 through ROLE-004; ROLE-012 through ROLE-015; ROLE-018; ROLE-021 through ROLE-023 | ACTION-001 through ACTION-010; ACTION-029 through ACTION-032; ACTION-038 through ACTION-040 | TB-001 through TB-005; TB-007; TB-008; TB-012 through TB-015; TB-019 | ABUSE-007; ABUSE-019 through ABUSE-024; ABUSE-027 | DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-019 | FIT-019; FIT-040 | External privacy review; AIP-7 | External privacy review and AIP-7 | partial_with_reason |
| PRIV-QS-008 | PRIV | ASSET-019; TB-015 | STK-001 through STK-005; STK-007; STK-008; STK-011 through STK-013 | PRIV-001; PRIV-002 | ASSET-017 through ASSET-025 | ROLE-001 through ROLE-004; ROLE-012 through ROLE-015; ROLE-018; ROLE-021 through ROLE-023 | ACTION-001 through ACTION-010; ACTION-029 through ACTION-032; ACTION-038 through ACTION-040 | TB-001 through TB-005; TB-007; TB-008; TB-012 through TB-015; TB-019 | ABUSE-007; ABUSE-019 through ABUSE-024; ABUSE-027 | DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-019 | FIT-017 through FIT-020; FIT-040 | EVIDENCE_ACCESS_POLICY; AIP-5; AIP-7 | AIP-5, AIP-7, and external privacy review | blocked_by_decision |
| PRIV-QS-009 | PRIV | PRD-021; PRD-037; logging/fixture rules | STK-001 through STK-005; STK-007; STK-008; STK-011 through STK-013 | PRIV-001; PRIV-002 | ASSET-017 through ASSET-025 | ROLE-001 through ROLE-004; ROLE-012 through ROLE-015; ROLE-018; ROLE-021 through ROLE-023 | ACTION-001 through ACTION-010; ACTION-029 through ACTION-032; ACTION-038 through ACTION-040 | TB-001 through TB-005; TB-007; TB-008; TB-012 through TB-015; TB-019 | ABUSE-007; ABUSE-019 through ABUSE-024; ABUSE-027 | DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-019 | FIT-001; FIT-002; FIT-018; FIT-033; FIT-040 | AIP-5; AIP-6 | AIP-5, AIP-6, AIP-7, and external privacy review | partial_with_reason |
| COR-QS-001 | COR | FACT-001 through FACT-038; RESP-001 through RESP-018 | STK-001 through STK-020 | COR-001; COR-002 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-004 through FIT-006; FIT-026; FIT-027 | AIP-2C | AIP-2C and later phases | complete |
| COR-QS-002 | COR | PI-006; PI-007; source-of-truth matrix | STK-001 through STK-020 | COR-001; COR-002 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-005; FIT-006; FIT-015; FIT-017 | AIP-5; AIP-6 | AIP-5 and AIP-6 | complete |
| COR-QS-003 | COR | PRD-018; PRD-034; PRD-038 | STK-001 through STK-020 | COR-001; COR-002 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-005; FIT-028; FIT-029 | ADR-0016 | ADR-0016, AIP-6, and user research | complete |
| COR-QS-004 | COR | CONFLICT-008 through CONFLICT-018; FLOW-012 through FLOW-018 | STK-001 through STK-020 | COR-001; COR-002 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-005; FIT-015; FIT-017; FIT-028; FIT-038 | ADR-0016; AIP-5; AIP-6 | ADR-0016, AIP-5, AIP-6, and AIP-7 | partial_with_reason |
| COR-QS-005 | COR | Version FACT/DATA records | STK-001 through STK-020 | COR-001; COR-002 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-003 through FIT-005; FIT-035; FIT-037 | AIP-4; AIP-6 | AIP-4 and AIP-6 | blocked_by_decision |
| COR-QS-006 | COR | PRD-020; PRD-046; conflict records | STK-001 through STK-020 | COR-001; COR-002 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-005; FIT-006; FIT-033 | AIP-3; AIP-5 | AIP-3 and AIP-5 | blocked_by_decision |
| COR-QS-007 | COR | PI-012; ACTION-013; FACT-018 through FACT-024 | STK-001 through STK-020 | COR-001; COR-002 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-011; FIT-012; FIT-032 | AIP-4 | AIP-4 | blocked_by_decision |
| COR-QS-008 | COR | PRD-014; PI-002; negative authorities | STK-001 through STK-020 | COR-001; COR-002 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-009 through FIT-016; FIT-032 | AIP-3; AIP-4 | AIP-3 and AIP-4 | blocked_by_decision |
| COR-QS-009 | COR | PRD-012; PI-001 | STK-001 through STK-020 | COR-001; COR-002 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-011; FIT-031; FIT-032 | AIP-3; AIP-4 | AIP-3 and AIP-4 | blocked_by_decision |
| COR-QS-010 | COR | PRD-012; PRD-015; PRD-016; PI-008; PI-012 | STK-001 through STK-020 | COR-001; COR-002 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-011; FIT-031; FIT-032 | BOUNDED_EXIT_PROOF_CRITERIA; AIP-3; AIP-4 | AIP-3 and AIP-4 | blocked_by_decision |
| REL-QS-001 | REL | PRD-002; PRD-022; PI-004; PI-010 | STK-001 through STK-011 | REL-001 through REL-003 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-015 through FIT-017; FIT-021; FIT-038 | AIP-5; AIP-6; AIP-7 | AIP-5, AIP-6, and AIP-7 | partial_with_reason |
| REL-QS-002 | REL | CONFLICT-009; CONFLICT-016; TB-005 | STK-001 through STK-011 | REL-001 through REL-003 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-015; FIT-017; FIT-028; FIT-029; FIT-038 | RPC_INDEX_RPO_RTO; ADR-0016; AIP-6; AIP-7 | ADR-0016, AIP-6, and AIP-7 | blocked_by_decision |
| REL-QS-003 | REL | TB-003; TB-004; TB-014 | STK-001 through STK-011 | REL-001 through REL-003 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-015; FIT-017; FIT-036; FIT-038 | AIP-6 | AIP-6 and AIP-7 | partial_with_reason |
| REL-QS-004 | REL | PRD-018; PRD-019; ASSET-024; ASSET-025 | STK-001 through STK-011 | REL-001 through REL-003 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-015; FIT-017; FIT-028; FIT-038 | ADR-0016; AIP-5; AIP-6; AIP-7 | ADR-0016, AIP-5, AIP-6, and AIP-7 | blocked_by_decision |
| REL-QS-005 | REL | TB-001; TB-002; TB-015; TB-019 | STK-001 through STK-011 | REL-001 through REL-003 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-015; FIT-017; FIT-018; FIT-021; FIT-033 | AIP-5; AIP-7 | AIP-5 and AIP-7 | partial_with_reason |
| REL-QS-006 | REL | PRD-039; TB-018 | STK-001 through STK-011 | REL-001 through REL-003 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-009; FIT-010; FIT-017; FIT-036 | Future fee-sponsorship decision; AIP-6 | Future fee-sponsorship decision and AIP-6 | blocked_by_decision |
| REL-QS-007 | REL | FLOW/CONFLICT reconciliation records | STK-001 through STK-011 | REL-001 through REL-003 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-005; FIT-015; FIT-017; FIT-033; FIT-038 | AIP-5 | AIP-5 and AIP-6 | partial_with_reason |
| REL-QS-008 | REL | CONFLICT-012; CONFLICT-013; CONFLICT-022 | STK-001 through STK-011 | REL-001 through REL-003 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-005; FIT-017; FIT-028; FIT-038 | AIP-5; AIP-6; RPC_INDEX_RPO_RTO | AIP-5, AIP-6, and AIP-7 | blocked_by_decision |
| REL-QS-009 | REL | ABUSE-006; ABUSE-011; ABUSE-014 | STK-001 through STK-011 | REL-001 through REL-003 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-010; FIT-016; FIT-029; FIT-031; FIT-038 | ADR-0010; ADR-0011; ADR-0017 | ADR-0010, ADR-0011, ADR-0017, AIP-3, AIP-4, and AIP-7 | blocked_by_decision |
| REL-QS-010 | REL | PRD-015; PRD-016; PI-008; ASSET-028 | STK-001 through STK-011 | REL-001 through REL-003 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-010; FIT-011; FIT-016; FIT-029; FIT-031; FIT-032 | RESOLVER_TIMEOUT_RULE; BOUNDED_EXIT_PROOF_CRITERIA; AIP-3; AIP-4 | ADR-0010, AIP-3, and AIP-4 | blocked_by_decision |
| OPS-QS-001 | OPS | ASSET-026; deployment FACT records | STK-001 through STK-004; STK-006 through STK-011; STK-016; STK-017 | OPS-001; OPS-002 | ASSET-007 through ASSET-010; ASSET-023 through ASSET-027 | ROLE-004 through ROLE-007; ROLE-012 through ROLE-017; ROLE-019; ROLE-020; ROLE-022; ROLE-023 | ACTION-008 through ACTION-020; ACTION-029 through ACTION-040 | TB-005; TB-008 through TB-010; TB-012 through TB-017 | ABUSE-005 through ABUSE-014; ABUSE-017; ABUSE-019 through ABUSE-021; ABUSE-025; ABUSE-026 | FACT-009 through FACT-038; RESP-006 through RESP-018; DATA-022 through DATA-049; FLOW-010 through FLOW-021; CONFLICT-006 through CONFLICT-022 | FIT-005; FIT-035; FIT-037 | AIP-6 | AIP-6 and AIP-7 | partial_with_reason |
| OPS-QS-002 | OPS | ASSET-008 through ASSET-010; authority lifecycle | STK-001 through STK-004; STK-006 through STK-011; STK-016; STK-017 | OPS-001; OPS-002 | ASSET-007 through ASSET-010; ASSET-023 through ASSET-027 | ROLE-004 through ROLE-007; ROLE-012 through ROLE-017; ROLE-019; ROLE-020; ROLE-022; ROLE-023 | ACTION-008 through ACTION-020; ACTION-029 through ACTION-040 | TB-005; TB-008 through TB-010; TB-012 through TB-017 | ABUSE-005 through ABUSE-014; ABUSE-017; ABUSE-019 through ABUSE-021; ABUSE-025; ABUSE-026 | FACT-009 through FACT-038; RESP-006 through RESP-018; DATA-022 through DATA-049; FLOW-010 through FLOW-021; CONFLICT-006 through CONFLICT-022 | FIT-017; FIT-037; FIT-038; FIT-040 | ADMINISTRATOR_POWER_SET; UPGRADE_GOVERNANCE_MODEL; AIP-4; AIP-6 | AIP-4, AIP-6, and AIP-7 | blocked_by_decision |
| OPS-QS-003 | OPS | ASSET-024; ASSET-025; TB-012 through TB-014 | STK-001 through STK-004; STK-006 through STK-011; STK-016; STK-017 | OPS-001; OPS-002 | ASSET-007 through ASSET-010; ASSET-023 through ASSET-027 | ROLE-004 through ROLE-007; ROLE-012 through ROLE-017; ROLE-019; ROLE-020; ROLE-022; ROLE-023 | ACTION-008 through ACTION-020; ACTION-029 through ACTION-040 | TB-005; TB-008 through TB-010; TB-012 through TB-017 | ABUSE-005 through ABUSE-014; ABUSE-017; ABUSE-019 through ABUSE-021; ABUSE-025; ABUSE-026 | FACT-009 through FACT-038; RESP-006 through RESP-018; DATA-022 through DATA-049; FLOW-010 through FLOW-021; CONFLICT-006 through CONFLICT-022 | FIT-017; FIT-028; FIT-029; FIT-038 | ADR-0016; RPC_INDEX_RPO_RTO; AIP-6; AIP-7 | ADR-0016, AIP-6, AIP-7, and user research | blocked_by_decision |
| OPS-QS-004 | OPS | COR-QS-005; version records | STK-001 through STK-004; STK-006 through STK-011; STK-016; STK-017 | OPS-001; OPS-002 | ASSET-007 through ASSET-010; ASSET-023 through ASSET-027 | ROLE-004 through ROLE-007; ROLE-012 through ROLE-017; ROLE-019; ROLE-020; ROLE-022; ROLE-023 | ACTION-008 through ACTION-020; ACTION-029 through ACTION-040 | TB-005; TB-008 through TB-010; TB-012 through TB-017 | ABUSE-005 through ABUSE-014; ABUSE-017; ABUSE-019 through ABUSE-021; ABUSE-025; ABUSE-026 | FACT-009 through FACT-038; RESP-006 through RESP-018; DATA-022 through DATA-049; FLOW-010 through FLOW-021; CONFLICT-006 through CONFLICT-022 | FIT-003 through FIT-005; FIT-035; FIT-037 | AIP-4; AIP-6 | AIP-4 and AIP-6 | blocked_by_decision |
| OPS-QS-005 | OPS | TB-010; TB-017; ABUSE-025 | STK-001 through STK-004; STK-006 through STK-011; STK-016; STK-017 | OPS-001; OPS-002 | ASSET-007 through ASSET-010; ASSET-023 through ASSET-027 | ROLE-004 through ROLE-007; ROLE-012 through ROLE-017; ROLE-019; ROLE-020; ROLE-022; ROLE-023 | ACTION-008 through ACTION-020; ACTION-029 through ACTION-040 | TB-005; TB-008 through TB-010; TB-012 through TB-017 | ABUSE-005 through ABUSE-014; ABUSE-017; ABUSE-019 through ABUSE-021; ABUSE-025; ABUSE-026 | FACT-009 through FACT-038; RESP-006 through RESP-018; DATA-022 through DATA-049; FLOW-010 through FLOW-021; CONFLICT-006 through CONFLICT-022 | FIT-005; FIT-010; FIT-017; FIT-037; FIT-040 | AIP-4; AIP-6; AIP-7 | AIP-4, AIP-6, AIP-7, and external security review | blocked_by_decision |
| OPS-QS-006 | OPS | PI-006; PI-007; reconciliation rules | STK-001 through STK-004; STK-006 through STK-011; STK-016; STK-017 | OPS-001; OPS-002 | ASSET-007 through ASSET-010; ASSET-023 through ASSET-027 | ROLE-004 through ROLE-007; ROLE-012 through ROLE-017; ROLE-019; ROLE-020; ROLE-022; ROLE-023 | ACTION-008 through ACTION-020; ACTION-029 through ACTION-040 | TB-005; TB-008 through TB-010; TB-012 through TB-017 | ABUSE-005 through ABUSE-014; ABUSE-017; ABUSE-019 through ABUSE-021; ABUSE-025; ABUSE-026 | FACT-009 through FACT-038; RESP-006 through RESP-018; DATA-022 through DATA-049; FLOW-010 through FLOW-021; CONFLICT-006 through CONFLICT-022 | FIT-006 through FIT-010; FIT-015; FIT-017; FIT-038 | AIP-5; AIP-7 | AIP-5 and AIP-7 | partial_with_reason |
| USE-QS-001 | USE | PRD-034; PRD-038; status vocabulary | STK-001 through STK-004; STK-009; STK-010 | USE-001; USE-002 | ASSET-001 through ASSET-006; ASSET-011 through ASSET-016; ASSET-021; ASSET-023 through ASSET-025; ASSET-028 | ROLE-001 through ROLE-004; ROLE-012 through ROLE-015; ROLE-023 | ACTION-001 through ACTION-032 | TB-003 through TB-014; TB-018 | ABUSE-001 through ABUSE-008; ABUSE-015 through ABUSE-021; ABUSE-023; ABUSE-028 | FACT-001 through FACT-038; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-001 through CONFLICT-018 | FIT-028; FIT-029; FIT-036; FIT-039 | ADR-0016; USER_COMPREHENSION_THRESHOLD | ADR-0016, AIP-6, project owner, and user research | blocked_by_decision |
| USE-QS-002 | USE | PRD-030; PRD-031; PRD-036 | STK-001 through STK-004; STK-009; STK-010 | USE-001; USE-002 | ASSET-001 through ASSET-006; ASSET-011 through ASSET-016; ASSET-021; ASSET-023 through ASSET-025; ASSET-028 | ROLE-001 through ROLE-004; ROLE-012 through ROLE-015; ROLE-023 | ACTION-001 through ACTION-032 | TB-003 through TB-014; TB-018 | ABUSE-001 through ABUSE-008; ABUSE-015 through ABUSE-021; ABUSE-023; ABUSE-028 | FACT-001 through FACT-038; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-001 through CONFLICT-018 | FIT-017; FIT-029; FIT-036; FIT-039 | AIP-6; USER_COMPREHENSION_THRESHOLD | AIP-6, project owner, and user research | blocked_by_decision |
| USE-QS-003 | USE | PRD-033; signing trust boundary | STK-001 through STK-004; STK-009; STK-010 | USE-001; USE-002 | ASSET-001 through ASSET-006; ASSET-011 through ASSET-016; ASSET-021; ASSET-023 through ASSET-025; ASSET-028 | ROLE-001 through ROLE-004; ROLE-012 through ROLE-015; ROLE-023 | ACTION-001 through ACTION-032 | TB-003 through TB-014; TB-018 | ABUSE-001 through ABUSE-008; ABUSE-015 through ABUSE-021; ABUSE-023; ABUSE-028 | FACT-001 through FACT-038; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-001 through CONFLICT-018 | FIT-011 through FIT-016; FIT-032; FIT-036; FIT-039 | AIP-4; AIP-6; USER_COMPREHENSION_THRESHOLD | AIP-4, AIP-6, project owner, and user research | blocked_by_decision |
| USE-QS-004 | USE | trust vocabulary; TB-003; TB-004 | STK-001 through STK-004; STK-009; STK-010 | USE-001; USE-002 | ASSET-001 through ASSET-006; ASSET-011 through ASSET-016; ASSET-021; ASSET-023 through ASSET-025; ASSET-028 | ROLE-001 through ROLE-004; ROLE-012 through ROLE-015; ROLE-023 | ACTION-001 through ACTION-032 | TB-003 through TB-014; TB-018 | ABUSE-001 through ABUSE-008; ABUSE-015 through ABUSE-021; ABUSE-023; ABUSE-028 | FACT-001 through FACT-038; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-001 through CONFLICT-018 | FIT-017; FIT-022; FIT-036; FIT-039 | AIP-6; USER_COMPREHENSION_THRESHOLD | AIP-6, project owner, and user research | blocked_by_decision |
| USE-QS-005 | USE | PRD-035; resolver records | STK-001 through STK-004; STK-009; STK-010 | USE-001; USE-002 | ASSET-001 through ASSET-006; ASSET-011 through ASSET-016; ASSET-021; ASSET-023 through ASSET-025; ASSET-028 | ROLE-001 through ROLE-004; ROLE-012 through ROLE-015; ROLE-023 | ACTION-001 through ACTION-032 | TB-003 through TB-014; TB-018 | ABUSE-001 through ABUSE-008; ABUSE-015 through ABUSE-021; ABUSE-023; ABUSE-028 | FACT-001 through FACT-038; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-001 through CONFLICT-018 | FIT-014; FIT-016; FIT-031; FIT-036; FIT-039 | ADR-0010; ADR-0007; AIP-3; USER_COMPREHENSION_THRESHOLD | ADR-0010, AIP-3, AIP-6, project owner, and user research | blocked_by_decision |
| USE-QS-006 | USE | PRD-028; public DATA records | STK-001 through STK-004; STK-009; STK-010 | USE-001; USE-002 | ASSET-001 through ASSET-006; ASSET-011 through ASSET-016; ASSET-021; ASSET-023 through ASSET-025; ASSET-028 | ROLE-001 through ROLE-004; ROLE-012 through ROLE-015; ROLE-023 | ACTION-001 through ACTION-032 | TB-003 through TB-014; TB-018 | ABUSE-001 through ABUSE-008; ABUSE-015 through ABUSE-021; ABUSE-023; ABUSE-028 | FACT-001 through FACT-038; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-001 through CONFLICT-018 | FIT-019; FIT-020; FIT-036; FIT-039; FIT-040 | AIP-6; USER_COMPREHENSION_THRESHOLD; privacy review | AIP-6, project owner, user research, and privacy review | blocked_by_decision |
| USE-QS-007 | USE | PRD-029; PRD-039; TB-018 | STK-001 through STK-004; STK-009; STK-010 | USE-001; USE-002 | ASSET-001 through ASSET-006; ASSET-011 through ASSET-016; ASSET-021; ASSET-023 through ASSET-025; ASSET-028 | ROLE-001 through ROLE-004; ROLE-012 through ROLE-015; ROLE-023 | ACTION-001 through ACTION-032 | TB-003 through TB-014; TB-018 | ABUSE-001 through ABUSE-008; ABUSE-015 through ABUSE-021; ABUSE-023; ABUSE-028 | FACT-001 through FACT-038; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-001 through CONFLICT-018 | FIT-009; FIT-010; FIT-017; FIT-022; FIT-036 | Future fee-sponsorship decision; AIP-6 | Future fee-sponsorship decision and AIP-6 | blocked_by_decision |
| USE-QS-008 | USE | PRD-034; PRD-038; conflict records | STK-001 through STK-004; STK-009; STK-010 | USE-001; USE-002 | ASSET-001 through ASSET-006; ASSET-011 through ASSET-016; ASSET-021; ASSET-023 through ASSET-025; ASSET-028 | ROLE-001 through ROLE-004; ROLE-012 through ROLE-015; ROLE-023 | ACTION-001 through ACTION-032 | TB-003 through TB-014; TB-018 | ABUSE-001 through ABUSE-008; ABUSE-015 through ABUSE-021; ABUSE-023; ABUSE-028 | FACT-001 through FACT-038; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-001 through CONFLICT-018 | FIT-028; FIT-029; FIT-036; FIT-038; FIT-039 | ADR-0016; AIP-6; RPC_INDEX_RPO_RTO; USER_COMPREHENSION_THRESHOLD | ADR-0016, AIP-6, AIP-7, project owner, and user research | blocked_by_decision |
| COMP-QS-001 | COMP | ADR-0021; ADR-0006 | STK-003 through STK-005; STK-007; STK-008; STK-010; STK-011 | COMP-001; COMP-002 | ASSET-001 through ASSET-027 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-017; ABUSE-019 through ABUSE-027 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-005; FIT-016; FIT-017; FIT-021; FIT-022; FIT-030 | GATE-ADR0006-001 | ADR-0006 and AIP-2C | blocked_by_decision |
| COMP-QS-002 | COMP | Versioning concerns; COR-QS-005 | STK-003 through STK-005; STK-007; STK-008; STK-010; STK-011 | COMP-001; COMP-002 | ASSET-001 through ASSET-027 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-017; ABUSE-019 through ABUSE-027 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-003 through FIT-005; FIT-035; FIT-037 | AIP-4; AIP-6 | AIP-4 and AIP-6 | blocked_by_decision |
| COMP-QS-003 | COMP | ASSET-026; deployment/version facts | STK-003 through STK-005; STK-007; STK-008; STK-010; STK-011 | COMP-001; COMP-002 | ASSET-001 through ASSET-027 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-017; ABUSE-019 through ABUSE-027 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-003 through FIT-005; FIT-035; FIT-037 | AIP-4; AIP-6 | AIP-4, AIP-6, and AIP-7 | blocked_by_decision |
| COMP-QS-004 | COMP | PRD-003; PRD-046; FLOW-001 through FLOW-007 | STK-003 through STK-005; STK-007; STK-008; STK-010; STK-011 | COMP-001; COMP-002 | ASSET-001 through ASSET-027 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-017; ABUSE-019 through ABUSE-027 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-018; FIT-021; FIT-033 | AIP-5 | AIP-5 | blocked_by_decision |
| COMP-QS-005 | COMP | TB-020; ADR-0006 | STK-003 through STK-005; STK-007; STK-008; STK-010; STK-011 | COMP-001; COMP-002 | ASSET-001 through ASSET-027 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-017; ABUSE-019 through ABUSE-027 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-005; FIT-006; FIT-015 through FIT-017; FIT-031; FIT-032 | GATE-ADR0006-001; future migration ADR | Future backend/migration ADR | blocked_by_decision |
| COMP-QS-006 | COMP | source-of-truth and RPC boundaries | STK-003 through STK-005; STK-007; STK-008; STK-010; STK-011 | COMP-001; COMP-002 | ASSET-001 through ASSET-027 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-017; ABUSE-019 through ABUSE-027 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-015; FIT-017; FIT-028; FIT-035; FIT-038 | AIP-5; AIP-6 | AIP-5, AIP-6, and AIP-7 | partial_with_reason |
| COMP-QS-007 | COMP | ADR-0001; compatibility concerns; external source registry | STK-003 through STK-005; STK-007; STK-008; STK-010; STK-011 | COMP-001; COMP-002 | ASSET-001 through ASSET-027 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-017; ABUSE-019 through ABUSE-027 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-003 through FIT-005; FIT-022; FIT-029; FIT-035; FIT-037 | ADR-0001; TRANSACTION_FORMAT_LIMITS_ACTIVE; AIP-6 | ADR-0001 and AIP-6 | blocked_by_decision |
| GOV-QS-001 | GOV | ADR governance; AGENTS.md; owner records | STK-004; STK-006; STK-007; STK-011; STK-012; STK-013; STK-016; STK-017; STK-020 | GOV-001; GOV-002 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-001 through FIT-005; FIT-022 through FIT-025; FIT-030 | AIP-2C | AIP-2C and repository governance | complete |
| GOV-QS-002 | GOV | ADR governance; ADR template; decision register | STK-004; STK-006; STK-007; STK-011; STK-012; STK-013; STK-016; STK-017; STK-020 | GOV-001; GOV-002 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-004; FIT-005; FIT-022 through FIT-025; FIT-030 | AIP-2C | AIP-2C and repository governance | complete |
| GOV-QS-003 | GOV | AGENTS.md; phase governance; GATE-AIP3-001 | STK-004; STK-006; STK-007; STK-011; STK-012; STK-013; STK-016; STK-017; STK-020 | GOV-001; GOV-002 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-001; FIT-022; FIT-023; FIT-025; FIT-030 | GATE-AIP3-001 | Project owner and AIP-2C | blocked_by_decision |
| GOV-QS-004 | GOV | ADR-0017 allocation; ADR-0007 | STK-004; STK-006; STK-007; STK-011; STK-012; STK-013; STK-016; STK-017; STK-020 | GOV-001; GOV-002 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-010; FIT-022; FIT-024; FIT-029; FIT-030; FIT-038; FIT-040 | UPGRADE_GOVERNANCE_MODEL; ADR-0017; AIP-4; AIP-7 | ADR-0017, AIP-4, and AIP-7 | blocked_by_decision |
| GOV-QS-005 | GOV | PRD-026; PRD-027; assurance contract | STK-004; STK-006; STK-007; STK-011; STK-012; STK-013; STK-016; STK-017; STK-020 | GOV-001; GOV-002 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-022 through FIT-025; FIT-029; FIT-030; FIT-040 | SECURITY_ASSURANCE_SCOPE; external reviews; AIP-7 | External reviewers and AIP-7 | blocked_by_decision |
| GOV-QS-006 | GOV | PRD-024 through PRD-026; PRD-036 | STK-004; STK-006; STK-007; STK-011; STK-012; STK-013; STK-016; STK-017; STK-020 | GOV-001; GOV-002 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-001; FIT-018; FIT-022 through FIT-025; FIT-030; FIT-037; FIT-040 | AIP-7; PRODUCTION_SLO; production authorization | AIP-7 and project owner | blocked_by_decision |
| GOV-QS-007 | GOV | AGENTS.md; clean-room provenance policy | STK-004; STK-006; STK-007; STK-011; STK-012; STK-013; STK-016; STK-017; STK-020 | GOV-001; GOV-002 | ASSET-001 through ASSET-028 | ROLE-001 through ROLE-024 | ACTION-001 through ACTION-040 | TB-001 through TB-020 | ABUSE-001 through ABUSE-028 | FACT-001 through FACT-038; RESP-001 through RESP-018; DATA-001 through DATA-049; FLOW-001 through FLOW-021; CONFLICT-001 through CONFLICT-022 | FIT-001 through FIT-005; FIT-021; FIT-022; FIT-025; FIT-040 | Continuing governance | Every future phase | complete |
| PERF-QS-001 | PERF | EXT-SOL-001; EXT-SOL-002; EXT-SOL-005; EXT-SOL-013 | STK-003; STK-004; STK-007 through STK-011 | COMP-001; COMP-002; OPS-001; REL-001 | ASSET-001 through ASSET-016; ASSET-023 through ASSET-027 | ROLE-001 through ROLE-020; ROLE-023 | ACTION-001 through ACTION-040 | TB-003 through TB-018 | ABUSE-012; ABUSE-013; ABUSE-015 through ABUSE-021; ABUSE-023; ABUSE-025; ABUSE-028 | FACT-001 through FACT-038; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-008 through CONFLICT-022 | FIT-022; FIT-026; FIT-027; FIT-029; FIT-035 | TRANSACTION_FORMAT_LIMITS_ACTIVE; ACCOUNT_LOCK_LIMIT_ACTIVE; AIP-6 | AIP-6 | blocked_by_decision |
| PERF-QS-002 | PERF | EXT-SOL-003; EXT-SOL-008 | STK-003; STK-004; STK-007 through STK-011 | COMP-001; COMP-002; OPS-001; REL-001 | ASSET-001 through ASSET-016; ASSET-023 through ASSET-027 | ROLE-001 through ROLE-020; ROLE-023 | ACTION-001 through ACTION-040 | TB-003 through TB-018 | ABUSE-012; ABUSE-013; ABUSE-015 through ABUSE-021; ABUSE-023; ABUSE-025; ABUSE-028 | FACT-001 through FACT-038; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-008 through CONFLICT-022 | FIT-022; FIT-026; FIT-027; FIT-029; FIT-035 | COMPUTE_BUDGET_ACTIVE; AIP-6 | AIP-6 | blocked_by_decision |
| PERF-QS-003 | PERF | Architecture-derived resource-risk inference | STK-003; STK-004; STK-007 through STK-011 | COMP-001; COMP-002; OPS-001; REL-001 | ASSET-001 through ASSET-016; ASSET-023 through ASSET-027 | ROLE-001 through ROLE-020; ROLE-023 | ACTION-001 through ACTION-040 | TB-003 through TB-018 | ABUSE-012; ABUSE-013; ABUSE-015 through ABUSE-021; ABUSE-023; ABUSE-025; ABUSE-028 | FACT-001 through FACT-038; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-008 through CONFLICT-022 | FIT-022; FIT-026; FIT-027; FIT-029; FIT-031; FIT-032; FIT-035 | AIP-3; AIP-4 | AIP-3, AIP-4, and AIP-6 | blocked_by_decision |
| PERF-QS-004 | PERF | Architecture-derived contention inference; EXT-SOL-002; EXT-SOL-007 | STK-003; STK-004; STK-007 through STK-011 | COMP-001; COMP-002; OPS-001; REL-001 | ASSET-001 through ASSET-016; ASSET-023 through ASSET-027 | ROLE-001 through ROLE-020; ROLE-023 | ACTION-001 through ACTION-040 | TB-003 through TB-018 | ABUSE-012; ABUSE-013; ABUSE-015 through ABUSE-021; ABUSE-023; ABUSE-025; ABUSE-028 | FACT-001 through FACT-038; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-008 through CONFLICT-022 | FIT-022; FIT-026; FIT-027; FIT-029; FIT-032; FIT-035 | PER_AGREEMENT_CONTENTION_TARGET; AIP-4; AIP-6 | AIP-4 and AIP-6 | blocked_by_decision |
| PERF-QS-005 | PERF | EXT-SOL-002; EXT-SOL-015 | STK-003; STK-004; STK-007 through STK-011 | COMP-001; COMP-002; OPS-001; REL-001 | ASSET-001 through ASSET-016; ASSET-023 through ASSET-027 | ROLE-001 through ROLE-020; ROLE-023 | ACTION-001 through ACTION-040 | TB-003 through TB-018 | ABUSE-012; ABUSE-013; ABUSE-015 through ABUSE-021; ABUSE-023; ABUSE-025; ABUSE-028 | FACT-001 through FACT-038; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-008 through CONFLICT-022 | FIT-022; FIT-026; FIT-027; FIT-029; FIT-032; FIT-035 | ACCOUNT_GROWTH_RENT_RULES_ACTIVE; AIP-4; AIP-6 | AIP-4 and AIP-6 | blocked_by_decision |
| PERF-QS-006 | PERF | EXT-SOL-004; EXT-SOL-005; EXT-SOL-009 through EXT-SOL-013 | STK-003; STK-004; STK-007 through STK-011 | COMP-001; COMP-002; OPS-001; REL-001 | ASSET-001 through ASSET-016; ASSET-023 through ASSET-027 | ROLE-001 through ROLE-020; ROLE-023 | ACTION-001 through ACTION-040 | TB-003 through TB-018 | ABUSE-012; ABUSE-013; ABUSE-015 through ABUSE-021; ABUSE-023; ABUSE-025; ABUSE-028 | FACT-001 through FACT-038; DATA-019 through DATA-049; FLOW-003 through FLOW-021; CONFLICT-008 through CONFLICT-022 | FIT-022; FIT-026 through FIT-029; FIT-035; FIT-036; FIT-038; FIT-040 | BLOCKHASH_VALIDITY_POLICY; TRANSACTION_FORMAT_LIMITS_ACTIVE; AIP-6 | AIP-6 and AIP-7 | blocked_by_decision |

Traceability completeness rules:

1. Every scenario MUST retain at least one source requirement, decision, or governance rule.
2. Every scenario MUST retain at least one stakeholder or explicit architecture owner.
3. Every scenario MUST retain at least one fitness function and a later verification owner.
4. Every critical/high asset and abuse case MUST map to at least one scenario.
5. Shared scenarios MAY cover multiple sources only when their failure mode and expected response match.
6. A source MUST NOT be marked complete when its material failure mode is omitted.
7. Accepted and unresolved financial-authority cells MUST remain traceable to scenarios and later owners.
8. GATE-ADR0006-001 and GATE-ADR0007-001 MUST remain covered and unanswered.

## 19. Coverage and gap analysis

### Source-coverage matrix

This second traceability layer audits source inventories independently of the
81-row scenario table. `covered` and `covered_by_shared_scenario` describe
proposed requirement coverage, not verification.

| Source item | Source IDs | Severity or criticality | Scenario IDs | Coverage status | Coverage rationale | Gap or duplication note |
|---|---|---|---|---|---|---|
| Stakeholder inventory | STK-001 through STK-020 | material | BUS-QS-001 through PERF-QS-006 | covered_by_shared_scenario | Every stakeholder is represented through its concern families and the scenario-level traceability table. | Shared category scenarios avoid one scenario per stakeholder. |
| Business concerns | BUS-001 through BUS-003 | material | BUS-QS-001 through BUS-QS-006; COMP-QS-001; GOV-QS-006 | covered | MVP boundary, source independence, reference scope, audience hypothesis, and prototype restrictions are explicit. | No market-validation claim is introduced. |
| Security concerns | SEC-001 through SEC-005 | critical/high | SEC-QS-001 through SEC-QS-012; GOV-QS-004 through GOV-QS-006 | covered_by_shared_scenario | Authorization, escalation, signing, upgrade, pipeline, repository, and secret risks are covered. | Security assurance itself remains deferred. |
| Privacy concerns | PRIV-001; PRIV-002 | critical/high | PRIV-QS-001 through PRIV-QS-009; USE-QS-006 | covered_by_shared_scenario | Minimization, public linkability, commitments, evidence, logs, fixtures, and persistence are covered. | External privacy assurance remains deferred. |
| Correctness concerns | COR-001; COR-002 | critical/high | COR-QS-001 through COR-QS-010 | covered | Authority, status, reconciliation, destination, liability, release, and conservation are covered. | Financial proofs wait for AIP-4. |
| Reliability concerns | REL-001 through REL-003 | critical/high | REL-QS-001 through REL-QS-010 | covered | Failure independence, degraded observation, rebuild, authority loss, and bounded exits are covered. | Numeric recovery targets remain parameterized. |
| Operability concerns | OPS-001; OPS-002 | high | OPS-QS-001 through OPS-QS-006 | covered | Identity, authority visibility, freshness, provenance, incompatibility, and incident-state separation are covered. | Operational evidence waits for AIP-6/AIP-7. |
| Usability concerns | USE-001; USE-002 | high | USE-QS-001 through USE-QS-008 | covered | Signing and lifecycle concepts map to future research without an invented threshold. | USER_COMPREHENSION_THRESHOLD remains unresolved. |
| Compatibility concerns | COMP-001; COMP-002 | high | COMP-QS-001 through COMP-QS-007; PERF-QS-001 | covered | Backend, version, adapter, migration, RPC, generated-client, and activation concerns are covered. | Backend and platform decisions remain blocked/deferred. |
| Governance concerns | GOV-001; GOV-002 | critical/high | GOV-QS-001 through GOV-QS-007 | covered | Owner status, phase authorization, assurance, production gates, upgrades, and provenance are covered. | Five owner gates remain unanswered. |
| Architecture-derived performance concerns | PERF-QS-* (no pre-existing PERF concern IDs) | high | PERF-QS-001 through PERF-QS-006 | covered | Resource, contention, rent, fee, expiry, and activation risks are parameterized. | Category is INFERENCE, not an existing concern namespace. |
| Controlled value and entitlements | ASSET-001 through ASSET-006 | critical/high | SEC-QS-001 through SEC-QS-005; COR-QS-007 through COR-QS-010; REL-QS-010 | covered_by_shared_scenario | Unauthorized movement, destination binding, liability, double release, conservation, and exit are covered. | Exact accounting remains AIP-4. |
| Executable logic and governance authorities | ASSET-007 through ASSET-010 | critical/high | SEC-QS-004; SEC-QS-006; REL-QS-009; OPS-QS-002; OPS-QS-005; GOV-QS-004 | covered_by_shared_scenario | Logic replacement, administrator/resolver authority, loss, visibility, and provenance are covered. | Upgrade/administrator governance remains unresolved. |
| Settlement and signing state | ASSET-011 through ASSET-016 | critical/high | SEC-QS-001 through SEC-QS-009; COR-QS-003 through COR-QS-010; USE-QS-001 through USE-QS-005 | covered_by_shared_scenario | Claim/settlement/signature integrity and comprehension are covered. | State/instruction enforcement waits for AIP-3. |
| Private source, evidence, and nonce assets | ASSET-017 through ASSET-022 | high/privacy critical | PRIV-QS-001 through PRIV-QS-009; REL-QS-005; COMP-QS-004 | covered_by_shared_scenario | Private boundaries, prohibited fields, evidence, commitment, nonce, and logs are covered. | Exact contracts and access wait for AIP-5. |
| Observation and read-model assets | ASSET-023 through ASSET-025 | high | SEC-QS-009; COR-QS-002 through COR-QS-005; REL-QS-002; REL-QS-004; REL-QS-008; OPS-QS-003 | covered_by_shared_scenario | Deception, status, reconciliation, rebuild, and freshness are covered. | RPC_INDEX_RPO_RTO remains unresolved. |
| Release, provenance, and bounded-exit assets | ASSET-026 through ASSET-028 | critical/high | SEC-QS-006; SEC-QS-010 through SEC-QS-012; REL-QS-009; REL-QS-010; OPS-QS-001; OPS-QS-005; GOV-QS-006 | covered_by_shared_scenario | Deployment trust, repository governance, secrets, authority loss, and funded exits are covered. | Implementation and resolver rules remain absent. |
| Parties and claim authorities | ROLE-001 through ROLE-004 | critical/high | SEC-QS-001 through SEC-QS-003; COR-QS-008 through COR-QS-010; USE-QS-003 through USE-QS-005 | covered_by_shared_scenario | Party, submitter, and resolver positive/negative authority is covered. | Address inequality cannot prove controller independence. |
| Administrator and upgrade authorities | ROLE-005 through ROLE-007 | critical/high | SEC-QS-004; SEC-QS-006; REL-QS-009; OPS-QS-002; OPS-QS-005; GOV-QS-004 | covered_by_shared_scenario | Non-custody, total replacement, loss, and lifecycle are covered. | ADMINISTRATOR_POWER_SET and UPGRADE_GOVERNANCE_MODEL remain unresolved. |
| Permissionless and UX roles | ROLE-008 through ROLE-013 | high | SEC-QS-005; SEC-QS-007; SEC-QS-008; REL-QS-003; REL-QS-006; USE-QS-001 through USE-QS-008 | covered_by_shared_scenario | Permissionless discretion, frontend/wallet, submitter, and sponsor boundaries are covered. | Exact instruction and UX design remain later work. |
| Observation, deployment, integration, and governance roles | ROLE-014 through ROLE-024 | high | SEC-QS-006; SEC-QS-009 through SEC-QS-012; PRIV-QS-001 through PRIV-QS-009; OPS-QS-001 through OPS-QS-006; GOV-QS-001 through GOV-QS-007 | covered_by_shared_scenario | Operational, deployment, source, adapter, custody, owner, and reviewer influence is covered. | No operational role gains financial authority. |
| Trust zones | ZONE-001 through ZONE-013 | material | BUS-QS-001; SEC-QS-007 through SEC-QS-010; PRIV-QS-001 through PRIV-QS-009; REL-QS-001 through REL-QS-008; OPS-QS-001 through OPS-QS-006 | covered_by_shared_scenario | Every zone participates through its material boundary/failure/privacy scenario. | Zone records remain in the trust model. |
| Private and signing boundaries | TB-001 through TB-004 | critical/high | BUS-QS-001; SEC-QS-007; SEC-QS-008; PRIV-QS-001 through PRIV-QS-006; REL-QS-003; REL-QS-005; USE-QS-002 through USE-QS-004 | covered_by_shared_scenario | Source authentication, intent-only adapters, untrusted frontend, and wallet-byte authorization are covered. | Future integration/signing implementation waits. |
| RPC, party, claim, and authority boundaries | TB-005 through TB-011 | critical/high | SEC-QS-001 through SEC-QS-009; COR-QS-003 through COR-QS-010; REL-QS-002; REL-QS-009; REL-QS-010 | covered_by_shared_scenario | Observation, funding, claim, resolver, administrator, upgrade, and CPI risks are covered. | Exact program enforcement remains later work. |
| Projection, evidence, deployment, sponsor, and migration boundaries | TB-012 through TB-020 | critical/high | SEC-QS-006; SEC-QS-009 through SEC-QS-012; PRIV-QS-003; PRIV-QS-007 through PRIV-QS-009; REL-QS-004 through REL-QS-008; OPS-QS-001 through OPS-QS-006; COMP-QS-005 | covered_by_shared_scenario | Rebuild, evidence, provenance, sponsorship, source isolation, and migration are covered. | Future mechanisms and RPO/RTO remain deferred. |
| Agreement and claim actions | ACTION-001 through ACTION-013 | financial/private effect | SEC-QS-001 through SEC-QS-003; COR-QS-007 through COR-QS-010; PRIV-QS-002; USE-QS-003 | covered_by_shared_scenario | All agreement/claim financial and private-data effects are covered. | Exact states/accounts wait for AIP-3/AIP-4. |
| Administration and policy actions | ACTION-014 through ACTION-020 | financial/governance effect | SEC-QS-003; SEC-QS-004; REL-QS-009; OPS-QS-002; GOV-QS-004 | covered_by_shared_scenario | Administrator non-custody, resolver separation, lifecycle, and governance are covered. | Administrator mechanics remain unresolved. |
| Permissionless actions | ACTION-021 through ACTION-028 | financial/liveness effect | SEC-QS-005; COR-QS-008 through COR-QS-010; REL-QS-006; REL-QS-010 | covered_by_shared_scenario | Deterministic eligibility and zero caller outcome/amount/destination discretion are covered. | Deadline/timeout/cancellation details wait for AIP-3. |
| Observation and reconciliation actions | ACTION-029 through ACTION-032 | derived/user-visible effect | SEC-QS-009; COR-QS-002 through COR-QS-005; REL-QS-002; REL-QS-004; REL-QS-007; REL-QS-008; OPS-QS-003 | covered_by_shared_scenario | Observation non-authority, reconciliation, status, gaps, and rebuild are covered. | Detailed reconciliation waits for AIP-5/AIP-6. |
| Logic, deployment, integration, and governance actions | ACTION-033 through ACTION-040 | logic/private/governance effect | SEC-QS-006; SEC-QS-010 through SEC-QS-012; PRIV-QS-001 through PRIV-QS-009; OPS-QS-001; OPS-QS-005; GOV-QS-001 through GOV-QS-007 | covered_by_shared_scenario | Logic replacement, release provenance, secrets, private data, adapter/source boundaries, and owner authority are covered. | Later decisions remain explicitly assigned. |
| Abuse-case inventory | ABUSE-001 through ABUSE-028 | 13 critical / 13 high / 2 medium | SEC-QS-001 through SEC-QS-012; PRIV-QS-001 through PRIV-QS-009; COR-QS-007 through COR-QS-010; REL-QS-001 through REL-QS-010; GOV-QS-001 through GOV-QS-007 | covered_by_shared_scenario | Every abuse ID is referenced by scenario records and grouped coverage; critical/high coverage is complete. | Shared scenarios combine abuse cases only when authority/control response matches. |
| Material facts | FACT-001 through FACT-038 | material | COR-QS-001 through COR-QS-006; REL-QS-002; OPS-QS-001 through OPS-QS-005; COMP-QS-003 | covered_by_shared_scenario | Authority, version, status, correction, observation, and deployment facts are covered. | Detailed models remain later-owned. |
| Responsibilities | RESP-001 through RESP-018 | material | COR-QS-001; COR-QS-002; REL-QS-001; OPS-QS-006; COMP-QS-005 | covered_by_shared_scenario | All responsibility assignments are covered by authority/non-overwrite/failure/migration scenarios. | No responsibility record is duplicated here. |
| Private/prohibited data | DATA-001 through DATA-018 | privacy critical | PRIV-QS-001 through PRIV-QS-005; PRIV-QS-008; PRIV-QS-009; COMP-QS-004 | covered_by_shared_scenario | All private/prohibited/commitment/nonce/evidence classes have exclusion or later-contract coverage. | AIP-5 owns exact contracts. |
| Settlement and public data | DATA-019 through DATA-043 | financial/public critical | SEC-QS-001 through SEC-QS-009; PRIV-QS-006; COR-QS-003 through COR-QS-010; USE-QS-001 through USE-QS-006 | covered_by_shared_scenario | Financial state, destinations, signing, lifecycle, and public correlation are covered. | Exact accounts/layouts remain deferred. |
| Operational and evidence data | DATA-044 through DATA-049 | high/privacy critical | PRIV-QS-003; PRIV-QS-008; PRIV-QS-009; COR-QS-004; REL-QS-004; REL-QS-008; OPS-QS-003 | covered_by_shared_scenario | Evidence/logging/reconciliation/operational data is covered. | Evidence access and recovery targets remain unresolved. |
| Data-flow inventory | FLOW-001 through FLOW-021 | material | BUS-QS-001; PRIV-QS-001 through PRIV-QS-009; COR-QS-002 through COR-QS-006; REL-QS-001 through REL-QS-008; COMP-QS-004 | covered_by_shared_scenario | All private, public, settlement, observation, reconciliation, and future migration flows receive scenario coverage. | Exact schemas and algorithms remain later-owned. |
| Conflict inventory | CONFLICT-001 through CONFLICT-022 | critical/high/material | COR-QS-003 through COR-QS-006; REL-QS-002; REL-QS-004; REL-QS-007; REL-QS-008; OPS-QS-003; COMP-QS-002 through COMP-QS-005 | covered_by_shared_scenario | Financial/source, observation, history, version, and migration conflicts are covered. | Conflict resolution mechanisms remain later-owned. |
| Accepted `allowed` cells | ACTION-001/ROLE-002; ACTION-002/ROLE-001; ACTION-004/ROLE-002; ACTION-004/ROLE-003; ACTION-005/ROLE-003; ACTION-006/ROLE-001; ACTION-007/ROLE-001; ACTION-008/ROLE-001; ACTION-009/ROLE-009; ACTION-028/ROLE-012; ACTION-029/ROLE-012; ACTION-040/ROLE-021 | accepted authority | SEC-QS-001; SEC-QS-002; SEC-QS-005; COR-QS-008 through COR-QS-010; REL-QS-010; GOV-QS-001 | covered_by_shared_scenario | All 12 accepted cells trace to accepted evidence and scenario/future verification. | Allowed means architecture permission, not implementation. |
| Unresolved financial-authority cells | All unresolved_for_AIP_3, unresolved_for_AIP_4, and unresolved_for_later_governance cells intersecting actions with non-none financial effect | critical/high | SEC-QS-001 through SEC-QS-006; COR-QS-007 through COR-QS-010; REL-QS-009; REL-QS-010; GOV-QS-004 | covered_by_shared_scenario | Each unresolved financial cell retains its matrix value, scenario, and named later owner. | No unresolved cell is converted to allowed or not_applicable. |
| Pending ADR boundary gate | GATE-ADR0006-001 | AIP-2 blocking | BUS-QS-002; COMP-QS-001; COMP-QS-005; GOV-QS-001 | covered | Backend/source boundary decision and consequences are in the AIP-2C packet. | Gate remains unanswered. |
| Pending role-separation gate | GATE-ADR0007-001 | AIP-2 blocking | SEC-QS-002 through SEC-QS-004; SEC-QS-008; GOV-QS-001 | covered | Role separation, negative authority, and controller limitations are in the AIP-2C packet. | Gate remains unanswered. |
| Later MVP gates | GATE-AIP2-SPECS-001; GATE-AIP2-QUALITY-001; GATE-AIP3-001 | AIP-2/AIP-3 blocking | GOV-QS-001 through GOV-QS-006; BUS-QS-005 | covered_by_shared_scenario | Structural acceptance, quality-requirement acceptance, and documentation-only AIP-3 authority remain explicit. | All gates remain unanswered; implementation remains separate. |

### Coverage findings

1. No critical/high protected asset remains uncovered.
2. No critical/high abuse case remains uncovered.
3. No material trust boundary remains uncovered.
4. No affected financial or logic-replacement action remains uncovered.
5. No accepted or unresolved financial-authority cell remains uncovered.
6. Exact timeout results, durations, performance limits, RPO/RTO,
   comprehension thresholds, and production SLOs remain parameterized.
7. `BUS-QS-*`, `SEC-QS-*`, and equivalent identifiers avoid collision
   with existing stakeholder concern IDs.
8. Shared scenarios intentionally combine related sources only where the
   material failure mode and expected response match.
9. Existing structural specifications retain bounded summaries and route
   measures and traceability here.
10. No quality scenario is verification evidence.

Critical/high coverage gaps: **0**. Deferred lower-severity implementation or
measurement work always names its later owner and does not weaken the proposed
architecture rule.

## 20. Residual risks

The following risks remain unresolved. Wording cannot resolve them; each risk
blocks the named work until its owner supplies a decision and evidence.

### Critical

| Risk | What it blocks | Owner |
|---|---|---|
| Retained upgrade authority may replace all program logic. | Upgrade-capable implementation, deployment assurance, and production. | ADR-0017; AIP-4; AIP-6; AIP-7; external security review |
| Every funded state requires a bounded exit, but resolver-timeout behavior remains unresolved. | AIP-3 liveness/terminality acceptance, AIP-4 financial safety, and implementation. | ADR-0010; AIP-3; AIP-4 |

### High

| Risk | What it blocks | Owner |
|---|---|---|
| ADR-0006 remains unaccepted. | AIP-2 closure and authoritative protocol/backend boundary. | GATE-ADR0006-001 / AIP-2C |
| ADR-0007 remains unaccepted. | AIP-2 closure and authoritative role-separation baseline. | GATE-ADR0007-001 / AIP-2C |
| Address inequality cannot prove controller, beneficial-owner, custodian, or resolver independence. | Claims of neutrality/independence and production governance assurance. | AIP-4; AIP-7; external review |
| Administrator powers, rotation, pause, and recovery remain unresolved. | Administrator enforcement, account design, operations, and safe recovery. | ADR-0011; AIP-4; AIP-7 |
| Private-evidence access remains unresolved. | Evidence integration, dispute privacy, retention, and operational review. | AIP-5; AIP-7; external privacy/legal review |
| Wallet and signing-origin trust remain unresolved. | Signing implementation, user assurance, and end-to-end verification. | ADR-0018; AIP-6; user research |
| Release provenance and deployment trust remain unresolved. | Deployment, upgrade, security review, and devnet/production gates. | AIP-6; AIP-7; external security review |
| Newer Solana transaction-format and blockspace activation evidence is conflicting or environment-sensitive. | Normative transaction-format/account/resource limits and feature adoption. | AIP-6 compatibility review |
| No implementation verification exists. | Any claim of implemented, passing, secure, audited, or production-ready behavior. | AIP-3 through AIP-7 and external reviews |

### Medium

| Risk | What it blocks | Owner |
|---|---|---|
| User-comprehension thresholds remain unselected. | Usability acceptance claims. | Project owner and user research |
| RPC/index RPO/RTO remains unselected. | Recovery acceptance and production operations. | AIP-7 |
| Runtime performance and resource limits remain unmeasured. | Performance/compatibility acceptance and implementation readiness. | AIP-6 |
| Production SLOs remain undefined. | Production gate and operating commitments. | Production governance |
| Historical informative documents contain dated status language. | Nothing in AIP-2B.4B; requires careful historical-context reading. | Documentation governance |

### Low

| Risk | What it blocks | Owner |
|---|---|---|
| Duplicated summaries require continued one-source-per-fact discipline. | Unambiguous maintenance if routing drifts. | Documentation governance |

All seven architecture specifications remain proposed and pending AIP-2C.
ADR-0006 and ADR-0007 remain proposed/not_started. AIP-3 and program
implementation remain unauthorized.

## 21. AIP-2C acceptance criteria

### Nine-artifact completion matrix

| Artifact | Proposed authority | Current status | Required owner disposition | Acceptance evidence | Unresolved risks | Permitted later deferrals | Contradiction status | Scenario and fitness coverage | AIP-3 blocking status |
|---|---|---|---|---|---|---|---|---|---|
| [system-context.md](system-context.md) | Context, relationships, system inventory, candidate containers, and failure independence | Proposed; Pending AIP-2C; Implementation authority None | GATE-AIP2-SPECS-001 package disposition | Dated owner record naming reviewed revision | Later container and integration detail | Exact states, accounts, technology, integration, operations | None identified among accepted inputs | BUS-QS-001; REL-QS-001; FIT-017; FIT-021; FIT-027 | Blocks until package disposition |
| [stakeholders-and-concerns.md](stakeholders-and-concerns.md) | Stakeholders, powers/prohibitions, and concern categories | Proposed; Pending AIP-2C; Implementation authority None | GATE-AIP2-SPECS-001 package disposition | Dated owner record naming reviewed revision | Audience validation and human/controller evidence | User research, legal review, operational governance | None identified among accepted inputs | All categories; FIT-016; FIT-027; FIT-039 | Blocks until package disposition |
| [source-of-truth-matrix.md](source-of-truth-matrix.md) | Facts, responsibilities, lifecycle authority, finality, conflicts, and reconciliation | Proposed; Pending AIP-2C; Implementation authority None | GATE-AIP2-SPECS-001 package disposition | Dated owner record naming reviewed revision | Detailed reconciliation, versions, timeout/liveness | AIP-3 states; AIP-5 contracts; AIP-6 implementation | None identified among accepted inputs | COR-QS-001 through COR-QS-006; REL-QS-001 through REL-QS-008; FIT-005; FIT-006; FIT-028 | Blocks authoritative state-model inputs until disposition |
| [onchain-offchain-boundary.md](onchain-offchain-boundary.md) | Data classifications, flows, exposure, logging, fixtures, and retention | Proposed; Pending AIP-2C; Implementation authority None | GATE-AIP2-SPECS-001 package disposition | Dated owner record naming reviewed revision | Commitment/nonce design, evidence access, adapter schema | AIP-5 contracts/privacy; AIP-6 implementation; AIP-7 operations | None identified among accepted inputs | PRIV-QS-001 through PRIV-QS-009; COMP-QS-004; FIT-018 through FIT-021; FIT-033; FIT-034 | Blocks authoritative privacy/data input until disposition |
| [trust-model.md](trust-model.md) | Assets, zones, boundaries, assumptions, superusers, abuse cases, and residual risks | Proposed; Pending AIP-2C; Implementation authority None | GATE-AIP2-SPECS-001 package disposition | Dated owner record naming reviewed revision | Upgrade/controller/resolver/evidence/wallet/deployment trust | AIP-3 through AIP-7 and external reviews | None identified among accepted inputs | SEC-QS-001 through SEC-QS-012; REL-QS-009; FIT-016; FIT-017; FIT-038; FIT-040 | Blocks accepted threat/authority baseline until disposition |
| [authority-matrix.md](authority-matrix.md) | Logical roles, actions, permission cells, negative authority, overlap, discretion, and lifecycle | Proposed; Pending AIP-2C; Implementation authority None | GATE-AIP2-SPECS-001 package disposition plus ADR-0007 disposition | Dated owner record naming reviewed revision and ADR outcome | Exact signer/account enforcement and unresolved authority cells | AIP-3; AIP-4; AIP-7 governance | None identified among accepted inputs | SEC-QS-001 through SEC-QS-006; COR-QS-007 through COR-QS-010; FIT-007 through FIT-015; FIT-031; FIT-032 | Blocks exact authorization model until dispositions |
| quality-attribute-scenarios.md | Quality vocabulary, proposed scenarios/measures, fitness functions, traceability, coverage, completion criteria, and proposed gates | Proposed; Pending AIP-2C; Implementation authority None; Verification not_executed | GATE-AIP2-QUALITY-001 | Dated owner record accepting requirements, not verification | Fifteen parameters and all future implementation/assurance evidence | AIP-3 through AIP-7; user research; external reviews; production | None identified among accepted inputs | BUS-QS-001 through PERF-QS-006; FIT-001 through FIT-040 | Blocks quality-requirement baseline until disposition |
| [ADR-0006](../decisions/ADR-0006-protocol-and-backend-boundary.md) | Decision history for protocol/backend responsibility boundary | proposed / not_started | GATE-ADR0006-001 | Exact owner gate response and dated decision record | Boundary option remains unaccepted | Detailed contracts, conformance, technology, migration | None identified among accepted inputs | BUS-QS-002; COMP-QS-001; COMP-QS-005; FIT-015; FIT-021; FIT-030 | Blocks AIP-2 closure and authoritative AIP-3 boundary input |
| [ADR-0007](../decisions/ADR-0007-role-separation.md) | Decision history for address-level role separation and authority limits | proposed / not_started | GATE-ADR0007-001 | Exact owner gate response and dated decision record | Role option and controller overlap remain unaccepted | Exact enforcement in AIP-3; governance in AIP-4/AIP-7 | None identified among accepted inputs | SEC-QS-001 through SEC-QS-006; FIT-007 through FIT-014; FIT-030; FIT-031 | Blocks AIP-2 closure and authoritative AIP-3 role input |

### Seventeen AIP-2 closure conditions

AIP-2 may close only when all of the following are true:

1. All required stakeholders and material concerns are represented.
2. Every material fact has one authority at each named lifecycle point.
3. Every supporting or derived system has explicitly bounded authority.
4. Private service truth and public financial settlement truth remain separated.
5. Every protected role/action cell is classified.
6. Every unilateral fund-movement and logic-replacement risk is visible.
7. Every trust boundary identifies authentication, authorization, failure, and residual risk.
8. Every critical/high architecture risk has measurable scenario coverage.
9. Every quality scenario has a future verification owner.
10. No scenario is falsely represented as verified.
11. ADR-0006 receives an explicit owner disposition.
12. ADR-0007 receives an explicit owner disposition.
13. All seven architecture specifications receive an explicit owner disposition.
14. No unresolved contradiction remains among accepted inputs.
15. Exact states, deadlines, accounts, custody, commitments, technology, and operations remain assigned to later phases rather than silently decided.
16. The owner explicitly authorizes or blocks AIP-3 documentation.
17. Program implementation remains separately unauthorized.

### Proposed AIP-2C owner gate package

No gate below is answered. The package uses separate ADR decisions, one
structural-specification package disposition, one quality-requirement
disposition, and one documentation-only next-phase authorization.

#### Existing ADR-0006 gate

```text
GATE-ADR0006-001: ACCEPT_OPTION_2
GATE-ADR0006-001: REJECT
GATE-ADR0006-001: DEFER
GATE-ADR0006-001: AMEND: <complete replacement boundary>
```

Current status: **Pending owner response**.

#### Existing ADR-0007 gate

```text
GATE-ADR0007-001: ACCEPT_OPTION_2
GATE-ADR0007-001: REJECT
GATE-ADR0007-001: DEFER
GATE-ADR0007-001: AMEND: <complete replacement role model>
```

Current status: **Pending owner response**.

#### Structural specification package

The package covers exactly `system-context.md`,
`stakeholders-and-concerns.md`, `source-of-truth-matrix.md`,
`onchain-offchain-boundary.md`, `trust-model.md`, and
`authority-matrix.md`.

```text
GATE-AIP2-SPECS-001: ACCEPT_AS_REVIEWED
GATE-AIP2-SPECS-001: REJECT
GATE-AIP2-SPECS-001: DEFER
GATE-AIP2-SPECS-001: AMEND: <complete amendments>
```

Current status: **Pending owner response**.

#### Quality requirements

```text
GATE-AIP2-QUALITY-001: ACCEPT_AS_REQUIREMENTS
GATE-AIP2-QUALITY-001: REJECT
GATE-AIP2-QUALITY-001: DEFER
GATE-AIP2-QUALITY-001: AMEND: <complete amendments>
```

Current status: **Pending owner response**.

Acceptance means acceptance as requirements for later verification. It does
not mean that a scenario or fitness function has passed.

#### AIP-3 documentation authorization

```text
GATE-AIP3-001: AUTHORIZE_DOCUMENTATION_ONLY
GATE-AIP3-001: DO_NOT_AUTHORIZE
GATE-AIP3-001: DEFER
```

Current status: **Pending owner response**.

Even `AUTHORIZE_DOCUMENTATION_ONLY` would not authorize tool installation,
manifests, source code, tests, builds, wallets, keys, transactions, deployment,
or implementation.

## 22. Sources and references

### Repository source hierarchy

1. Accepted owner-decision record — `ACCEPTED_DECISION`.
2. Accepted product contract, MVP/non-goals, and terminology — `ACCEPTED_REQUIREMENT`.
3. Accepted ADRs — `ACCEPTED_DECISION`.
4. Repository and architecture governance — `REPOSITORY_GOVERNANCE`.
5. Proposed AIP-2 structural specifications — `PROPOSED_ARCHITECTURE`.
6. Proposed ADR-0006 and ADR-0007 — `PROPOSED_ARCHITECTURE` as pending decision inputs.
7. Informative repository research — source facts retain their documented classification.
8. AIP-2B.4A official-source registry — `EXTERNAL_SOURCE_FACT`.
9. Explicit architectural inference — `INFERENCE`.
10. This scenario/fitness catalogue — `RECOMMENDATION` until AIP-2C.
11. Unresolved claims or values — `UNKNOWN` and a named owner/parameter.

A source capability is not a BumpBox control, proposed architecture is not an
accepted decision, a scenario is not implementation, and a static documentation
check is not program verification.

### Later-phase allocation

| Owner | Deferred work |
|---|---|
| AIP-3 | Exact agreement/claim states and transitions; instruction authority, signers, and accounts; deadline inequalities; cancellation; resolver timeout/liveness; permissionless eligibility; terminality; state-model and authorization-negative tests. |
| AIP-4 | Token/mint policy; vault/account model; controlled-liability equations; funding; payout/refund accounting; surplus; rent/closure; pause; administrator mechanics; upgrade governance; account/event versioning; financial property tests. |
| AIP-5 | Source authentication; adapter schema; source/event identifiers; revisions; idempotency; commitments; nonce policy; private-evidence access; privacy threat model; event identity; detailed reconciliation contract. |
| AIP-6 | Framework/toolchain/workspace; client generation; wallet/signing and preview; RPC/indexer implementation; deployment verification and artifact provenance; resource/contention measurement; integration and E2E tests. |
| AIP-7 | Operational key custody; monitoring; incident response; authority-loss exercises; release authorization; external reviews; devnet/production gates; final implementation authorization. |
| User research | Comprehension protocol/threshold; challenge-policy understanding; resolver trust; wallet friction. |
| External review | Independent security, privacy, and legal reviews with explicit scope and owner disposition. |
| Production only | Production SLOs, mainnet, real funds, production release, and production implementation authorization. |

### AIP-2B.4A external-source registry

The sources below were reused from the AIP-2B.4A discovery registry. Their
original access date is 2026-08-29. **No external source was re-accessed during
AIP-2B.4B**, so this table does not claim a new access or immutable revision.
Numeric and activation-dependent criteria remain parameterized.

| ID | Title / publisher / official URL | Original access | AIP-2B.4B access | Supported use | Limitation or conflict | Affected scenarios | Affected fitness functions | Review trigger |
|---|---|---|---|---|---|---|---|---|
| EXT-SOL-001 | [Transaction Structure](https://solana.com/docs/core/transactions/transaction-structure) — Solana | 2026-08-29 | Not re-accessed | Transaction format, signatures, account metadata | Activation of newer formats remains environment-sensitive | PERF-QS-001; COMP-QS-007 | FIT-035 | AIP-6 environment/feature selection or source change |
| EXT-SOL-002 | [Core Concepts](https://solana.com/docs/core) — Solana | 2026-08-29 | Not re-accessed | Accounts, ownership, transactions, fees, CPI | Platform fact, not a BumpBox control | PERF-QS-001; PERF-QS-004; PERF-QS-005 | FIT-035 | AIP-4 account design or AIP-6 runtime selection |
| EXT-SOL-003 | [Compute Budget](https://solana.com/docs/core/fees/compute-budget) — Solana | 2026-08-29 | Not re-accessed | Compute is bounded | Numeric values must be refreshed | PERF-QS-002 | FIT-035 | AIP-6 measurement/runtime change |
| EXT-SOL-004 | [Fees](https://solana.com/docs/core/fees) — Solana | 2026-08-29 | Not re-accessed | Base and priority fee model | Environment-sensitive; no fee target | PERF-QS-006 | FIT-035; FIT-036 | AIP-6 transaction-flow measurement |
| EXT-SOL-005 | [Solana Changelog, August 13, 2026](https://solana.com/news/solana-changelog-august-13-2026) — Solana | 2026-08-29 | Not re-accessed | Reports transaction/blockspace changes | CONFLICTING_OFFICIAL_EVIDENCE with “upcoming” wording elsewhere | PERF-QS-001; PERF-QS-006; COMP-QS-007 | FIT-029; FIT-035 | AIP-6 activation/compatibility investigation |
| EXT-SOL-006 | [Deploying Programs](https://solana.com/docs/programs/deploying) — Solana | 2026-08-29 | Not re-accessed | Upgrade/transfer/revoke authority capability | Governance remains undecided | SEC-QS-006; OPS-QS-001; OPS-QS-005; GOV-QS-004 | FIT-037; FIT-038; FIT-040 | ADR-0017/AIP-4 and AIP-6 deployment review |
| EXT-SOL-007 | [Program Execution](https://solana.com/docs/core/programs/program-execution) — Solana | 2026-08-29 | Not re-accessed | Runtime signer/writable/accounting enforcement | Runtime enforcement is not product authorization | SEC-QS-008; PERF-QS-004 | FIT-031; FIT-035 | AIP-3 instruction and AIP-4 account design |
| EXT-SOL-008 | [Program Limitations](https://solana.com/docs/programs/limitations) — Solana | 2026-08-29 | Not re-accessed | Deterministic constrained execution | No accepted numeric target | PERF-QS-002; PERF-QS-003 | FIT-035 | AIP-6 runtime measurement |
| EXT-SOL-009 | [sendTransaction](https://solana.com/docs/rpc/http/sendtransaction) — Solana | 2026-08-29 | Not re-accessed | RPC acceptance is not processing/finality | No retry policy selected | COR-QS-003; REL-QS-002; USE-QS-008; PERF-QS-006 | FIT-028; FIT-036; FIT-038 | AIP-6 submission/status design |
| EXT-SOL-010 | [getLatestBlockhash](https://solana.com/docs/rpc/http/getlatestblockhash) — Solana | 2026-08-29 | Not re-accessed | Last-valid block height | No duration may be inferred | USE-QS-008; PERF-QS-006 | FIT-029; FIT-036 | AIP-6 BLOCKHASH_VALIDITY_POLICY review |
| EXT-SOL-011 | [getSignatureStatuses](https://solana.com/docs/rpc/http/getsignaturestatuses) — Solana | 2026-08-29 | Not re-accessed | Status may be absent | RPC remains observational | SEC-QS-009; COR-QS-003; REL-QS-002; PERF-QS-006 | FIT-015; FIT-028; FIT-038 | AIP-6 RPC integration review |
| EXT-SOL-012 | [blockSubscribe](https://solana.com/docs/rpc/websocket/blocksubscribe) — Solana | 2026-08-29 | Not re-accessed | Subscription is not durable history | Provider behavior varies | COR-QS-004; REL-QS-004; REL-QS-008 | FIT-028; FIT-038 | AIP-5 reconciliation/AIP-6 indexer design |
| EXT-SOL-013 | [RPC JSON Structures](https://solana.com/docs/rpc/json-structures) — Solana | 2026-08-29 | Not re-accessed | Signer, writable, and version fields | Feature activation must be checked | PERF-QS-001; PERF-QS-006; COMP-QS-007 | FIT-029; FIT-035 | AIP-6 selected-environment verification |
| EXT-SOL-014 | [SPL Token Basics](https://solana.com/docs/tokens/basics) — Solana | 2026-08-29 | Not re-accessed | Token owner/delegate semantics | No custody design selected | COR-QS-007 through COR-QS-010; SEC-QS-008 | FIT-032 | AIP-4 token/custody model |
| EXT-SOL-015 | [getMinimumBalanceForRentExemption](https://solana.com/docs/rpc/http/getminimumbalanceforrentexemption) — Solana | 2026-08-29 | Not re-accessed | Rent depends on data length/current environment | No account layout exists | PERF-QS-005; COR-QS-007; COR-QS-010 | FIT-032; FIT-035 | AIP-4 layout then AIP-6 measurement |
| EXT-SOL-016 | [Clusters and Endpoints](https://solana.com/docs/references/clusters) — Solana | 2026-08-29 | Not re-accessed | Endpoint behavior/limits are mutable | No vendor or production SLO selected | BUS-QS-003; REL-QS-002; GOV-QS-006; PERF-QS-001 | FIT-025; FIT-029; FIT-035; FIT-040 | AIP-6 environment or AIP-7 production gate |
| EXT-SOL-017 | [Anza wallet signer interface](https://github.com/anza-xyz/wallet-adapter/blob/master/packages/core/base/src/signer.ts) — Anza | 2026-08-29 | Not re-accessed | Wallet signing/version capability | Mutable source; pin during AIP-6 | SEC-QS-007; SEC-QS-008; USE-QS-002 through USE-QS-004 | FIT-036 | AIP-6 wallet/toolchain selection |

The newer transaction-format and blockspace activation question remains
`CONFLICTING_OFFICIAL_EVIDENCE`. Dependent criteria use
TRANSACTION_FORMAT_LIMITS_ACTIVE and ACCOUNT_LOCK_LIMIT_ACTIVE. No
transaction-v1 dependency, remembered network limit, framework, vendor, or
future feature is selected.
