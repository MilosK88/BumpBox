---
adr_id: ADR-0001
title: Toolchain
decision_status: proposed
realization_status: not_started
delivery_horizon: mvp
assurance_status: prototype_only
decision_owner: project_owner
date_proposed: 2026-08-27
date_decided: null
approval_evidence: null
supersedes: null
superseded_by: null
related_questions:
  - OQ-TOOLCHAIN-001
  - OQ-FS-001
---

# ADR-0001: Toolchain

## Decision summary

Recommend an exactly pinned WSL-based Rust, Solana, Anchor, Node, Kit, Codama,
LiteSVM, and Surfpool baseline, with Windows Git and Git Credential Manager used
for GitHub operations. The recommendation is not accepted and authorizes no
installation, manifest, workspace initialization, source code, or deployment.

Acceptance is blocked on a compatibility smoke test. The official LiteSVM
0.14.0 release says it moved to Agave 4.1. The pinned official Solana development
compatibility matrix also lists LiteSVM 0.14.0 in its Anchor 1.1.x
candidate/known-working combination alongside Anchor 1.1.2, Solana CLI 3.1.10,
and the `solana-*` crate line `^3`. Together, these sources establish an
unresolved version-line mismatch and compatibility risk; they do not establish
that the combination is incompatible.

## Context

The sprint brief carries forward exact values from a prior toolchain discovery
report. Preflight required this repository to be empty, so that report is not a
repository artifact; this ADR records the supplied baseline and refreshes it
against the authorized official sources accessed on 2026-08-27.

Version existence is not the same as end-to-end compatibility. Official release
notes support several individual pins and some pairings, but no source proves
the entire proposed graph. The project therefore needs a measured smoke test
before owner acceptance or installation.

## Decision question

Should the exact proposed Windows/WSL development boundary and dependency
versions become the reproducible MVP toolchain after a compatibility smoke test?

## Scope

This ADR covers host/tool execution boundaries, initial exact versions, package
management, lockfile policy, generated-client separation, and compatibility
acceptance criteria.

## Out of scope

This ADR does not authorize installing tools, creating manifests or lockfiles,
initializing Anchor or npm, choosing the program framework, generating wallets,
connecting to a cluster, creating source code, or deploying anything.

## Architectural drivers

- Reproducible educational localnet/devnet builds.
- Alignment between Anchor CLI and Rust crates.
- A modern typed Solana client with generated code isolated from handwritten
  SDK code.
- Fast deterministic unit tests plus higher-fidelity runtime scenarios.
- Clear Windows/WSL ownership that avoids mixed binaries and module trees.
- Exact evidence before dependency or framework acceptance.
- A reversible path to Kit 8 or a different simulator after measurement.

## Binding constraints

- Windows Git and Git Credential Manager handle GitHub operations.
- WSL handles Rust, Anchor, Solana, Node, builds, and tests.
- WSL MUST NOT import or execute Windows Node installations, global packages, or
  `node_modules` trees.
- Dependencies are pinned exactly during initial setup; ranges are not the
  initial policy.
- `Cargo.lock` and `package-lock.json` will be committed after authorized
  manifests exist.
- No transaction-v1 dependency belongs in the MVP.
- Anchor `lazy-account` MUST NOT be enabled.
- Generated clients remain separate from handwritten SDK code.
- No tool or package installation is authorized by this proposed ADR.

## Assumptions

- WSL2 Ubuntu 24.04.4 remains available for later authorized work.
- The proposed Anchor CLI and `anchor-lang` pins can be kept identical.
- npm workspaces are sufficient without a second JavaScript package manager.
- Package registries will still resolve the exact proposed versions during the
  later smoke phase.
- The compatibility matrix makes LiteSVM 0.14.0 a credible candidate, while its
  Agave 4.1 base still requires crate-family and runtime verification. Neither
  compatibility nor incompatibility has been proven for this repository.
- Source can remain under `/mnt/c` unless measured I/O evidence supports
  redirecting generated output.

## Credible options

1. Use unpinned current versions at setup time.
2. Use the exact proposed baseline and require a compatibility gate.
3. Select an older, previously common Anchor/Solana/Node generation before
   testing the supplied baseline.

## Evaluation criteria

- Reproducibility and supply-chain reviewability.
- Anchor CLI/crate/Solana compatibility.
- Rust and Node engine compatibility.
- Kit/Codama/generated-client interoperability.
- LiteSVM and Surfpool fidelity for the intended test layers.
- Windows/WSL isolation and filesystem performance.
- Migration cost and availability of maintained official releases.

## Option analysis

| Option | Benefits | Costs and risks | Assessment |
| --- | --- | --- | --- |
| Unpinned current versions | Lowest initial version-selection effort | Non-deterministic installs; changing APIs; weak review evidence; difficult reproduction | Not recommended |
| Exact proposed baseline plus compatibility gate | Deterministic target; reviewable deltas; preserves supplied discovery; exposes conflicts before implementation | Requires smoke-test work; exact pins may not resolve together; LiteSVM uses a newer Agave base | Recommended, not accepted |
| Older generation | More historical examples may exist | Moves away from the supplied baseline; may add outdated APIs or unsupported dependencies without evidence of lower risk | Retain only as a fallback option if the measured baseline fails |

## Proposed baseline

| Layer | Proposed exact version or policy | Initial use |
| --- | --- | --- |
| Linux environment | WSL2 Ubuntu 24.04.4 | All non-Git development commands |
| Rust | 1.89.0 | Program and Rust test toolchain |
| Solana CLI / Agave | 3.1.10 | Local Solana build and CLI boundary |
| Anchor CLI | 1.1.2 through AVM | Workspace and program tooling when later authorized |
| `anchor-lang` | 1.1.2 | Program framework crate if ADR-0002 approves Anchor |
| `anchor-spl` | 1.1.2, only if actually required | SPL CPI helpers; omit unless justified |
| Node.js | 24.20.0 | JavaScript/TypeScript runtime in WSL |
| npm | 11.19.0 | Package manager in WSL |
| Workspace model | npm workspaces | JavaScript/TypeScript package topology |
| TypeScript | 5.9.3 | Handwritten and generated client type checking |
| `@anchor-lang/core` | 1.1.2, only if required | Anchor-native TypeScript tests or tooling; never the application SDK serialization source of truth |
| `@solana/kit` | 7.1.1 initially | Handwritten client baseline |
| Codama | 1.10.2 | IDL transformation and generation pipeline |
| `@codama/renderers-js` | 2.3.1 when client generation begins | JavaScript/TypeScript generated client output |
| LiteSVM | Candidate: 0.14.0 | Acceptance blocked on compatibility smoke test |
| Surfpool | 1.5.0 | Higher-fidelity local runtime scenarios |

## Proposed operating policies

- Windows Git/Git Credential Manager SHOULD own authentication and GitHub
  network operations; WSL tools SHOULD NOT create a second credential identity.
- Rust, Solana, Anchor, Node, npm, compilation, generation, and tests MUST run
  from WSL-local executables.
- `command -v node` and `command -v npm` MUST resolve to Linux paths, and module
  resolution MUST NOT cross into a Windows installation or global module tree.
- Initial dependency declarations MUST use exact versions. Later ranges require
  evidence and an ADR update.
- Once manifests are authorized, `Cargo.lock` and `package-lock.json` MUST be
  committed and CI SHOULD use locked/frozen resolution.
- `anchor-spl` MUST be absent unless a reviewed instruction genuinely requires
  its helper surface; if used, it MUST match `anchor-lang` 1.1.2 exactly.
- The MVP MUST NOT add a transaction-v1 package or depend on transaction-v1
  behavior.
- Kit 8 and newer LiteSVM versions MAY be evaluated only through a later
  compatibility ADR or a measured migration that records behavior and cost.
- Anchor's `lazy-account` feature MUST remain disabled.
- `@anchor-lang/core` 1.1.2 MAY be used only where Anchor-native TypeScript
  tests or tooling require it.
- Generated application clients MUST remain Codama/Kit based.
- `@anchor-lang/core` MUST NOT become the application SDK serialization source
  of truth.
- Generated client output MUST live in a separate generated package or subtree
  from handwritten SDK code and MUST be reproducible from the authoritative IDL.
- This document MUST NOT be treated as authorization to install anything or
  create a package manifest.

## Input evidence from prior discovery

The phase brief, representing the prior discovery report, supplies the exact
WSL2 Ubuntu, TypeScript, npm-workspace, and package-version baseline above. Those
values are carried forward as proposal inputs, not independently verified facts.
No unapproved Ubuntu, Microsoft, npm, or TypeScript source was consulted during
the restricted research refresh.

Local Sprint 0B preflight separately confirmed Windows Git
`2.55.0.windows.1`, active GitHub CLI authentication, and the intended Windows
repository path. It did not test WSL binaries or package compatibility.

## Refreshed official findings

Every finding below uses an authorized primary official source. Paraphrased
conclusions are deliberately narrower than the source.

### Immutable compatibility-matrix evidence

- **Repository:** `solana-foundation/solana-dev-skill`
- **File path:** `skills/solana-dev/references/compatibility-matrix.md`
- **Exact commit SHA:** `68ee828a6c25af0d834d07559c3b4a7fc3343321`
- **Immutable source:** https://github.com/solana-foundation/solana-dev-skill/blob/68ee828a6c25af0d834d07559c3b4a7fc3343321/skills/solana-dev/references/compatibility-matrix.md
- **Access date:** 2026-08-27
- **Relevant conclusion:** The matrix lists Anchor CLI 1.1.2,
  `anchor-lang`/`anchor-spl` 1.1.2, project-level `solana-*` crates `^3`,
  LiteSVM 0.14.0 as a development candidate, and Solana CLI 3.1.10 in its
  Anchor 1.1.x candidate/known-working combination.
- **Uncertainty:** The matrix is maintained guidance, its live branch can move,
  and its LiteSVM entry notes the Agave 4.1 base. It does not replace a resolved
  dependency graph or an executed BumpEnclave compatibility test.

| Source title | Official URL | Access date | Supported conclusion | Uncertainty or compatibility risk |
| --- | --- | --- | --- | --- |
| Anchor Installation | https://www.anchor-lang.com/docs/installation | 2026-08-27 | Anchor documents WSL for Windows, recommends AVM, and shows Solana CLI 3.1.10 in its tool output. | The page's sample Anchor version is not 1.1.2 and it does not validate this complete pin set. |
| Anchor Version Manager | https://www.anchor-lang.com/docs/references/avm | 2026-08-27 | AVM can install and select an exact Anchor semantic version. | Version selection does not prove CLI/crate/dependency compatibility. |
| Anchor v1.1.2 release | https://github.com/solana-foundation/anchor/releases/tag/v1.1.2 | 2026-08-27 | An official v1.1.2 release tag exists. | The organization URL currently redirects to the maintained Anchor repository; the release alone does not certify the whole toolchain. |
| Anchor 1.0.0 release notes | https://www.anchor-lang.com/docs/updates/release-notes/1-0-0 | 2026-08-27 | Anchor's v1 line recommends Solana 3.1.10 and AVM-based version selection. | This page describes 1.0.0, so applying the pairing to 1.1.2 still needs the smoke test. |
| Solana developer reference: Programs with Anchor | https://github.com/solana-foundation/solana-dev-skill/blob/main/skills/solana-dev/references/programs/anchor.md | 2026-08-27 | The Solana Foundation reference identifies Anchor 1.1.2, a Solana CLI 3.1.10 pairing, Rust 1.89 minimum support, and exact matching of Anchor crates. | It is maintained guidance rather than evidence from this repository's resolved dependency graph. |
| Solana developer compatibility matrix | https://github.com/solana-foundation/solana-dev-skill/blob/68ee828a6c25af0d834d07559c3b4a7fc3343321/skills/solana-dev/references/compatibility-matrix.md | 2026-08-27 | The pinned reference lists Anchor CLI 1.1.2, Solana CLI 3.1.10, project `solana-*` crates `^3`, and LiteSVM 0.14.0 in its Anchor 1.1.x candidate/known-working combination. | It is guidance rather than this repository's resolved graph; the LiteSVM entry notes its Agave 4.1 base, so exact crate boundaries and runtime behavior remain unverified. |
| Rust release notes: 1.89.0 | https://doc.rust-lang.org/stable/releases.html#version-1890-2025-08-07 | 2026-08-27 | Rust 1.89.0 is an official stable release dated 2025-08-07. | Release existence does not prove compatibility with SBF tools or all Rust dependencies. |
| Agave v3.1.10 release | https://github.com/anza-xyz/agave/releases/tag/v3.1.10 | 2026-08-27 | Anza published the exact v3.1.10 release. | Later Agave lines exist; this pin is a compatibility choice, not a claim that it is universally current. |
| Node.js 24.20.0 LTS release | https://nodejs.org/en/blog/release/v24.20.0 | 2026-08-27 | Node 24.20.0 is an official LTS release dated 2026-08-26 and includes npm 11.19.0. | The release is recent and does not establish engine compatibility for all proposed packages. |
| Anchor.toml configuration | https://www.anchor-lang.com/docs/references/anchor-toml | 2026-08-27 | Anchor supports `npm` as an explicit package-manager selection. | Anchor defaults may differ, and npm-workspace behavior still needs a project smoke test. |
| Kit v7.1.1 release | https://github.com/anza-xyz/kit/releases/tag/v7.1.1 | 2026-08-27 | Anza published Kit 7.1.1; its notes include APIs deprecated for removal in v8. | The exact BumpEnclave API surface and Codama output have not been typechecked together. |
| Solana transaction-v1 examples | https://github.com/solana-foundation/transaction-v1-examples | 2026-08-27 | The official example documents additional Agave and Kit 8 requirements for complete transaction-v1 construction. | Transaction v1 is outside MVP; this is future migration evidence, not a dependency authorization. |
| Codama 1.10.2 release | https://github.com/codama-idl/codama/releases/tag/codama%401.10.2 | 2026-08-27 | Codama 1.10.2 is an official patch release with its related 1.10.2 node packages. | No BumpEnclave IDL exists, so generation has not been exercised. |
| Codama JavaScript renderer v2.3.1 release | https://github.com/codama-idl/renderers-js/releases/tag/v2.3.1 | 2026-08-27 | Renderer 2.3.1 adds support for the Codama 1.10 node model. | Unsupported node kinds and exact Kit 7.1.1 output still require generation and typecheck evidence. |
| LiteSVM v0.14.0 release | https://github.com/LiteSVM/litesvm/releases/tag/v0.14.0 | 2026-08-27 | LiteSVM 0.14.0 exists and reports a move to Agave 4.1. | The different Agave version line is a material compatibility risk requiring a smoke test, but it is not evidence that the candidate combination is incompatible. |
| Surfpool v1.5.0 release | https://github.com/solana-foundation/surfpool/releases/tag/v1.5.0 | 2026-08-27 | The Solana Foundation published Surfpool 1.5.0. | Its release notes are sparse and do not alone prove Anchor 1.1.2 scenario compatibility. |
| Anchor 0.31.0 release notes: LazyAccount | https://www.anchor-lang.com/docs/updates/release-notes/0-31-0 | 2026-08-27 | Anchor introduced `LazyAccount` as an experimental, feature-gated account type. | Its status may have evolved by 1.1.2; absent a specific need and review, the conservative proposal is to keep it disabled. |

## Decision

Recommend option 2 and the exact baseline above, with LiteSVM 0.14.0 explicitly
qualified as a candidate, contingent on the smoke test and explicit owner
acceptance under OQ-TOOLCHAIN-001. This ADR remains `decision_status: proposed`
and `realization_status: not_started`.

No compatibility smoke test was run in Sprint 0B because installs, manifests,
source, builds, validators, and package execution are outside the authorized
scope.

## Normative consequences

If accepted:

- Tool versions and dependency pins MUST match the proposed baseline until a
  measured migration or superseding ADR changes them.
- Windows and WSL responsibilities MUST remain separated as described.
- Lockfiles MUST be committed when their manifests are authorized and created.
- Generated clients MUST remain reproducible and separate from handwritten SDK
  code.
- `@anchor-lang/core` MAY support Anchor-native TypeScript tests or tooling but
  MUST NOT become the application SDK serialization source of truth.
- The `lazy-account` feature and transaction-v1 dependencies MUST remain absent
  from the MVP.
- A failed compatibility criterion MUST block implementation; it MUST NOT be
  hidden with loose version ranges, skipped tests, or weakened requirements.

## Positive consequences

- Exact versions and lockfiles make later reviews and reproduction clearer.
- AVM provides an explicit Anchor CLI selection mechanism.
- Kit and Codama establish a typed, generation-friendly client direction.
- LiteSVM and Surfpool represent complementary fast and runtime-oriented test
  layers if compatibility is demonstrated.
- The Windows/WSL boundary reduces accidental cross-platform module resolution.

## Negative consequences and accepted trade-offs

- Exact pins require deliberate upgrades and can expose registry or transitive
  conflicts.
- Node 24.20.0 is a recent release and may reveal package-engine assumptions.
- LiteSVM 0.14.0's Agave 4.1 base may not model the selected 3.1.10 behavior
  closely enough for intended assertions.
- Keeping source under `/mnt/c` may reduce build performance.
- Separate generated and handwritten packages add workspace structure.

## Security and privacy impact

Exact pins and committed lockfiles improve dependency review but do not replace
vulnerability scanning, checksum verification, provenance review, or a security
assessment. Tooling MUST NOT create or commit keypairs. Smoke tests must use
disposable localnet state and synthetic data only; they must not connect to a
Solana cluster unless a later phase expressly authorizes it.

Mixed Windows/WSL imports can execute unexpected binaries or packages, so path
and module-origin checks are security-relevant acceptance evidence.

## Operational impact

Developers need WSL2 Ubuntu 24.04.4 for builds and tests and Windows Git/Git
Credential Manager for GitHub operations. The project will need documented
version checks, locked install commands, cache/output ownership, and cleanup
behavior in a later authorized operational phase.

## Compatibility and migration

Kit 8, newer LiteSVM, later Agave, later Anchor, or a different Node LTS line
requires measured compatibility evidence and an ADR update or superseding ADR.
Generated clients must be regenerable so a renderer migration can be reviewed as
a diff while handwritten SDK behavior remains isolated.

No transaction-v1 migration is part of MVP. If it becomes necessary, it requires
a separate compatibility and protocol decision covering runtime, client,
indexer, wallet, and test support.

## Reversibility and exit strategy

The proposal is highly reversible before manifests and source exist. After
lockfiles and generated clients exist, preserve versioned IDLs, generation
commands, fixtures, and compatibility evidence so another toolchain can be
tested side by side. Do not delete working evidence to force a migration.

## Verification and fitness functions

In a later explicitly authorized smoke-test sprint, acceptance requires all of:

1. Install the proposed versions in WSL and capture the WSL distribution,
   `rustc`, Cargo, Solana, Anchor, Node, and npm versions. Prove that Node and npm
   resolve to WSL-local paths.
2. Initialize only a disposable minimal compatibility project or an explicitly
   approved repository skeleton. It MUST contain no BumpEnclave business logic.
3. Resolve exact Cargo and npm graphs without version ranges, cross-platform
   imports, or an unreviewed second package manager.
4. Compile a minimal Anchor 1.1.2 program using Solana CLI 3.1.10, with
   `anchor-lang` and any justified `anchor-spl` pinned at 1.1.2.
5. Run `cargo tree -d`, preserve its output, and identify every duplicate or
   incompatible `solana-*` crate family in the resolved graph.
6. Compile a minimal LiteSVM 0.14.0 test harness against the compiled program.
7. Execute one successful transaction against that compiled program in
   LiteSVM, recording the instruction, accounts, result, and runtime versions.
8. Prove through types, compilation boundaries, and dependency inspection that
   program account and instruction types do not cross incompatible crate-family
   boundaries.
9. Execute a minimal Surfpool 1.5.0 integration test against the same compiled
   program and record material behavioral differences.
10. Transform an authoritative test IDL with Codama 1.10.2, render with
    `@codama/renderers-js` 2.3.1, and typecheck the generated Codama/Kit package
    with TypeScript 5.9.3 and Kit 7.1.1. If `@anchor-lang/core` 1.1.2 is needed,
    keep it test/dev-only and outside application serialization ownership.
11. Confirm no `lazy-account` or transaction-v1 dependency appears in either
    resolved graph.
12. Compare repeated clean and incremental build timings under `/mnt/c`; record
    evidence before redirecting generated outputs to WSL ext4.
13. Record exact commands, manifests, lockfiles, dependency graphs, environment
    details, results, and failures in the owner decision evidence.

Sprint 0B satisfies none of these executable checks and makes no compatibility
claim.

## Compatibility fallback strategy

- If LiteSVM 0.14.0 fails the compatibility spike, the program architecture and
  its requirements MUST NOT be weakened to make the test harness pass.
- Surfpool 1.5.0 SHOULD provide the first integration slice if that combination
  proves compatible.
- A different LiteSVM release MAY be evaluated, or LiteSVM tests MAY be isolated
  in a separate test crate or workspace with an explicit type boundary.
- ADR-0001 MUST be amended while proposed or superseded after acceptance before
  another LiteSVM version becomes part of the baseline.
- Versions MUST NOT be changed silently.

## Residual risks

- LiteSVM runtime semantics may diverge materially from Agave 3.1.10.
- Anchor documentation and release-repository ownership are evolving.
- Exact packages may introduce transitive constraints after manifests exist.
- Surfpool behavior and filesystem performance remain unmeasured.
- The prior discovery report is represented by the sprint brief, not preserved
  as a separately reviewable repository artifact.
- Future official releases may change the preferred baseline before the smoke
  test is authorized.

## Deferred decisions

- [OQ-TOOLCHAIN-001](open-questions.md#oq-toolchain-001-exact-toolchain-acceptance)
- [OQ-FS-001](open-questions.md#oq-fs-001-wsl-filesystem-strategy)
- ADR-0002 program framework
- ADR-0014 account and event versioning
- Any Kit 8, newer LiteSVM, or transaction-v1 migration ADR

## Review triggers

- Any smoke-test failure or dependency-resolution mismatch.
- A selected framework incompatible with the proposed pins.
- A major release of Anchor, Agave, Kit, Codama, LiteSVM, or Surfpool considered
  for adoption.
- Need for transaction v1, `lazy-account`, a different package manager, or
  Windows-executed build tooling.
- Movement from localnet to devnet, or any proposal for mainnet, real value,
  customer data, or production.
- Measured `/mnt/c` performance that motivates output relocation.

## References

- [ADR governance](README.md)
- [Decision register](decision-register.md)
- [Open questions](open-questions.md)
- [Architecture documentation standard](../architecture/README.md)

The external references and their supported conclusions are recorded in the
table above so future review can distinguish source evidence from inference.
