# Open Owner Questions

Question IDs are stable. Closing a question requires explicit owner evidence and
an update to the governing ADR or repository configuration. Recommendations are
defaults for review, not silent decisions.

## OQ-LICENSE-001: Public license

- **Question:** Should the repository use Apache-2.0 or another public license?
- **Status:** Open; owner decision required.
- **Owner:** Project owner.
- **Decision links:** [ADR-0023](ADR-0023-public-license.md) and
  [GATE-LICENSE-001](../product/owner-decision-gates.md#gate-license-001).
- **Current legal status:** The repository is publicly visible for architecture
  review. No public software license has yet been selected or granted. Default
  copyright restrictions apply until an owner-approved license is added.
- **Future intent:** The project is intended to become open source, but that
  intent grants no current permission to use, copy, modify, or redistribute the
  repository content.
- **Blocks:** Creation of `LICENSE` and `NOTICE`, public reuse terms, and a
  complete public release baseline.
- **Recommended default:** Apache-2.0.
- **Reason to revisit:** Owner legal preference, dependency obligations, or a
  later legal review may require another license or notices.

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
- **Status:** open.
- **Owner:** Project owner.
- **Decision gate:**
  [GATE-KERNEL-001](../product/owner-decision-gates.md#gate-kernel-001).
- **Blocks:** ADR-0021 acceptance, AIP-2 concrete backend commitment, and all
  program implementation.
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
- **Status:** open.
- **Owner:** Project owner.
- **Decision gate:**
  [GATE-AUDIENCE-001](../product/owner-decision-gates.md#gate-audience-001).
- **Recommendation:** Use Solana developers and service-platform integrators as
  the technical and educational audience, and wallet-tolerant prepaid-service
  providers and clients as the product-discovery cohort.
- **Blocks:** ADR-0000 acceptance, product-market claims, frontend onboarding
  strategy, and devnet pilot design.
- **Evidence required:** Owner decision, structured provider and client
  discovery, and wallet-friction observations.

## OQ-LUKUL-001: Binding LuKul isolation boundary

- **Question:** Should no-MVP-access, no-dependency, independent operation, and
  future sanitized asynchronous integration become binding architecture
  requirements?
- **Status:** open.
- **Owner:** Project owner.
- **Recommendation:** Accept
  [GATE-LUKUL-001](../product/owner-decision-gates.md#gate-lukul-001).
- **Blocks:** AIP-2 context and trust-boundary acceptance; future adapter
  boundary; privacy architecture.
- **Does not authorize:** LuKul access; a LuKul adapter; a production
  integration.

## OQ-ROLE-001: Address-level role relationships for AIP-2

- **Question:** Which address-level role separations and permitted overlaps
  should the AIP-2 trust and authority model assume?
- **Status:** open.
- **Owner:** Project owner.
- **Recommendation:** Accept
  [GATE-ROLE-001](../product/owner-decision-gates.md#gate-role-001)
  recommended assumptions.
- **Blocks:** AIP-2 authority matrix; role-separation ADR; later instruction
  authorization model.
- **Limitation:** Address inequality does not establish real-world independence.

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
