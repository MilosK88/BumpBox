# Open Owner Questions

Question IDs are stable. Closing a question requires explicit owner evidence and
an update to the governing ADR or repository configuration. Recommendations are
defaults for review, not silent decisions.

## OQ-LICENSE-001: Public license

- **Question:** Should the repository use Apache-2.0 or another public license?
- **Status:** Open; owner decision required.
- **Owner:** Project owner.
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
- **Scope:** `C:\dev\Projects\BumpEnclave` only.
- **Resolution date:** 2026-08-27.
- **Authority:** Explicit owner authorization through AIP-0C.
- **Blocks:** Nothing for the initial commit. Any later identity change requires
  new owner authorization.

## OQ-NAME-001: Final public branding

- **Question:** Does BumpEnclave become the final public brand?
- **Status:** Open; BumpEnclave is a working name only.
- **Owner:** Project owner.
- **Blocks:** Final public positioning, domains, package names, and durable
  branding.
- **Recommended default:** Continue using BumpEnclave only as the documented
  working name until owner acceptance and basic naming diligence are complete.

## OQ-NAME-002: Meaning of "Enclave"

- **Question:** Is the semantic risk acceptable that "Enclave" may imply a
  trusted execution environment or confidential execution?
- **Status:** Open; owner decision required.
- **Owner:** Project owner.
- **Blocks:** Unqualified public use of the name.
- **Recommended default:** Retain the working name only with an explicit
  documentation disclaimer that the system is not a TEE, hardware enclave, or
  confidential-execution system.
- **Required mitigation:** The disclaimer must remain prominent anywhere the
  architecture or product is summarized.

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
  BumpEnclave conformance criterion without off-chain enforcement?
- **Status:** open.
- **Owner:** Project owner.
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
