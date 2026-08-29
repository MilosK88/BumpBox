# Open Owner Questions

Question IDs are stable. Closing a question requires explicit owner evidence and
an update to the governing ADR or repository configuration. Recommendations are
defaults for review, not silent decisions.

## OQ-LICENSE-001: Public license

- **Question:** Should the repository use Apache-2.0 or another public license?
- **Status:** resolved and realized.
- **Owner:** Project owner.
- **Decision links:** [ADR-0023](ADR-0023-public-license.md) and
  [GATE-LICENSE-001](../product/owner-decision-gates.md#gate-license-001).
- **Decision:** Apache License 2.0 selected through
  [GATE-LICENSE-001](../product/owner-decision-gates.md#gate-license-001).
- **License artifact:** [../../LICENSE](../../LICENSE).
- **Realization:** implemented.
- **Realization date:** 2026-08-27.
- **Resolution date:** 2026-08-27.
- **Current legal status:** The repository is publicly visible and the accepted
  Apache License 2.0 text is realized through the root license artifact.
  Project-specific legal review remains absent, and third-party material and
  BumpBox branding remain outside the repository license grant.
- **Remaining limitations:** Legally unreviewed; dependency and generated-
  artifact compatibility not yet assessed; `NOTICE` obligations must be
  reassessed as repository content evolves.
- **Blocks remaining:** Contribution policy, package publication, dependency
  review, and a complete public release baseline.
- **Recommended default:** Apache-2.0.
- **Reason to revisit:** Owner legal preference, dependency obligations,
  notice-bearing material, or a later legal review may require another license
  or additional artifacts.

## OQ-GIT-001: Public commit identity

- **Question:** What repository-local public commit name and GitHub noreply email
  should be configured?
- **Status:** Resolved.
- **Owner:** Repository owner.
- **Resolution:** Repository-local GitHub ID-based noreply identity.
- **Author name:** `MilosK88`.
- **Author email:** `130242739+MilosK88@users.noreply.github.com`.
- **Scope:** `C:\dev\Projects\BumpBox` only.
- **Resolution date:** 2026-08-27.
- **Authority:** Explicit owner authorization through AIP-0C.
- **Blocks:** Nothing for the initial commit. Any later identity change requires
  new owner authorization.

## OQ-NAME-001: Current project and repository name

- **Question:** What name should the project and repository use during the
  prototype and architecture phase?
- **Status:** Resolved.
- **Owner:** Project owner.
- **Resolution:** BumpBox is the accepted current project and repository name.
- **Resolution date:** 2026-08-27.
- **Authority:** Explicit project-owner decision.
- **Scope:** Prototype and architecture phase.
- **Remaining limitation:** Legal and market name clearance remains open under
  [OQ-NAME-003](#oq-name-003-bumpbox-legal-and-market-name-clearance).

## OQ-NAME-002: Meaning of "Enclave"

- **Question:** Is the semantic risk acceptable that "Enclave" may imply a
  trusted execution environment or confidential execution?
- **Status:** Resolved.
- **Owner:** Project owner.
- **Resolution:** The semantic-confusion risk was removed by retiring
  BumpEnclave as the current name; BumpEnclave is now a historical working name
  only.
- **Resolution date:** 2026-08-27.
- **Authority:** Explicit project-owner decision recorded in
  [ADR-0022](ADR-0022-public-branding.md).

## OQ-NAME-003: BumpBox legal and market name clearance

- **Question:** What legal, trademark, package-registry, domain, social-handle,
  and market-confusion diligence is required before a public pilot or production
  launch?
- **Status:** open.
- **Owner:** Project owner.
- **Recommendation:** Treat BumpBox as the accepted current project name but
  obtain appropriate jurisdiction-specific naming diligence before public
  commercial launch.
- **Blocks:** Trademark registration claims; production brand investment; paid
  public launch; assurance that the name is exclusive.
- **Does not block:** Architecture documentation; local development;
  educational localnet/devnet prototype.

## OQ-TOOLCHAIN-001: Exact toolchain acceptance

- **Question:** Should the exact versions proposed in ADR-0001 be accepted after
  a compatibility smoke test?
- **Status:** Open; no version set is accepted yet.
- **Owner:** Project owner.
- **Blocks:** Tool installation, manifests, lockfiles, program initialization,
  and implementation.
- **Recommended default:** Accept the proposed pins only if the authorized smoke
  test resolves dependency graphs, builds, runs both test layers, generates a
  client, and exposes no incompatible Agave assumptions.
- **Required evidence:** Version capture, lock resolution, Anchor build,
  LiteSVM and Surfpool results, Codama generation, TypeScript typecheck, and an
  explicit evaluation of the LiteSVM 0.14.0/Agave 4.1 version-line mismatch.

## OQ-FS-001: WSL filesystem strategy

- **Question:** Should source remain under `/mnt/c`, or should later build output
  be redirected to WSL ext4 for measured performance reasons?
- **Status:** Open; owner decision required before redirecting output outside the
  workspace.
- **Owner:** Project owner.
- **Blocks:** Final build-cache and artifact-path configuration.
- **Recommended default:** Keep source under `/mnt/c` for workspace consistency;
  benchmark the authorized build, then redirect only generated output to a
  documented WSL ext4 location if evidence justifies it.
- **Required evidence:** Repeated clean and incremental timing, path ownership,
  cleanup behavior, and confirmation that no source or secret material is split
  across locations.

## OQ-SECURITY-001: Public security-reporting mechanism

- **Question:** Which private public-facing mechanism will receive sensitive
  security reports?
- **Status:** Open; owner decision required.
- **Owner:** Project owner.
- **Blocks:** A complete vulnerability-disclosure process and any claim of
  production support.
- **Recommended default:** Enable and document GitHub private vulnerability
  reporting if it meets owner needs; otherwise approve a dedicated private
  channel without inventing an address in repository text.
- **Interim rule:** Public issues may contain only non-sensitive reports or a
  minimal request for a private channel, never secrets or exploit details.

## OQ-BACKEND-001: Existing backend conformance

- **Question:** Does an existing settlement backend satisfy every fund-critical
  BumpBox conformance criterion without off-chain enforcement?
- **Status:** resolved for MVP architecture.
- **Owner:** Project owner.
- **Decision gate:**
  [GATE-KERNEL-001](../product/owner-decision-gates.md#gate-kernel-001).
- **Resolution:** One minimal independently authored Package Vault reference
  kernel is selected for localnet/devnet architecture through
  `GATE-KERNEL-001: OPTION_2`.
- **Limitations:** No implementation is authorized. Existing backends remain
  reassessment candidates.
- **Resolution date:** 2026-08-27.
- **Blocks remaining:** Program implementation and any devnet use remain blocked
  on later protocol, security, toolchain, and deployment decisions.
- **Recommended resolution method:** Settlement-backend conformance matrix plus
  owner review.
- **Recommended default:** Do not authorize an external-backend implementation
  while any critical criterion is `FAIL` or `UNKNOWN`. Consider one minimal
  reference kernel only after ADR-0021 and its prerequisite protocol decisions
  receive explicit owner disposition.
- **Required evidence:** Published program-interface enforcement for every
  critical criterion, current deployment/upgrade evidence, integration rights,
  and black-box verification where documentation is insufficient.

## OQ-WORQEN-001: Official evidence conflicts

- **Question:** How should conflicting official Worqen deployment, audit,
  test-count, and platform-authority claims be interpreted for integration risk?
- **Status:** open.
- **Owner:** Project owner.
- **Blocks:** Treating Worqen as a verified production backend and relying on
  its assurance or deployment status.
- **Recommended resolution method:** Obtain an immutable current release/IDL,
  source-to-deployed-byte mapping, independent assessment evidence, and explicit
  authority documentation; then repeat the conformance review.
- **Recommended default:** Treat executable program-account existence as proof
  of deployment only. Treat external assessment, current interface identity,
  reproducibility, and authority custody as unresolved.
- **Required evidence:** Version-pinned interface and source, reproducible
  deployed artifact, current authority policy, and reconciled public statements.

## OQ-PRODUCT-001: Initial product-discovery cohort

- **Question:** Which cohort is the initial product-discovery audience:
  wallet-tolerant service participants, service-platform integrators, or another
  explicitly defined group?
- **Status:** resolved for AIP-2 architecture.
- **Owner:** Project owner.
- **Decision gate:**
  [GATE-AUDIENCE-001](../product/owner-decision-gates.md#gate-audience-001).
- **Resolution:** `TWO_LAYER_AUDIENCE`: Solana developers, architecture
  reviewers, security reviewers, and service-platform integrators are the
  technical and educational audience; wallet-tolerant service providers and
  clients who already use prepaid service packages, credits, blocks, or
  retainers are the product-discovery audience.
- **Market validation:** not established.
- **Resolution date:** 2026-08-27.
- **Blocks remaining:** Product-validation claims, frontend onboarding
  strategy, a public pilot, and production-oriented UX investment.
- **Evidence required:** Owner decision, structured provider and client
  discovery, and wallet-friction observations.

## OQ-LUKUL-001: Binding LuKul isolation boundary

- **Question:** Should no-MVP-access, no-dependency, independent operation, and
  future sanitized asynchronous integration become binding architecture
  requirements?
- **Status:** resolved.
- **Owner:** Project owner.
- **Resolution:** LuKul isolation accepted as a binding architecture boundary
  through [GATE-LUKUL-001](../product/owner-decision-gates.md#gate-lukul-001).
- **Resolution date:** 2026-08-27.
- **Non-authorization:** No LuKul access or adapter is authorized.

## OQ-ROLE-001: Address-level role relationships for AIP-2

- **Question:** Which address-level role separations and permitted overlaps
  should the AIP-2 trust and authority model assume?
- **Status:** resolved for AIP-2 assumptions.
- **Owner:** Project owner.
- **Resolution:**
  [GATE-ROLE-001](../product/owner-decision-gates.md#gate-role-001) accepted the
  recommended address-level relationships.
- **Resolution date:** 2026-08-27.
- **Limitation:** Instruction-level enforcement remains unresolved for AIP-3.
  Address inequality does not prove independent real-world control, separate
  beneficial ownership, absence of collusion, or absence of custodial control.

## OQ-VALIDATION-001: Minimum discovery evidence

- **Question:** What minimum user-discovery evidence is required before
  describing the prototype as product-validated or planning a public pilot?
- **Status:** open.
- **Owner:** Project owner.
- **Recommendation:** At least five relevant providers and five relevant clients,
  with findings reported by segment and with no invented validation.
- **Blocks:** Product-validation claims, a public pilot, and production-oriented
  UX investment.
- **Evidence required:** Documented interview method, segment-specific findings,
  and wallet-friction and resolver-trust observations.

## OQ-BOUNDARY-001: Layered BumpBox, Package Vault, and private-source responsibility boundary

- **Question:** Should ADR-0006 accept OPTION_2, assigning claim-policy
  orchestration to BumpBox, constrained settlement authority to Package Vault,
  private service truth to source platforms, and derived non-financial status
  to supporting systems?
- **Status:** open.
- **Owner:** Project owner.
- **Recommendation:** Accept ADR-0006 OPTION_2 after AIP-2C reviews the proposed
  source-of-truth matrix, on-chain/off-chain boundary, conflict cases, and
  failure independence.
- **Blocks:** ADR-0006 acceptance; AIP-2 completion; AIP-3 entry; later adapter,
  SDK, and reconciliation boundaries.
- **Does not authorize:** Program implementation; Package Vault code; a LuKul
  adapter; a second backend; state machines; accounts; token custody; or
  commitment implementation.
- **Owner response syntax:**

  ```text
  GATE-ADR0006-001: ACCEPT_OPTION_2
  GATE-ADR0006-001: REJECT
  GATE-ADR0006-001: DEFER
  GATE-ADR0006-001: AMEND: <complete replacement boundary>
  ```

## OQ-AUTHORITY-001: Detailed logical-role, authority, and address-separation model

- **Question:** Should ADR-0007 accept OPTION_2, preserving the accepted minimum
  address inequalities while defining bounded capabilities, explicit
  prohibitions, controller-overlap limitations, and a separate upgrade-authority
  trust boundary?
- **Status:** open.
- **Owner:** Project owner.
- **Recommendation:** Accept ADR-0007 OPTION_2 after AIP-2C reviews the complete
  trust model, authority matrix, overlap analysis, lifecycle analysis, and abuse
  cases.
- **Blocks:** ADR-0007 acceptance; AIP-2 completion; AIP-3 entry;
  instruction-level role enforcement; signer-negative test design; later
  administrator and upgrade-governance work.
- **Does not authorize:** Program implementation; exact signer lists; exact
  account constraints; state machines; deadlines; resolver timeout; upgrade
  custody; multisig or timelock selection; deployment; or production.
- **Owner response syntax:**

  ```text
  GATE-ADR0007-001: ACCEPT_OPTION_2
  GATE-ADR0007-001: REJECT
  GATE-ADR0007-001: DEFER
  GATE-ADR0007-001: AMEND: <complete replacement role model>
  ```

## OQ-QUALITY-001: AIP-2 quality requirements and verification model

> Should the proposed quality-attribute scenario specification be accepted
> as requirements for AIP-3 and later verification while remaining explicitly
> unverified?

- **Status:** open.
- **Owner:** Project owner.
- **Recommendation:** Accept through `GATE-AIP2-QUALITY-001` only after AIP-2C
  verifies complete scenario, coverage, fitness-function, traceability,
  parameter, and later-owner records.
- **Blocks:** AIP-2 completion; quality-requirement acceptance; AIP-3 entry;
  later verification traceability.
- **Does not authorize:** Scenario verification; tool installation; source
  code; tests; builds; AIP-3 implementation; deployment; production.
- **Owner response syntax:**

  ```text
  GATE-AIP2-QUALITY-001: ACCEPT_AS_REQUIREMENTS
  GATE-AIP2-QUALITY-001: REJECT
  GATE-AIP2-QUALITY-001: DEFER
  GATE-AIP2-QUALITY-001: AMEND: <complete amendments>
  ```

The gate remains unanswered.
