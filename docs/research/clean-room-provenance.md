# Clean-Room Provenance

## Policy

BumpBox requirements are independently derived from BumpBox's product
model, stated constraints, and owner decisions. This repository must preserve a
clear chain from those requirements to original architecture, specifications,
implementation, and tests.

## License status

The repository is publicly visible and licensed under Apache License 2.0
through the root [`LICENSE`](../../LICENSE), following accepted and implemented
ADR-0023. Project-specific legal review remains absent. Third-party material,
BumpBox branding, and private material remain outside that repository license
scope unless separately and lawfully stated.

Comparable projects may be studied only through public material and only for:

- architecture patterns;
- interoperability expectations;
- security practices; and
- evidence-based differentiation.

No source code, prose, diagrams, tests, schemas, or branding may be copied from
a comparable project. Observing a pattern does not authorize reproducing its
expression or implementation.

Public standards may be adopted with attribution. Official Solana examples may
be used only as understood and attributed technical references; they are not a
source for copying an implementation into this repository.

Agents MUST NOT access LuKul source code, databases, production systems,
origins, secrets, customer records, private identifiers, or private service data
in this repository or during the MVP. Those materials may never enter this
repository or its research process. Any future LuKul bridge work requires a
separate owner-authorized integration phase, a sanitized asynchronous interface,
a separate security review, and an explicit boundary that keeps LuKul
independently usable. This policy authorizes no current LuKul access.

## Future research record

Each prior-art or interoperability research artifact MUST record:

| Field | Required content |
| --- | --- |
| Source | Title, public URL, publisher or maintainer, and access date |
| Observation | A concise factual observation in original wording |
| Adopted concept | The abstract concept adopted, attribution, and why it fits BumpBox |
| Rejected concept | What was rejected and the independent reason |
| Independent decision | The BumpBox-specific conclusion and governing ADR or open question |
| Provenance check | Confirmation that no protected expression or private material was copied |

Research MUST separate observed facts from inference and recommendation. Novelty
or differentiation language remains blocked until the relevant prior-art review
and owner decision are complete.

## Historical-name scope for earlier dated records

The AIP-1B.1 and AIP-1B.2 records below preserve BumpEnclave only as the
historical working name used when those records were written. BumpBox is the
current project and repository name under accepted ADR-0022. The historical
wording does not make BumpEnclave a current product reference.

## AIP-1B.1 research record — 2026-08-27

- **Sprint:** AIP-1B.1 — Reference-Kernel Conformance and Prior-Art Gate.
- **Research date:** 2026-08-27.
- **Comparables examined:** Trustless Work, Covenant, AgenC, Nebulon, Solana
  Foundation Escrow, Solana Subscriptions and Allowances, and Worqen.
- **Evidence types examined:** Official product pages; repository metadata;
  immutable README, architecture, state-machine, security, audit-status,
  license, deployment, release, and published IDL/interface artifacts; and
  bounded finalized public Solana account lookups.
- **Implementation-source boundary:** No external Rust handler, account-
  validation implementation, test source, or application source was inspected.
- **Repository access:** No external repository was cloned and no repository
  archive was downloaded.
- **Copying boundary:** No external code, prose, diagram, schema, test, or
  branding was copied. Research conclusions and tables were independently
  written. Exact field/account/instruction names were reproduced only where
  necessary to compare a public interface.
- **Exact technical identifiers reproduced:** Public program and ProgramData
  addresses; transaction/deployment slots where relevant; version numbers;
  license identifiers; immutable commit and release identifiers; published
  binary hashes; and interface identifiers such as `create_job`,
  `finalize_payment`, `platform_authority`, `HourlyInvoice`, `JobEscrow`, and
  `SubscriptionAuthority`.
- **Private-material boundary:** No LuKul access occurred and no private source
  data, identifier, service record, customer information, or credential entered
  the research.
- **Clean-room reviewer statement:** The AIP-1B.1 artifacts distinguish source-
  supported fact, source claim, conflicting source claim, chain observation,
  inference, recommendation, and unknown. Similarity is used only to test scope
  and backend fit; it is not used as an implementation blueprint or novelty
  claim.
- **Unresolved evidence gaps:** Worqen's immutable current interface/source-to-
  mainnet mapping and authority custody; Covenant's license and dispute-liveness
  status; Trustless Work's current Solana deployment; Nebulon's public
  interface/license/deployment; and several comparables' surplus and resolver
  limits.

Independent implementation of an abstract concept is permitted only after all
of the following occur:

1. BumpEnclave requirements are independently documented in authoritative
   specifications.
2. The project owner changes the governing ADR to an accepting disposition.
3. A later bounded implementation prompt is derived from those BumpEnclave
   specifications.
4. Comparable implementation source is not used as a coding reference.

AIP-1B.1 satisfies none of the implementation-authorization conditions by
itself.

## AIP-1B.2 product-contract record — 2026-08-27

- **Sprint:** AIP-1B.2 — Proposed Product Contract and Target-Cohort Baseline.
- **Date:** 2026-08-27.
- **Repository evidence used:** Repository and documentation governance;
  ADR-0000, ADR-0001, and ADR-0021; the decision register and open questions;
  the clean-room policy; and the committed prior-art, settlement-backend
  conformance, and differentiation research.
- **Owner directives used:** Independent utility without LuKul; the strict LuKul
  boundary; provisional positioning; candidate scope differentiation; proposed
  MVP constraints; and the bounded first implementation slice.
- **Founder-supplied evidence used:** The estimate that fewer than 10% of current
  LuKul users would accept wallet friction, perhaps approximately two users. It
  remains classified as founder-supplied evidence rather than representative
  market validation.
- **External research boundary:** No new competitor, product, Solana, legal,
  branding, or market research was performed. Prior-art conclusions link to the
  committed research record rather than repeating external sources.
- **Implementation-source boundary:** No competitor implementation source was
  inspected.
- **Repository access:** No external repository was cloned or downloaded.
- **Copying boundary:** No external prose, code, diagram, schema, test, or
  branding was copied. The product documents were independently written from
  BumpEnclave classifications, owner directives, and committed repository
  conclusions.
- **Private-material boundary:** No LuKul material, private source-system data,
  customer record, identity, service content, or credential was accessed.
- **Discovery integrity:** No interview was conducted, simulated, inferred, or
  fabricated. Proposed participant counts, questions, and adoption thresholds
  are future discovery recommendations, not results.
- **Decision status:** All product requirements, target-cohort recommendations,
  and reference-kernel choices remain proposed or open. This record grants no
  implementation authority.
- **Unresolved product-evidence gaps:** Initial product-discovery cohort; problem
  frequency; wallet comprehension and completion; resolver-trust acceptance;
  challenge-window usability; comparative value against conventional payment
  methods; repeat-use intent; willingness to pay; legal and security review; and
  minimum evidence required for any future validation language.

## AIP-1B.2R branding-alignment record - 2026-08-27

- **Sprint:** AIP-1B.2R.
- **Date:** 2026-08-27.
- **Owner decision:** The project owner explicitly adopted BumpBox as the
  current project and repository name for the prototype and architecture phase.
- **Local folder:** The local folder was renamed to
  `C:\dev\Projects\BumpBox`.
- **GitHub repository:** The GitHub repository was renamed to
  `MilosK88/BumpBox`.
- **Origin URL:** The repository origin was updated to
  `https://github.com/MilosK88/BumpBox.git`.
- **History preservation:** No Git history was rewritten.
- **Historical names:** BumpEnclave is retained only as the explicitly labelled
  former repository working name. ServiceProof is retained only as the
  explicitly labelled original architecture codename and historical source
  context.
- **Research boundary:** No competitor research was performed during this
  sprint.
- **Private-material boundary:** No LuKul material was accessed.
- **Implementation boundary:** No source code was created and no implementation
  was authorized.
- **Decision boundary:** No protocol decision was accepted. ADR-0000, ADR-0001,
  and ADR-0021 remain proposed; the product contract and target cohort remain
  unaccepted.
- **Naming limitation:** No legal, trademark, package-registry, domain,
  social-handle, exclusivity, or market name-clearance claim was made.
- **Component naming:** Package Vault remains a provisional component codename.

## AIP-1B.3 owner-decision and entry-gate record — 2026-08-27

- **Sprint:** AIP-1B.3.
- **Date:** 2026-08-27.
- **Repository evidence used:** All 25 tracked files at source commit
  `197224b9f6e439bd459b5ef0d302fd395b03eccc`, including governance, proposed
  product documents, ADR history, open questions, prior-art evidence,
  settlement-backend conformance, differentiation analysis, and clean-room
  provenance.
- **Limited official license evidence used:** The Apache Software Foundation's
  Apache License 2.0 text, the Open Source Initiative's Apache-2.0 and MIT
  license pages, and GitHub's repository-licensing guidance, all accessed
  2026-08-27. Supported conclusions and limitations are recorded in ADR-0023.
- **Research boundary:** No new prior-art or competitor research was performed.
- **Implementation-source boundary:** No competitor implementation was
  inspected.
- **Repository access:** No external repository was cloned or downloaded.
- **Private-material boundary:** No LuKul material was accessed.
- **Discovery integrity:** No product interview was conducted, simulated, or
  fabricated.
- **Decision boundary:** No owner decision was accepted. Every new owner gate
  remains pending, and ADR-0023 remains proposed.
- **Implementation boundary:** No code or manifest was created and no
  implementation was authorized.
- **Independent authorship:** The decision packet, AIP-2 entry gate, and license
  ADR were independently written from the permitted repository and official
  source evidence; no external prose or implementation expression was copied.
- **Phase boundary:** AIP-2 remains unauthorized pending an explicit owner
  response and a later authorized decision-recording and realization sprint.

## AIP-1B.3D owner-decision realization record — 2026-08-27

- **Sprint:** AIP-1B.3D.
- **Date:** 2026-08-27.
- **Exact owner responses:**

  ```text
  GATE-POSITION-001: ACCEPT
  GATE-PRODUCT-001: ACCEPT
  GATE-KERNEL-001: OPTION_2
  GATE-AUDIENCE-001: TWO_LAYER_AUDIENCE
  GATE-LUKUL-001: ACCEPT
  GATE-ROLE-001: ACCEPT_RECOMMENDED
  GATE-LICENSE-001: APACHE_2_0
  GATE-AIP2-001: AUTHORIZE_AFTER_GATE_PASS
  ```

- **Positioning decision:** ADR-0000 was accepted and is designed at the product-
  positioning level.
- **Reference-kernel decision:** ADR-0021 was accepted; realization has not
  started, Package Vault remains provisional, and no implementation is
  authorized.
- **License decision:** ADR-0023 was accepted with Apache License 2.0 selected;
  realization has not started and no `LICENSE` or `NOTICE` file was created.
- **Product decision:** The product contract, MVP/non-goals, and terminology
  were accepted as normative inputs for AIP-2.
- **Audience decision:** The two-layer audience was accepted for architecture
  use only; market validation remains not established.
- **LuKul decision:** LuKul isolation was accepted as a binding architecture
  boundary. No LuKul access or adapter was authorized or performed.
- **Role decision:** The recommended role relationships were accepted at
  address level for AIP-2. Instruction enforcement remains unresolved.
- **Phase decision:** AIP-2 documentation was authorized. AIP-2 content was not
  created, AIP-3 remains unauthorized, and program implementation remains
  unauthorized.
- **Implementation boundary:** No source code, manifest, lockfile, test,
  workflow, deployment artifact, account design, state-machine rule, deadline,
  token-custody design, or implementation authorization was created.
- **Tool and network boundary:** No tool was installed and no Solana command,
  deployment, wallet, token, or transaction was run or created.
- **Research boundary:** No new prior-art research was performed, no competitor
  implementation was inspected, and no external repository was cloned.
- **Private-material boundary:** No LuKul material, customer data, private
  identifier, credential, or secret was accessed.
- **History preservation:** No Git history was rewritten.

## AIP-1B.4A Apache-2.0 realization record — 2026-08-27

- **Sprint:** AIP-1B.4A.
- **Date:** 2026-08-27.
- **License realization:** The accepted Apache License 2.0 decision was realized
  through the root [`LICENSE`](../../LICENSE).
- **Official source:**
  https://www.apache.org/licenses/LICENSE-2.0.txt
- **License SHA-256:**
  `cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30`.
- **Exact-text verification:** The repository artifact was compared byte for
  byte with the official source after LF normalization and ensuring exactly one
  final newline.
- **Wording boundary:** No custom license wording, project preamble, copyright
  line, trademark statement, or notice section was inserted into `LICENSE`.
- **NOTICE decision:** No root `NOTICE` was created. The current repository
  contains project-authored documentation and no incorporated third-party
  source or existing upstream `NOTICE` file known to require preservation in a
  root `NOTICE` artifact. This present-state conclusion must be reassessed when
  dependencies, generated artifacts, copied assets, or external contributions
  are introduced.
- **Third-party boundary:** No third-party source was added and no third-party
  material was relicensed.
- **Contribution boundary:** No contribution policy was added and no outside
  contribution invitation was made.
- **Implementation boundary:** No source code, manifest, lockfile, test,
  workflow, deployment artifact, or implementation authorization was created.
- **Tool and network boundary:** No tool was installed and no Solana command,
  deployment, wallet, token, or transaction was run or created.
- **Private-material boundary:** No LuKul material, customer data, private
  identifier, credential, or secret was accessed.
- **Research boundary:** No competitor implementation was accessed and no new
  prior-art research was performed.
- **History preservation:** No Git history was rewritten.
- **Phase boundary:** AIP-1 closeout was prepared, AIP-2 documentation remains
  authorized, and program implementation remains blocked.

## AIP-2B.1 system-context and stakeholder record — 2026-08-28

- **Sprint:** AIP-2B.1.
- **Date:** 2026-08-28.
- **Integrated baseline:** Work began from integrated `main` commit
  `8cb9c9543e36de4531c25d58f8bd4ca02d7ba92f` after the complete repository
  preflight passed.
- **Architecture artifacts:** Proposed system-context and stakeholder-and-
  concern specifications were independently created from accepted repository
  inputs. Neither artifact is owner-accepted and neither authorizes
  implementation.
- **Repository evidence used:** The accepted product contract, MVP/non-goals,
  terminology, owner decision record, accepted ADR-0000, accepted ADR-0021,
  accepted ADR-0022, passed AIP-2 entry gate, architecture standard, and the
  complete integrated repository were read before writing. Dated prior-art,
  differentiation, and backend-conformance documents were used only as
  informative evidence, not as current decision-status authority.
- **External-source boundary:** No new external source was accessed because no
  additional platform fact was required for this context-level sprint.
- **Research boundary:** No competitor research was performed, no competitor
  implementation was inspected, and no external repository was cloned or
  downloaded.
- **Independent-authorship boundary:** No external prose, diagram, schema,
  source code, or test was copied. The Mermaid context view and architecture
  tables were independently authored from BumpBox requirements.
- **Private-material boundary:** No LuKul access occurred and no private LuKul,
  customer, source-system, service, identity, credential, or secret material
  entered the work.
- **Traceability correction:** PRD-027 received the authorized non-substantive
  correction removing resolved OQ-LICENSE-001 as a blocker. ADR-0023 and the
  Apache-2.0 realization are recorded accurately; no product requirement
  semantics changed and no other PRD changed.
- **Decision boundary:** No ADR was created or accepted. ADR-0006 and ADR-0007
  remain uncreated, and both new architecture specifications remain proposed
  pending AIP-2C owner review.
- **Design boundary:** No exact state, deadline, resolver timeout, account, PDA,
  token, custody, commitment, instruction, or implementation specification was
  created.
- **Implementation boundary:** No source code, manifest, lockfile, test,
  workflow, deployment artifact, build, or implementation authorization was
  created.
- **Tool and network boundary:** No tool was installed and no Solana command,
  wallet, keypair, mint, deployment, or transaction was run or created.
- **Git boundary:** The one authorized local documentation branch was created.
  No commit or push occurred.
- **Phase boundary:** AIP-2B.2 did not begin and program implementation remains
  unauthorized.

## AIP-2B.2B responsibility and data-boundary record — 2026-08-28

- **Sprint:** AIP-2B.2B.
- **Date:** 2026-08-28.
- **Source baseline:** Work began from branch
  `docs/aip-2b1-system-context` at
  `488feb314aa565329221f7ef46e592fbc95b8487` after the complete preflight
  passed.
- **Artifacts created:** Proposed source-of-truth, on-chain/off-chain, and
  ADR-0006 documents were independently authored. ADR-0006 remains proposed,
  its realization is not started, and AIP-2C owner review remains pending.
- **Bounded alignment:** Exactly nine existing documentation files were updated
  for current-phase wording, indexes, authority-routing links, the historical
  entry-gate progress note, the ADR-0006 register row, OQ-BOUNDARY-001, and this
  append-only provenance record.
- **Repository evidence used:** Accepted product and owner inputs, accepted
  ADRs, governance documents, and all 32 starting repository files were read.
  The AIP-2B.1 context and stakeholder specifications were used only as
  proposed architecture. Dated research remained informative.
- **Official-source boundary:** No external source was re-accessed during this
  sprint. Platform facts were limited to the official EXT-001 through EXT-017
  registry established by the strict read-only AIP-2B.2A discovery; each new
  document states the affected conclusions and limitations.
- **Research boundary:** No competitor research or competitor implementation
  inspection occurred. No external repository was cloned and no archive was
  downloaded.
- **Independent-authorship boundary:** No external prose, diagram, schema,
  source code, or test was copied.
- **Private-material boundary:** No LuKul access occurred, and no private,
  customer, service, identity, credential, or secret data entered the work.
- **Design boundary:** No state machine, deadline, resolver timeout, signer or
  instruction constraint, account, PDA, token-custody or accounting design,
  commitment encoding, adapter schema, idempotency algorithm, or technology
  selection was created.
- **Decision boundary:** ADR-0006 is proposed and unanswered. No owner response
  was inferred. ADR-0007 was not created, AIP-2B.3 did not begin, and no later
  decision was accepted.
- **Implementation boundary:** No source code, manifest, lockfile, test,
  workflow, deployment artifact, build, or implementation authorization was
  created.
- **Tool and network boundary:** No tool was installed and no Solana command,
  wallet, keypair, mint, deployment, or transaction was run or created.
- **Git boundary:** The one authorized local documentation branch was created.
  No commit or push occurred.
- **Phase boundary:** Program implementation remains unauthorized.

## AIP-2B.2C-R2 ADR-metadata governance normalization record — 2026-08-28

- **Sprint:** AIP-2B.2C-R2.
- **Date:** 2026-08-28.
- **Metadata finding:** A review discovered a mixed ADR metadata convention.
  Accepted ADR-0023 and staged ADR-0006 used the list-valued `deciders` key,
  while the ADR template used the deprecated `decision_owner` key.
- **Owner governance decision:** The project owner explicitly selected `id`
  and list-valued `deciders` as the canonical schema for new ADRs, with
  `project-owner` as the current canonical owner identifier.
- **Governance normalization:** The ADR template and governance guide were
  normalized to the canonical schema.
- **ADR-0006 boundary:** ADR-0006 content and status were not changed by the
  metadata normalization; it remains proposed and not started.
- **Historical boundary:** No historical ADR was rewritten.
- **Decision boundary:** No architecture decision was accepted.
- **Private-material boundary:** No private data or LuKul access occurred.
- **Implementation boundary:** No source code, manifest, test, tool
  installation, or Solana operation occurred.
- **Phase boundary:** Program implementation remained unauthorized.

## AIP-2B.3B trust-and-authority documentation record — 2026-08-29

- **Sprint:** AIP-2B.3B.
- **Date:** 2026-08-29.
- **Source:** `docs/aip-2b2-responsibility-boundary` at
  `7f32691826820c7ea509e703b4542333a4f7ec0d`.
- **Local write branch:** `docs/aip-2b3-trust-authority`; the branch was not
  pushed.
- **Artifact scope:** Three proposed files were created: the trust model, the
  complete authority matrix, and proposed ADR-0007. Exactly ten existing
  documentation files received bounded routing, register, open-question, or
  append-only provenance updates.
- **Repository evidence used:** Accepted owner decisions, accepted product
  specifications, accepted ADRs, repository governance, and all 35 starting
  repository files were read. Proposed AIP-2B.1 and AIP-2B.2 inputs were used
  only as proposed architecture.
- **Official-source boundary:** No official source was re-accessed during this
  sprint. The official Solana, SPL Token, Anza, and Wallet Standard evidence
  already recorded by AIP-2B.3A was reused without changing its access date or
  presenting it as newly accessed.
- **Research boundary:** No competitor research or competitor implementation
  inspection occurred. No external repository was cloned or downloaded.
- **Independent-authorship boundary:** No external prose, diagram, schema,
  source code, or test was copied.
- **Private-material boundary:** No LuKul access occurred, and no private or
  customer data entered the work.
- **Architecture boundary:** No exact state machine, transition, deadline,
  resolver-timeout outcome, signer or account implementation, PDA, token CPI,
  custody or accounting implementation, pause implementation, commitment
  encoding, adapter schema, idempotency algorithm, technology, framework, or
  vendor was selected.
- **Decision boundary:** ADR-0007 remains proposed and not started. No owner
  response was recorded; ADR-0006 and all proposed AIP-2 specifications remain
  unaccepted.
- **Implementation boundary:** No source code, manifest, lockfile, test,
  workflow, deployment artifact, build, or implementation authorization was
  created.
- **Phase boundary:** AIP-2B.4, AIP-2C, and AIP-3 did not begin. No commit or
  push occurred. Program implementation remains unauthorized.

## AIP-2B.4B quality-scenario documentation record — 2026-08-29

- **Sprint:** AIP-2B.4B.
- **Date:** 2026-08-29.
- **Source:** `docs/aip-2b3-trust-authority` at
  `537a46cd3be743bcb8eb8add0c577c36a9793ad3`.
- **Local write branch:** `docs/aip-2b4-quality-attributes`; the branch was not
  pushed.
- **Artifact scope:** One proposed quality-attribute scenario specification
  was created and exactly eleven existing documentation files received bounded
  status, index, routing, open-question, or append-only provenance updates.
- **Discovery source:** AIP-2B.4A read-only discovery was used as the bounded
  source for vocabulary, catalogue, fitness functions, traceability, coverage,
  parameters, completion criteria, owner gates, and deferrals.
- **Official-source boundary:** The AIP-2B.4A official-source registry was
  reused with its original 2026-08-29 access date. No official source was
  re-accessed during AIP-2B.4B and none is described as newly accessed.
- **Namespace normalization:** Quality scenarios use collision-free
  `BUS-QS-*`, `SEC-QS-*`, and equivalent identifiers; existing concern IDs
  remain unchanged.
- **Vocabulary normalization:** Response measures and future verification
  families use separate enumerations; no execution method is stored as a
  response measure or vice versa.
- **Research boundary:** No competitor research or competitor implementation
  inspection occurred. No external repository was cloned or archived.
- **Independent-authorship boundary:** No external prose, diagram, source code,
  schema, or test was copied.
- **Private-material boundary:** No LuKul access occurred and no private,
  customer, or real service data entered the work.
- **Implementation boundary:** No source code, manifest, lockfile, test,
  workflow, deployment artifact, build, tool installation, or Solana operation
  occurred.
- **Architecture boundary:** No exact state, transition, deadline, timeout
  result, signer/account list, PDA, account layout, token CPI, custody or
  accounting equation, pause behavior, upgrade governance, commitment
  encoding, adapter schema/idempotency algorithm, technology, vendor, or
  operational implementation decision was selected.
- **Status boundary:** All 81 scenarios remain proposed/not_executed; all 40
  fitness functions remain not_executed. ADR-0006 and ADR-0007 and all seven
  architecture specifications remain proposed pending AIP-2C.
- **Gate and phase boundary:** No AIP-2C gate was answered, AIP-3 did not begin,
  no commit or push occurred, and implementation remains unauthorized.
