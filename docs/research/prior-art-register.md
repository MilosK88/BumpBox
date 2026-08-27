# Prior-Art Register

## Purpose and limits

This register records public evidence relevant to BumpBox's settlement-
backend decision. It is research evidence, not a current architecture
specification, an assurance report, a legal opinion, or implementation
authorization. Similarity establishes prior art; it does not prove that two
systems have identical semantics or that integration is safe.

BumpBox is the accepted current project name, subject to incomplete legal and
market name clearance. Package Vault remains a provisional component codename.
This repository has no public software license. The external licenses recorded
below govern the cited external projects only.

## Research date

All mutable sources were accessed on **2026-08-27**. Repository observations
use immutable commits or tags where practical.

## Evidence classifications

- **Source-supported fact**: directly stated by an official interface,
  architecture, release, license, or deployment source.
- **Source claim**: an official publisher's statement that was not independently
  verified in this sprint.
- **Conflicting source claim**: official sources disagree or describe different
  versions without an adequate version map.
- **Chain observation**: a read-only `getAccountInfo` result at `finalized`
  commitment from an official public Solana RPC endpoint.
- **Inference**: a conclusion drawn from cited facts, with the reasoning stated.
- **Recommendation**: a proposed BumpBox response requiring owner review.
- **Unknown**: allowed evidence is insufficient; implementation source was not
  opened to force an answer.

## Clean-room method

Research was limited to official websites; repository metadata; README,
architecture, state-machine, security, audit-status, license, release,
deployment, and published interface artifacts; and bounded public-chain account
lookups. No external repository was cloned. Handler source, account-validation
source, application source, and test source were not inspected. Descriptions in
this register are independently written. Exact identifiers appear only where
needed to identify evidence or an interface.

## Comparable entries

### PA-001 — Trustless Work

- **System:** Trustless Work, including the separate Solana StableHacks
  repository in the official organization.
- **Owner/publisher:** Trustless Work.
- **Official sources:**
  - **TW-001:** [Solana repository README at `6bf738f40e5bdd094cfbcc9caa4c8f52648026e1`](https://github.com/Trustless-Work/trustlesswork-solana/blob/6bf738f40e5bdd094cfbcc9caa4c8f52648026e1/README.md), repository owner Trustless Work, accessed 2026-08-27. It describes a Solana milestone escrow, its public instruction inventory, a claimed devnet program, on-chain compliance records, and an MIT license.
  - **TW-002:** [Solana repository license at `6bf738f40e5bdd094cfbcc9caa4c8f52648026e1`](https://github.com/Trustless-Work/trustlesswork-solana/blob/6bf738f40e5bdd094cfbcc9caa4c8f52648026e1/LICENSE), repository owner Trustless Work, accessed 2026-08-27. GitHub classifies it as MIT.
  - **TW-003:** [Current Trustless Work API introduction](https://docs.trustlesswork.com/trustless-work/api-reference/introduction), Trustless Work, accessed 2026-08-27. The maintained product documentation describes Stellar/Soroban mainnet and testnet services rather than the separate Solana hackathon repository.
  - **TW-004:** [Solana `getAccountInfo` method](https://solana.com/docs/rpc/http/getaccountinfo), Solana Foundation documentation, accessed 2026-08-27. A finalized devnet lookup for the README-published program `A2f8EQ1iYEFLkiN1UTDBkMYKR2Hxw7vqBb8srcVjGxk4` returned no account.
- **Network/deployment status:** The Solana README claims devnet deployment,
  but the published account was absent at the research time. The maintained
  Trustless Work product is documented on Stellar. Treat Solana deployment as
  unverified.
- **Assurance/audit status:** The Solana README lists automated tests but no
  independent audit report. Test quantity is not audit evidence.
- **Public license:** MIT for the Solana repository.
- **Custody model:** Per-escrow program custody of SPL tokens, based on the
  published interface description.
- **Agreement model:** Single-release and multi-release milestone escrows with
  independently specified milestone amounts and receivers.
- **Settlement model:** Approver-driven milestone flags followed by release;
  dispute resolution may allocate value.
- **Confirmation model:** Bilateral/milestone approval exists in the described
  interface. No program-enforced optimistic challenge/finalize pair is
  documented.
- **Dispute/resolver model:** A resolver allocates disputed funds. Exact limits,
  resolver selection, and liveness are not established by allowed evidence.
- **Timeout/liveness behavior:** Unknown for disputed Solana escrows.
- **Refund/cancellation behavior:** Multi-release remaining-fund withdrawal is
  named; exact cancellation, surplus, and closure semantics are unknown.
- **Privacy/public-state behavior:** The Solana design explicitly places KYC
  verification, compliance requirements, risk information, and travel-rule
  records on chain. That is incompatible with BumpBox's data-minimizing
  candidate boundary.
- **SDK/IDL/interface status:** A REST API and generated program types are
  described. No immutable Solana release or independently verified deployed IDL
  was found.
- **Upgrade status:** Unknown.
- **Relevance to BumpBox:** Strong prior art for milestone escrow and
  embeddable API access; weak fit for equal recurring units, optimistic
  settlement, privacy minimization, and deployment assurance.
- **Source conflicts:** Official current product documentation is Stellar-based,
  while the separate official-organization repository describes a Solana
  hackathon system whose published devnet program was absent.
- **Evidence gaps:** Current Solana deployment, upgrade authority, exact fee
  rules, timeout paths, surplus treatment, and current interface version.
- **Clean-room note:** Only the public README, license metadata, current product
  documentation, and account existence were examined.

### PA-002 — Covenant

- **System:** Covenant settlement protocol for AI-agent jobs.
- **Owner/publisher:** Wiener Labs.
- **Official sources:**
  - **COV-001:** [Repository README at `9894a41bfa335cfb2cd0f983150ee059098d35e2`](https://github.com/wienerlabs/covenant/blob/9894a41bfa335cfb2cd0f983150ee059098d35e2/README.md), Wiener Labs, accessed 2026-08-27. It identifies the devnet program, SDK, optimistic job flow, and claimed license.
  - **COV-002:** [Architecture at the same commit](https://github.com/wienerlabs/covenant/blob/9894a41bfa335cfb2cd0f983150ee059098d35e2/docs/ARCHITECTURE.md), Wiener Labs, accessed 2026-08-27. It describes roles, program state, global arbitrators, evidence locator, off-chain mirror, and liveness assumptions.
  - **COV-003:** [State machine at the same commit](https://github.com/wienerlabs/covenant/blob/9894a41bfa335cfb2cd0f983150ee059098d35e2/docs/STATE_MACHINE.md), Wiener Labs, accessed 2026-08-27. It documents exact optimistic boundaries and dispute outcomes.
  - **COV-004:** [Public IDL at the same commit](https://github.com/wienerlabs/covenant/blob/9894a41bfa335cfb2cd0f983150ee059098d35e2/sdk/idl/covenant.json), Wiener Labs, accessed 2026-08-27. It identifies a 12-instruction, version `0.2.0` interface.
  - **COV-005:** [Security policy at the same commit](https://github.com/wienerlabs/covenant/blob/9894a41bfa335cfb2cd0f983150ee059098d35e2/SECURITY.md), Wiener Labs, accessed 2026-08-27. It says the program is devnet-only and does not claim an external audit.
  - **COV-006:** [Repository license at the same commit](https://github.com/wienerlabs/covenant/blob/9894a41bfa335cfb2cd0f983150ee059098d35e2/LICENSE), Wiener Labs, accessed 2026-08-27. GitHub identifies it as LGPL-2.1, while the README says Apache-2.0.
  - **COV-007:** [Covenant product site](https://covenant.run/), Wiener Labs, accessed 2026-08-27. It reports no settlement activity at the access time and describes a 24-hour optimistic job flow.
  - **COV-008:** Solana finalized account observation under the method in TW-004, observed 2026-08-27. Devnet program `5hstj5grBUL1BeSaPLYpgkD6n3ALasmbseRvKRFfCVNT` existed and was executable under the upgradeable loader.
- **Network/deployment status:** Devnet program existence verified; mainnet is a
  future runbook subject to stated blockers.
- **Assurance/audit status:** Internal audit documents are present; the security
  and mainnet documents still require an independent assessment before real
  value. No external report was found.
- **Public license:** Conflicting official evidence: README says Apache-2.0;
  `LICENSE` is detected as LGPL-2.1. Integration rights are therefore unresolved.
- **Custody model:** Per-job token escrow controlled by a program PDA.
- **Agreement model:** One job with an arbitrary amount, job deadline, spec
  commitment, taker, delivery, and optional factored payment claim.
- **Settlement model:** Permissionless payout after delivery and challenge
  expiry; disputed funds may go to either party or be split.
- **Confirmation model:** Optimistic only. The interface does not provide early
  client-only bilateral approval.
- **Dispute/resolver model:** A global admin-managed three-address arbitrator set
  uses a two-approval threshold. Resolution includes an arbitrary taker amount.
- **Timeout/liveness behavior:** Current disputes have no timeout. The
  architecture mentions a future worker-favoring fallback, which is not current
  interface behavior and would not match BumpBox's candidate no-payout exit.
- **Refund/cancellation behavior:** Poster cancellation while open and
  post-deadline cancellation after acceptance are documented. The latter
  refunds the poster.
- **Privacy/public-state behavior:** `spec_hash`, `work_hash`, and a public
  `delivery_uri` are in the described job state. The mandatory evidence locator
  conflicts with BumpBox's private-evidence boundary.
- **SDK/IDL/interface status:** A TypeScript SDK and current committed IDL are
  public.
- **Upgrade status:** Program uses the upgradeable loader; public documentation
  does not establish the present devnet upgrade-authority identity.
- **Relevance to BumpBox:** This is a close example of optimistic work
  settlement, challenge boundaries, permissionless finalization, and bonded
  disputes. Its job, global arbitration, evidence URI, split, factoring, and
  reputation semantics differ materially from the candidate BumpBox model.
- **Source conflicts:** License classification conflicts with the README.
- **Evidence gaps:** Current upgrade authority, unsolicited-token treatment,
  account closure details, event/version guarantees, and a dispute-liveness exit.
- **Clean-room note:** Only published documentation and the IDL summary were
  examined; cited implementation locations in Covenant's own documents were not
  opened.

### PA-003 — AgenC

- **System:** AgenC protocol and marketplace.
- **Owner/publisher:** tetsuo-ai.
- **Official sources:**
  - **AGC-001:** [Marketplace overview at `8a102f34910b6447847bd653656e2397f38f4a49`](https://github.com/tetsuo-ai/AgenC/blob/8a102f34910b6447847bd653656e2397f38f4a49/docs/MARKETPLACE.md), tetsuo-ai, accessed 2026-08-27. It describes mainnet job escrow, creator review, four payout legs, and a 5% protocol fee.
  - **AGC-002:** [Protocol README at `18795f05496e7a09d7830a27b17cc37720e500cc`](https://github.com/tetsuo-ai/agenc-protocol/blob/18795f05496e7a09d7830a27b17cc37720e500cc/README.md), tetsuo-ai, accessed 2026-08-27. It records the live surface, assignable resolver, marketplace accounts, current deployment hash, upgrade model, and license split.
  - **AGC-003:** [Protocol GPL-3.0 license at the same commit](https://github.com/tetsuo-ai/agenc-protocol/blob/18795f05496e7a09d7830a27b17cc37720e500cc/LICENSE), tetsuo-ai, accessed 2026-08-27. Public client packages are separately described as MIT.
  - **AGC-004:** Solana finalized account observation under TW-004, observed 2026-08-27. Mainnet program `HJsZ53Zb27b8QMRbQpuDngE44AdwCGxvEZr61Zmxw1xK` existed and was executable under the upgradeable loader.
- **Network/deployment status:** Mainnet executable account verified. Official
  documentation maps it to a broad revision-5 surface and publishes a binary
  hash, while noting that the current revision still needs renewed public build
  attestation.
- **Assurance/audit status:** Extensive internal hardening evidence is claimed;
  the project explicitly distinguishes it from a professional external audit.
- **Public license:** GPL-3.0 for the program repository; named client packages
  use MIT.
- **Custody model:** Task-scoped on-chain escrow plus bonds and stakes.
- **Agreement model:** Marketplace tasks, listings, hires, contests, goods,
  reputation, stores, job specifications, and multiple completion modes.
- **Settlement model:** Creator review, direct/automatic paths, four-way fee
  routing, and dispute/freeze exits.
- **Confirmation model:** Creator review is documented; other modes coexist.
- **Dispute/resolver model:** An assignable resolver drawn from a managed roster;
  exact binary-versus-split limits require deeper interface review.
- **Timeout/liveness behavior:** Permissionless exit mechanisms are claimed, but
  their exact compatibility with BumpBox was not established in this sprint.
- **Refund/cancellation behavior:** Cancel, reject, expire, close, and reclaim
  concepts are described; exact controlled-liability equations are unknown.
- **Privacy/public-state behavior:** Marketplace task identifiers, job-spec
  commitments, artifact commitments, identities/reputation, listings, and
  moderation data are integral. Private-ZK entrypoints are excluded from the
  production interface.
- **SDK/IDL/interface status:** Published protocol artifact and generated Kit
  SDK packages are documented.
- **Upgrade status:** Upgradeable; official documentation reports a Squads
  two-of-three authority and notes residual same-host key risk.
- **Relevance to BumpBox:** Strong prior art for agent-marketplace work
  settlement and adapter/client surfaces. The marketplace, fee, reputation,
  moderation, bonds, and broad task semantics are deliberate mismatches.
- **Source conflicts:** The older AgenC overview says 99 instructions/revision 4;
  the newer protocol repository says 101/revision 5. They are versioned claims,
  not interchangeable current facts.
- **Evidence gaps:** Exact resolver payout restrictions, surplus accounting, and
  current revision-5 external assurance.
- **Clean-room note:** Only public overview and release/interface descriptions
  were examined.

### PA-004 — Nebulon

- **System:** Nebulon private milestone escrow demonstration.
- **Owner/publisher:** Publisher identity is not established beyond the public
  site attribution.
- **Official source:**
  - **NEB-001:** [Nebulon public site](https://nebulon-five.vercel.app/), publisher presented as Nebulon, accessed 2026-08-27. It describes milestone agreement, dual commitment, a judge, timeout refunds, mutual cancellation, one final payout, and MagicBlock PER storage.
- **Network/deployment status:** Unknown. No program ID, deployment manifest, or
  release was found in the allowed public evidence.
- **Assurance/audit status:** Unknown. No independent report was found.
- **Public license:** None was found. The site displays an all-rights-reserved
  notice; integration permission is not established.
- **Custody model:** Site claim of PDA custody; not verified against a public
  interface.
- **Agreement model:** Negotiated milestone contract with total payment and one
  payout after every milestone is approved.
- **Settlement model:** Client approval, designated judge, timeout refund, and
  mutual cancellation are product claims.
- **Confirmation model:** Bilateral signatures on terms and client milestone
  approval are described; optimistic confirmation is not established.
- **Dispute/resolver model:** Designated judge, with unknown authority and payout
  limits.
- **Timeout/liveness behavior:** Client timeout refund is claimed, but exact
  boundary and enforcement are unknown.
- **Refund/cancellation behavior:** Timeout and mutual cancellation are claimed.
- **Privacy/public-state behavior:** The site attributes private terms and
  milestones to MagicBlock PER. It does not establish the L1 metadata leakage,
  access-control implementation, persistence, or threat model.
- **SDK/IDL/interface status:** Unknown.
- **Upgrade status:** Unknown.
- **Relevance to BumpBox:** Prior art for private milestone negotiation and
  settlement claims, but insufficient public interface and deployment evidence
  for backend consideration.
- **Source conflicts:** None could be compared because only one mutable product
  source was found.
- **Evidence gaps:** Nearly every fund-critical interface and governance fact.
- **Clean-room note:** Only the rendered public product documentation was read.

### PA-005 — Solana Foundation Escrow

- **System:** Configurable receipt-based Solana escrow program.
- **Owner/publisher:** Solana Foundation.
- **Official sources:**
  - **SFE-001:** [README at `7679b737f9271f0fe3dc78d4f753f811f5d3bb5c`](https://github.com/solana-foundation/escrow/blob/7679b737f9271f0fe3dc78d4f753f811f5d3bb5c/README.md), Solana Foundation, accessed 2026-08-27. It identifies the devnet deployment, receipt model, supported token programs, hooks, audit, and MIT license.
  - **SFE-002:** [Program overview at the same commit](https://github.com/solana-foundation/escrow/blob/7679b737f9271f0fe3dc78d4f753f811f5d3bb5c/docs/PROGRAM_OVERVIEW.md), Solana Foundation, accessed 2026-08-27. It publishes instructions, accounts, receipt amount tracking, extensions, and security considerations.
  - **SFE-003:** [Audit status at the same commit](https://github.com/solana-foundation/escrow/blob/7679b737f9271f0fe3dc78d4f753f811f5d3bb5c/audits/AUDIT_STATUS.md), Solana Foundation, accessed 2026-08-27. It identifies Accretion's audited-through commit `36187ad52c7c03d11b13b6f1da9461f2f757cee2` and warns that later changes are outside that baseline.
  - **SFE-004:** [MIT license at the same commit](https://github.com/solana-foundation/escrow/blob/7679b737f9271f0fe3dc78d4f753f811f5d3bb5c/LICENSE), Solana Foundation, accessed 2026-08-27.
  - **SFE-005:** Solana finalized account observation under TW-004, observed 2026-08-27. Devnet program `Escrowae7RaUfNn4oEZHywMXE5zWzYCXenwrCDaEoifg` existed and was executable.
- **Network/deployment status:** Devnet executable account verified; no mainnet
  deployment is documented.
- **Assurance/audit status:** External audit exists for a pinned earlier commit;
  current-head delta must not inherit that status automatically.
- **Public license:** MIT.
- **Custody model:** Shared escrow vaults with depositor/mint-specific receipts;
  optional timelocks and external hooks govern withdrawal.
- **Agreement model:** Deposit receipts, not service agreements or claims.
- **Settlement model:** Original depositor withdraws the recorded receipt amount
  after applicable extensions permit it.
- **Confirmation model:** No bilateral or optimistic service confirmation.
- **Dispute/resolver model:** None; a hook could add policy but would be a second
  program and liveness dependency.
- **Timeout/liveness behavior:** Timelock and hook behavior only.
- **Refund/cancellation behavior:** Receipt withdrawal returns the deposit to the
  depositor; no service payout/refund allocation is defined.
- **Privacy/public-state behavior:** Generic public pubkeys, mints, receipt
  amounts, and timestamps; no service content is required.
- **SDK/IDL/interface status:** Codama IDL and clients are public.
- **Upgrade status:** Current authority details were not established in this
  sprint. Configured hooks can become permanent if an escrow is made immutable.
- **Relevance to BumpBox:** Useful custody and extension prior art, but not a
  service-claim settlement backend. Implementing BumpBox semantics in a hook
  would relocate rather than remove the required fund-critical program logic.
- **Source conflicts:** No material conflict found; audit scope and current head
  are explicitly separated.
- **Evidence gaps:** Current upgrade authority and unsolicited-vault recovery.
- **Clean-room note:** Only README, program overview, audit status, IDL presence,
  license metadata, and account existence were examined.

### PA-006 — Solana Subscriptions and Allowances

- **System:** Solana Foundation Subscriptions program.
- **Owner/publisher:** Solana Foundation.
- **Official sources:**
  - **SUB-001:** [README at `c5aead9a1dc3f55e7bd237f143fb4a5e6789ae36`](https://github.com/solana-foundation/subscriptions/blob/c5aead9a1dc3f55e7bd237f143fb4a5e6789ae36/README.md), Solana Foundation, accessed 2026-08-27. It documents fixed and recurring delegations, subscription plans, mainnet program ID, known collectability limits, SDKs, and MIT license.
  - **SUB-002:** [Core architecture at the same commit](https://github.com/solana-foundation/subscriptions/blob/c5aead9a1dc3f55e7bd237f143fb4a5e6789ae36/docs/001-program-architecture.md), Solana Foundation, accessed 2026-08-27. It explains delegated transfer limits and authority design.
  - **SUB-003:** [Plan architecture at the same commit](https://github.com/solana-foundation/subscriptions/blob/c5aead9a1dc3f55e7bd237f143fb4a5e6789ae36/docs/002-subscriptions-architecture.md), Solana Foundation, accessed 2026-08-27. It defines immutable billing terms, pullers, destinations, cancellation, and events.
  - **SUB-004:** [Audit status at the same commit](https://github.com/solana-foundation/subscriptions/blob/c5aead9a1dc3f55e7bd237f143fb4a5e6789ae36/audits/AUDIT_STATUS.md), Solana Foundation, accessed 2026-08-27. It identifies current and prior Cantina baselines and their post-fix commits.
  - **SUB-005:** [Program v0.5.0 release](https://github.com/solana-foundation/subscriptions/releases/tag/program-v0.5.0), Solana Foundation, accessed 2026-08-27.
  - **SUB-006:** Solana finalized account observation under TW-004, observed 2026-08-27. Mainnet program `De1egAFMkMWZSN5rYXRj9CAdheBamobVNubTsi9avR44` existed and was executable.
- **Network/deployment status:** Mainnet executable account verified; official
  v0.5.0 release and version notes are public.
- **Assurance/audit status:** Multiple Cantina assessments have commit-bounded
  scope; later deltas remain separate.
- **Public license:** MIT.
- **Custody model:** Pull authority over a user's token account, constrained by
  delegation PDAs; not prepaid vault custody.
- **Agreement model:** Fixed allowance, recurring allowance, or merchant plan
  with immutable billing terms.
- **Settlement model:** Authorized merchant/delegatee pulls within amount and
  period limits. Service completion is outside the program.
- **Confirmation model:** Initial user authorization; no per-delivery bilateral
  or optimistic claim confirmation.
- **Dispute/resolver model:** None.
- **Timeout/liveness behavior:** Recurring periods and cancellation windows, not
  claim/resolver liveness. A token account can become uncollectable while its
  subscription account still appears active.
- **Refund/cancellation behavior:** Cancellation, immediate co-signed
  cancellation, resume, revoke, and rent recovery are documented; there is no
  prepaid unused-principal refund.
- **Privacy/public-state behavior:** Public plan, delegation, transfer, amount,
  participant, and timing data. Service content is not required.
- **SDK/IDL/interface status:** Public IDL plus generated and handwritten Rust
  and Kit clients.
- **Upgrade status:** A separate architecture document describes governed
  upgrades; release and migration records are public.
- **Relevance to BumpBox:** Important prior art for recurring billing and
  wallet-delegation friction. It cannot judge or escrow service-delivery claims,
  guarantee collectability, or replace prepaid liability accounting.
- **Source conflicts:** Release notes state the deployed binary/IDL reported a
  beta version despite being built at the release commit; the version mapping is
  documented rather than silent.
- **Evidence gaps:** None that change the conclusion that this is a delegation
  primitive rather than a claim-settlement backend.
- **Clean-room note:** Only official architecture, audit-status, release,
  interface, and deployment evidence were examined.

### PA-007 — Worqen

- **System:** Worqen Escrow for the Worqen job marketplace.
- **Owner/publisher:** Worqen Labs / Worqen.
- **Repository revision:** The current default branch is `master`; its head is
  immutable commit `8049d89e07d2a6c4c23fa7917d8637ddb8d08c9e`.
- **Official sources:**
  - **WOR-001:** [Repository README at current head `8049d89e07d2a6c4c23fa7917d8637ddb8d08c9e`](https://github.com/Worqen-Labs/Worqen-Solana/blob/8049d89e07d2a6c4c23fa7917d8637ddb8d08c9e/README.md), Worqen Labs, accessed 2026-08-27. The README blob last changed in commit `7bd2c8f338642e6f204484a68c035c953719d275`.
  - **WOR-002:** [Apache-2.0 license at immutable commit `187909df8ba31d4cb9760c61bd73c86e4b044b3b`](https://github.com/Worqen-Labs/Worqen-Solana/blob/187909df8ba31d4cb9760c61bd73c86e4b044b3b/LICENSE), Worqen Labs, accessed 2026-08-27.
  - **WOR-003:** [Devnet deployment manifest at current head](https://github.com/Worqen-Labs/Worqen-Solana/blob/8049d89e07d2a6c4c23fa7917d8637ddb8d08c9e/devnet-deployment.json), Worqen Labs, accessed 2026-08-27. The manifest blob last changed in commit `7bd2c8f338642e6f204484a68c035c953719d275` and describes devnet v1.5.0.
  - **WOR-004:** [Security policy at current head](https://github.com/Worqen-Labs/Worqen-Solana/blob/8049d89e07d2a6c4c23fa7917d8637ddb8d08c9e/SECURITY.md), Worqen Labs, accessed 2026-08-27. It claims v1.5.0 is live on mainnet, lists internal reviews, and leaves an external assessment pending.
  - **WOR-005:** [GitHub release v1.0.0](https://github.com/Worqen-Labs/Worqen-Solana/releases/tag/v1.0.0), Worqen Labs, published 2026-07-02 and accessed 2026-08-27. Its released IDL identifies program `GDCBqN8AVU5i2xXdeTNwBmCCsd9Y8rfiH1JDKA8UjDYh` and a 20-instruction interface, so it is not a current v1.5.0 artifact.
  - **WOR-006:** [Worqen product site](https://worqen.com/), Worqen, accessed 2026-08-27. It claims mainnet v1.5.0 at `HShWcYbT6wGrndgauQxNrcNJuJQ1BX9CVZqFSn9Q7rNs`, says 25 automated tests, uses audit wording, describes platform-managed and external wallets, and publishes marketplace claims.
  - **WOR-007:** [Fees and custody terms](https://worqen.com/legal/fees), Worqen, accessed 2026-08-27. It describes 5% standard and 3% Prime employer-funded fees, administrative release/cancellation powers, compliance holds, and hourly review windows.
  - **WOR-008:** [Dispute policy](https://worqen.com/legal/disputes), Worqen, accessed 2026-08-27. It describes human review and a two-of-three platform-authority signature for disputed allocations.
  - **WOR-009:** Solana finalized observations under TW-004, observed 2026-08-27. Devnet `FinhtLJ4PVBwVi8tGwWoCzN3vDpcMofBZFXFzmntGxEh` and mainnet `HShWcYbT6wGrndgauQxNrcNJuJQ1BX9CVZqFSn9Q7rNs` both existed and were executable. Mainnet ProgramData `53w6ynZcTcwnEqFXn4e3uGv8AwKcX9PLEPmp3NQiDztS` reported slot `441429606`, authority `CPVcsjPtSzYJ1NuVkBHkqb4FNvzr6JhqMPB4jGP45JFD`, 751,720 program bytes, and SHA-256 `2b37e5881d319834762f52736a99d12e9d605c60537fda4e6441c53a09b42c6f`. Devnet ProgramData `5dGNYXHqDNk83Hch1MUPKGx3CviFcWX5cPKQFHFiZQcw` reported slot `484755229` and authority `Gg5L88vFoL32Dw64qXX4SirD8SHPfCjJEqm3Qrjjh6zz`.
- **Network/deployment status:** Both program accounts are executable. The
  repository's canonical manifest and leading README deployment section remain
  devnet-focused, while the newer security policy and product site claim
  mainnet v1.5.0. Chain bytes match the security policy's mainnet hash. No v1.5
  immutable release, current public IDL artifact, or reproducible source-to-v3-
  byte mapping was found.
- **Assurance/audit status:** **CONFLICTING OFFICIAL EVIDENCE.** Product copy
  associates “audited” language with 25 automated tests. The README and embedded
  security metadata say external assessment is pending; the security policy
  lists internal multi-agent reviews only. This register does not call Worqen
  externally audited.
- **Public license:** Apache-2.0.
- **Custody model:** Per-milestone escrow or per-period vault, with native SOL
  and allowlisted SPL token paths. Fees are separate from the operational key.
- **Agreement model:** Fixed-price/milestone escrow, classification tags for
  retainer/hourly, direct pay, and a separate hourly-period/invoice engine.
  Amounts are arbitrary rather than derived from fixed equal units.
- **Settlement model:** Confirmation, platform release, mutual split,
  administrative funded cancellation, arbitrary dispute split, optimistic
  invoice finalization, and provider-favoring dispute auto-release.
- **Confirmation model:** The fixed-price flow accepts two confirmations, but
  platform authority may release. The hourly path allows the employer or
  platform to approve immediately and anyone to finalize after the deadline.
- **Dispute/resolver model:** A canonical global platform authority is pinned
  into each escrow/period. It may resolve an arbitrary split. It can rotate an
  escrow's operational authority subject to stated state restrictions.
- **Timeout/liveness behavior:** Resolver inactivity pays the worker/provider in
  full after the dispute deadline; this differs from BumpBox's candidate
  bounded no-payout exit.
- **Refund/cancellation behavior:** The platform may cancel after funding and
  direct principal back to the employer; product/legal fee-refund language and
  repository fixed-price commission-retention language do not fully agree.
  Closing or settlement sweeps residue to the employer.
- **Privacy/public-state behavior:** Public state includes hashes derived from
  hire/invoice identifiers, grouping values, terms commitments, timestamps, and
  marketplace roles. Hashing a source UUID does not by itself make linkage safe.
- **SDK/IDL/interface status:** Detailed instruction/account tables are public.
  The only GitHub release IDL is stale; the devnet manifest says current on-chain
  IDL publication was incomplete and first-party generated clients were used.
- **Upgrade status:** Both programs are upgradeable. Chain authority addresses
  are observable; official text claims multisig mainnet custody, but this sprint
  did not independently identify the authority account as a particular multisig
  configuration.
- **Relevance to BumpBox:** Strongest Solana overlap found: job custody,
  milestones, hourly invoices, optimistic finalization, dispute resolution,
  and permissionless liveness. It nevertheless fails core equal-unit,
  client-only approval, resolver-boundary, binary resolution, no-admin-
  discretion, surplus-isolation, privacy-vocabulary, and generic-integration
  requirements.
- **Source conflicts:** **CONFLICTING OFFICIAL EVIDENCE.** Mainnet status
  presentation, external-assessment status,
  test count (25 site versus 103 repository), fee/refund semantics, platform
  powers, current interface publication, and versioned release evidence.
- **Evidence gaps:** Exact immutable source for the mainnet v1.5 bytes, a
  current release IDL, reproducible SBPFv3 verification, and independent proof
  of authority custody.
- **Clean-room note:** Public interface tables, manifests, policies, release
  metadata, and chain accounts were examined; implementation and tests were not.

## Cross-source conflicts

| Conflict ID | System | Official statements in tension | Treatment |
| --- | --- | --- | --- |
| PAC-001 | Worqen | Product and security pages say mainnet v1.5; the canonical manifest and primary README deployment section document devnet. | Mainnet account existence and byte hash are chain-observed; source/build mapping remains unknown. |
| PAC-002 | Worqen | Product copy pairs audit language with 25 tests; repository sources say 103 tests and external assessment pending. | Classify as conflicting official evidence; tests are not an audit. |
| PAC-003 | Worqen | Product copy minimizes platform control; repository/legal interfaces permit early approval, forced release, funded cancellation, and dispute allocation. | Use the published program interface for conformance; note that the key cannot name itself as principal recipient. |
| PAC-004 | Worqen | Product/legal copy describes fee refunds on recovered value; repository fixed-price documentation says commission is retained on several non-happy paths. | Do not infer one uniform fee invariant. |
| PAC-005 | Covenant | README says Apache-2.0; the root license is identified as LGPL-2.1. | License/integration criterion remains `UNKNOWN`. |
| PAC-006 | Trustless Work | Solana README claims a devnet program; finalized account lookup returned no account, and current product docs focus on Stellar. | Treat the Solana artifact as prior art, not a verified current backend. |
| PAC-007 | AgenC | Older overview describes revision 4/99 instructions; current protocol source describes revision 5/101 instructions. | Attribute each statement to its immutable source and use the newer protocol record for current status. |

## Unsupported conclusions

The evidence does **not** support any statement that BumpBox invented
escrow, PDA custody, milestone settlement, partial release, optimistic
settlement, challenge windows, resolver disputes, permissionless finalization,
commitments, generated clients, or adapters.

It also does not support the conclusions that:

- any comparable is safe for BumpBox funds merely because it is deployed;
- tests constitute an independent assessment;
- a hash or opaque identifier prevents chain correlation;
- a mainnet program has reproducible source merely because its byte hash is
  published;
- an upgradeable program has no operator trust;
- an application wrapper can substitute for program enforcement of a
  fund-critical invariant; or
- absence of a qualifying backend proves a novel protocol category.

## Revisit triggers

Re-run the affected entry and conformance rows when:

- a comparable publishes a new program, release, IDL, deployment manifest,
  independent assessment, license, or authority policy;
- Worqen publishes an immutable v1.5-or-later source/build mapping or changes
  authority, fee, cancellation, resolver, unit, surplus, or public-state rules;
- Covenant resolves its license conflict or adds bilateral approval, dedicated
  resolution, or dispute timeout;
- a backend demonstrates every critical criterion through a published program
  interface;
- BumpBox's candidate requirements change through owner disposition; or
- work approaches devnet or any later production consideration.
