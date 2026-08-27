# Settlement-Backend Conformance

## Scope

This research artifact asks whether a public settlement backend can enforce the
candidate BumpEnclave fund semantics without a fork, hidden application policy,
or marketplace coupling. It does not accept those candidate semantics, select a
backend, authorize implementation, or assess production safety.

Source IDs below resolve through the [prior-art register](prior-art-register.md).
All mutable evidence was accessed on 2026-08-27.

## Candidate BumpEnclave conformance requirements

The gate applies to one agreement containing fixed, equally priced service
units; exact integer base-unit accounting; one unresolved claim; client-only
bilateral approval; optimistic challenge and permissionless finalization;
agreement-selected resolution; binary resolution of the submitted amount; a
bounded resolver-failure exit; zero protocol fee; standard SPL Token; one
valueless test mint; controlled-liability and surplus separation; minimal public
vocabulary; and an independently usable source platform.

These are owner directives and candidate requirements, not owner disposition of
protocol ADRs.

## Severity definitions

- **Critical:** A mismatch may change who can move principal, how much moves,
  when it moves, whether it can remain locked, or what private/source semantics
  become public. Every critical row must pass for an integration recommendation.
- **Important:** Affects maintainability, assurance, operability, integration
  cost, or migration, but cannot compensate for a critical failure.

## Status definitions

- **PASS:** A published program interface or independently observed deployment
  establishes enforcement of the candidate requirement.
- **FAIL:** The interface omits the behavior or enforces materially different
  behavior. An application convention cannot change this status.
- **UNKNOWN:** Allowed public evidence is insufficient or conflicting.
- **NOT_APPLICABLE:** The criterion is genuinely outside the candidate's role;
  it is not a substitute for a missing required behavior.

## Evidence rules

1. Program/interface enforcement is required for fund-critical `PASS` results.
2. Product copy may establish a source claim, not program enforcement.
3. A UI restriction, API promise, keeper, or database rule is off-chain policy.
4. An executable account proves deployment existence, not interface identity,
   assurance, correct authority custody, or source reproducibility.
5. Automated tests do not establish an independent assessment.
6. Conflicting official evidence yields `UNKNOWN` unless an independent chain
   observation resolves only the disputed fact.
7. The clean-room boundary wins over completeness; implementation source was not
   opened to convert an unknown into a result.

## Full Worqen matrix

| Criterion | Severity | BumpEnclave requirement | Comparable evidence | Status | Reason | Distortion needed | Risk | Source |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C-01 Fixed equal-unit enforcement | Critical | Enforce `claim_amount = unit_price × claimed_units` inside one agreement. | Worqen accepts arbitrary milestone amounts and arbitrary hourly invoice net amounts. Period caps limit totals but do not derive invoices from one fixed unit price. | FAIL | An amount cap is not equal-unit multiplication. | Maintain units and compute/validate every claim off chain, or fork the program. | Accounting; product | WOR-001, WOR-003 |
| C-02 Exact controlled funding | Critical | Record deterministic principal and reject instruction-level accidental overfunding. | Fixed escrow deposits the recorded amount plus commission once. Hourly funding transfers the exact gap to the gross cap and applies caller `max_fund_amount`. | PASS | The published token-path interfaces bind accepted funding to recorded values. | None for this criterion; BumpEnclave would still remove the fee leg. | Security; accounting | WOR-001 |
| C-03 One unresolved claim | Critical | Enforce at most one unresolved service claim per agreement. | Milestones are separate escrow accounts. An hourly period supports many concurrently live invoice PDAs. | FAIL | No agreement-wide single-unresolved-claim guard exists. | Serialize invoices in an off-chain coordinator or fork state/guards. | Double settlement; denial of service | WOR-001, WOR-003 |
| C-04 Bilateral authority | Critical | Only the client may approve a bilateral claim. | Fixed release permits platform authority; hourly early approval permits employer or platform. | FAIL | A platform key can act before the client's exclusive approval boundary. | Trust the operator not to call a valid instruction, or fork authorization. | Unauthorized payout | WOR-001 |
| C-05 Optimistic challenge semantics | Critical | Client challenge before a deadline and permissionless finalization at the complementary boundary. | Hourly invoice dispute requires `now < release_at`; finalization requires `now >= release_at` and is permissionless. | PASS | The published interface provides complementary enforced boundaries for the hourly engine. | None for this criterion. | Timing; liveness | WOR-001 |
| C-06 Dedicated resolver boundary | Critical | Resolver is explicitly agreed for an agreement and is not a global marketplace operations key. | A canonical `Config.platform_authority` is globally selected and pinned into each escrow/period; callers do not choose it. | FAIL | The stored per-account key is a snapshot of a global marketplace authority, not an agreement-selected resolver. | Accept Worqen operations as resolver or fork configuration/creation. | Authority concentration | WOR-001, WOR-008 |
| C-07 Resolver amount immutability | Critical | Resolver only accepts or rejects the exact submitted claim amount. | Dispute instructions accept an `employee_share` and can divide principal. | FAIL | Resolver discretion changes the amount rather than selecting a binary outcome. | Encode binary behavior as an unenforced operator promise or fork. | Principal allocation | WOR-001, WOR-008 |
| C-08 Resolver-liveness compatibility | Critical | A bounded resolver failure follows the candidate no-payout/client-safe exit. | After the dispute deadline, any caller releases the full remaining worker amount. | FAIL | Inactivity favors the provider rather than producing no payout. | Change the BumpEnclave policy or fork the timeout transition. | Liveness; wrongful payout | WOR-001 |
| C-09 No administrator principal discretion | Critical | No administrator/operator may release, cancel, split, withdraw, or redirect funded principal outside the selected policy. | Platform authority can release, approve hourly invoices, cancel funded escrows, and choose dispute shares. It cannot name itself as principal recipient, but it chooses between predetermined parties. | FAIL | Predetermined destinations do not remove settlement discretion. | Trust the platform's operational procedure or fork the authority surface. | Privilege abuse | WOR-001, WOR-007, WOR-008 |
| C-10 Controlled-liability accounting | Critical | Payout/refund derives from recorded program liability, not raw vault balance. | Token flows record escrow amounts, remaining value, funded gross, and outstanding invoice liabilities. | PASS | For the standard SPL paths in scope, primary obligations are represented by state rather than inferred solely from the token-account balance. | None for liability calculation; surplus disposition still fails C-11. | Accounting | WOR-001, WOR-003 |
| C-11 Surplus isolation | Critical | Unsolicited same-mint tokens affect neither provider earnings nor controlled client refund liability. | Closing/settlement documentation sweeps vault residue to the employer; no separate surplus ledger or neutral recovery rule is published. | FAIL | Unknown deposits become an employer/client windfall rather than separate surplus. | Add a wrapper convention that cannot stop the program sweep, or fork accounting. | Misallocated tokens | WOR-001 |
| C-12 Privacy-compatible public state | Critical | Require no service description, readable evidence, private source ID, raw UUID, job ID, dispute narrative, or person-linked private timestamp. | Public accounts/events use hashes derived from hire and invoice IDs, group identifiers, terms commitments, and dispute reason material. | FAIL | Hashing a source identifier preserves equality/correlation risk and marketplace vocabulary remains required. | Create synthetic marketplace identifiers and accept new linkage, or fork the schema. | Privacy; data minimization | WOR-001 |
| C-13 Zero-fee prototype | Critical | A zero protocol fee is valid with no unavoidable fee transfer. | Published creation/opening guards require basis points no greater than 1000 and state no positive minimum. | PASS | Zero lies within the documented enforced range, although Worqen product policy charges fees. | Configure zero and avoid product defaults; verify against a current IDL before use. | Operational; version risk | WOR-001, WOR-007 |
| C-14 Standard SPL Token compatibility | Critical | Support the original SPL Token Program and a valueless test mint without requiring Token-2022, SOL, or stablecoins. | Token variants use allowlisted SPL mints; native SOL is optional. | PASS | The program supports standard SPL token accounts. A configuration authority would still need to allowlist the test mint. | Obtain operator allowlisting and use token paths only. | Integration; governance | WOR-001, WOR-003 |
| C-15 Generic integration boundary | Critical | Integrate without importing marketplace, employment, reputation, or source-platform semantics. | Accounts and flows use employer/employee/platform roles, hire-derived hashes, milestone groups, invoice references, global allowlists, and a platform treasury/authority. | FAIL | A generic adapter would have to impersonate Worqen marketplace facts and authority. | Adopt the marketplace model, or fork/remove those fields and roles. | Product coupling; privacy | WOR-001 |
| C-16 License and integration rights | Critical | Public license permits independent client integration. | Repository license is Apache-2.0 at immutable commit `187909df8ba31d4cb9760c61bd73c86e4b044b3b`. | PASS | The license grants public software rights subject to its terms; BumpEnclave's own license remains unresolved. | Comply with attribution/notice obligations if integrating. | Legal | WOR-002 |
| C-17 Deployment and upgrade evidence | Critical | Program ID, network, version, authority, and current deployment/source status are sufficiently established. | Mainnet/devnet accounts and mainnet byte hash are verified; official sources disagree in presentation, no v1.5 release/IDL is pinned, and README states SBPFv3 source verification remains open. | UNKNOWN | Deployment existence is established, but current source/interface reproducibility and authority custody are not. | Integrate against an unverified interface/version mapping. | Supply chain; upgrade; operations | WOR-001, WOR-003, WOR-004, WOR-005, WOR-006, WOR-009 |
| C-18 Source-platform independence | Critical | The authoritative service-record system remains usable when the settlement backend is unavailable. | Worqen documents direct program paths, but its marketplace backend is the canonical operational authority and dispute evidence is reviewed on the Service. No external-platform availability contract is published. | UNKNOWN | The source system's independent availability is an off-chain property not established for third-party adopters. | Build and prove an independent source system plus degraded-mode contract. | Availability; authority | WOR-001, WOR-007, WOR-008 |

### Worqen important criteria

| Criterion | Severity | BumpEnclave requirement | Comparable evidence | Status | Reason | Distortion needed | Risk | Source |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| I-01 Generated client | Important | Current generated client usable without application serialization ownership. | Repository mentions a Codama client, but no current public generated artifact is pinned. | UNKNOWN | First-party copies are referenced, not released as the current public contract. | Generate independently from a verified current IDL. | Compatibility | WOR-003 |
| I-02 IDL availability | Important | Immutable current IDL. | v1.0 release IDL is stale; v1.5 on-chain publication was described as incomplete. | FAIL | No immutable current interface artifact was found. | Derive from documentation or fetch an uncertain account. | Interface drift | WOR-003, WOR-005 |
| I-03 Current maintenance | Important | Maintained upstream. | Repository head was updated in August 2026. | PASS | Recent activity is visible. | None. | Maintenance | WOR-001 |
| I-04 Release history | Important | Versioned deployable/interface releases. | Only v1.0.0 release exists; deployed v1.5.0 has no matching release. | FAIL | Current deployment cannot be selected by an immutable release. | Pin a moving commit and private interface reconstruction. | Supply chain | WOR-005 |
| I-05 Documentation quality | Important | Coherent current technical documentation. | Detailed tables exist, but deployment, tests, fees, assurance, and powers conflict across sources. | UNKNOWN | Detail is high; coherence is insufficient for integration. | Maintain a local conflict map. | Operations | WOR-001, WOR-004, WOR-006, WOR-007 |
| I-06 Indexer guidance | Important | Finality, replay, and reconciliation rules. | Events and warnings are documented; no provider-neutral finalized reconciliation contract is established. | UNKNOWN | Event names are not a restart-safe indexing specification. | Design independent reconciliation. | Reliability | WOR-001 |
| I-07 Event versioning | Important | Explicit backward-compatible event versions. | Event inventory exists without per-event version fields/rules. | FAIL | Account versions do not version event payloads. | Maintain deployment-specific decoders. | Compatibility | WOR-001 |
| I-08 Account versioning | Important | Stored layout versions and migration rules. | Config, escrow, period, and invoice accounts carry version fields/reserved space. | PASS | Version markers are published, though migration policy remains deployment-specific. | None for markers. | Migration | WOR-001 |
| I-09 RPC neutrality | Important | No vendor-only SDK requirement. | Public RPC and standard program interfaces are documented; keyed RPC was suggested for IDL publication. | PASS | Core interaction is not described as vendor-exclusive. | Operate independent RPC/reconciliation. | Operations | WOR-001, WOR-003 |
| I-10 Refund/closure behavior | Important | Explicit terminal close and destination rules. | Close, settle, rent return, and residue destinations are described. | PASS | Behavior is documented, although residue violates C-11. | Accept or change surplus outcome. | Accounting | WOR-001 |
| I-11 Rent recipient | Important | Deterministic rent recipient. | Escrow rent generally returns to employer; invoice/period rent returns to recorded payer. | PASS | Recipient rules are stated. | Map them into client UX. | Operations | WOR-001 |
| I-12 Wallet UX | Important | Bound wallet friction and key custody. | Product offers external wallets and encrypted platform-managed keys. | PASS | Options exist, but managed keys add custody/recovery trust. | Adopt Worqen wallet service or build a separate wallet boundary. | Security; usability | WOR-006, WOR-007 |
| I-13 Fee sponsorship | Important | Optional sponsorship without authority leakage. | Callers pay network fees; no generic sponsor contract is documented. | UNKNOWN | Managed wallets may hide signing friction, not establish neutral sponsorship. | Add an external fee payer. | Abuse; operations | WOR-007 |
| I-14 Stablecoin assumptions | Important | Valueless prototype mint only. | Product and allowlist center on SOL and stablecoins, but program accepts allowlisted standard SPL mints. | PASS | Test-mint use is technically expressible if governance allowlists it. | Depend on platform allowlisting. | Governance | WOR-001 |
| I-15 External assessment | Important | Precise assurance scope. | External assessment pending; internal reviews and test counts are not substitutes. | FAIL | No independent report was found. | Accept prototype-only risk. | Security | WOR-004, WOR-006 |
| I-16 Multisig/timelock | Important | Verifiable authority custody and delay. | Mainnet multisig is claimed; chain shows an authority address, not its policy. No timelock evidence was found. | UNKNOWN | Custody implementation was not independently identified. | Trust operator claims or perform a separate authority review. | Upgrade risk | WOR-004, WOR-009 |

## Secondary Covenant matrix

| Criterion | Severity | BumpEnclave requirement | Comparable evidence | Status | Reason | Distortion needed | Risk | Source |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C-01 Fixed equal-unit enforcement | Critical | Derive claim value from one unit price and integer unit count. | A job stores one arbitrary `amount`; no unit fields or multiplication rule exist. | FAIL | One arbitrary job amount is not a recurring equal-unit agreement. | Split the agreement into off-chain jobs or fork the program. | Accounting; product | COV-002, COV-003, COV-004 |
| C-02 Exact controlled funding | Critical | Lock exactly recorded controlled principal. | `create_job` records and transfers the job `amount` into a per-job PDA. | PASS | Published state and transition tables bind funding to the recorded amount. | None for this criterion. | Accounting | COV-002, COV-003 |
| C-03 One unresolved claim | Critical | One unresolved service claim per recurring agreement. | A Covenant job has one delivery, but it has no parent recurring agreement. Multiple jobs would be coordinated only off chain. | FAIL | Mapping each Bump claim to a job loses program-enforced agreement serialization. | Off-chain grouping/locking or a program change. | Double settlement; liveness | COV-002, COV-003 |
| C-04 Bilateral authority | Critical | Client alone can approve before a bilateral review deadline. | There is no early approval instruction; poster may dispute, and anyone finalizes only after timeout. | FAIL | Optimistic silence is not bilateral client approval. | Wait every claim window or add a new instruction. | Usability; policy | COV-003, COV-004 |
| C-05 Optimistic challenge semantics | Critical | Client challenges before the boundary; anyone finalizes at/after it. | `raise_dispute` requires `now < challenge_end`; `finalize_payment` requires `now >= challenge_end`. | PASS | Complementary program-enforced inequalities are documented. | None for this criterion. | Timing | COV-003 |
| C-06 Dedicated resolver boundary | Critical | Agreement-selected resolver, not global operations. | Singleton config stores an admin-managed three-key arbitrator set used by all jobs. | FAIL | Resolver choice is global and mutable by admin. | Trust Covenant governance or fork per-agreement resolution. | Authority | COV-002, COV-003 |
| C-07 Resolver amount immutability | Critical | Binary approve/reject of the exact claim. | `Split { taker_amount }` permits an arbitrary partial award. | FAIL | Resolver changes payout quantity. | Operationally prohibit a valid outcome or fork. | Principal allocation | COV-002, COV-003 |
| C-08 Resolver-liveness compatibility | Critical | Bounded resolver failure reaches candidate no-payout exit. | Current disputed state has no timeout; a future worker-favoring resolution is discussed. | FAIL | Current funds can remain locked, and the stated future direction also differs. | Add an off-chain promise with no program force, or fork. | Locked funds; wrongful payout | COV-002 |
| C-09 No administrator principal discretion | Critical | No platform governance can choose principal allocation outside selected policy. | Admin rotates the global arbitrator set; arbitrators can choose full refund, full payout, or split. | FAIL | Governance controls who exercises broad settlement discretion. | Accept global governance or fork. | Privilege abuse | COV-002, COV-003 |
| C-10 Controlled-liability accounting | Critical | Use recorded liability, not raw token balance. | Job state records `amount`; documented settlement/refund uses that amount. | PASS | Primary liability is explicit in program state. | None for this criterion. | Accounting | COV-002, COV-003 |
| C-11 Surplus isolation | Critical | Ignore unsolicited same-mint balance for earnings/refunds. | Published architecture and IDL do not define surplus detection or recovery. | UNKNOWN | No allowed evidence establishes behavior. | Perform a current interface/black-box conformance test; do not assume. | Misallocation; trapped funds | COV-002, COV-004 |
| C-12 Privacy-compatible public state | Critical | No readable evidence locator or source identifiers. | Job state includes a fixed-size `delivery_uri` plus work/spec hashes and timestamps. | FAIL | A public evidence locator is mandatory in the published layout. | Publish an opaque URL anyway or fork the account schema. | Privacy; retention | COV-002, COV-003 |
| C-13 Zero-fee prototype | Critical | No unavoidable protocol-fee leg. | Current published program state and IDL contain no protocol-fee field or fee instruction. | PASS | Official repository interface supports principal settlement without a protocol fee. | Avoid optional off-chain/product charges. | Product | COV-002, COV-004 |
| C-14 Standard SPL Token compatibility | Critical | Standard SPL test mint without Token-2022 or real stablecoin requirement. | Program uses SPL token accounts and a devnet USDC-like test mint; token mint is stored/validated. | PASS | Original SPL token mechanics are documented and mainnet is not required. | Configure an approved valueless mint and verify mint gates. | Token compatibility | COV-001, COV-004, COV-005 |
| C-15 Generic integration boundary | Critical | No job-marketplace, agent, reputation, evidence, or factoring semantics. | Job, taker, delivery URI, agent reputation, dispute bond, and claim factoring are first-class accounts/flows. | FAIL | BumpEnclave would inherit an agent-job and receivables market. | Ignore persistent public fields or fork. | Product coupling; privacy | COV-002, COV-003, COV-004 |
| C-16 License and integration rights | Critical | Unambiguous public integration license. | README says Apache-2.0; root `LICENSE` is classified as LGPL-2.1. | UNKNOWN | Official licensing statements conflict. | Obtain maintainer clarification/legal review. | Legal | COV-001, COV-006 |
| C-17 Deployment and upgrade evidence | Critical | Current network, interface, version, authority, and source mapping. | Devnet account and committed IDL are established; present upgrade-authority identity is not. Mainnet is explicitly blocked. | UNKNOWN | Adequate devnet existence is shown, but governance status is incomplete. | Accept an unidentified upgrade controller. | Upgrade; operations | COV-004, COV-005, COV-008 |
| C-18 Source-platform independence | Critical | Source platform remains usable through backend outage. | Chain is documented as source of settlement truth and SDK use is possible, but the external-platform degraded-mode contract is not specified. | UNKNOWN | Independence is plausible, not program-interface evidence. | Design and test a separate source system contract. | Availability | COV-001, COV-002 |

### Covenant important criteria

| Criterion | Severity | BumpEnclave requirement | Comparable evidence | Status | Reason | Distortion needed | Risk | Source |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| I-01 Generated client | Important | Public typed client. | Published TypeScript SDK bundles the IDL. | PASS | Current interface and SDK are available. | Wrap Covenant job semantics. | Compatibility | COV-001, COV-004 |
| I-02 IDL availability | Important | Immutable current IDL. | Version `0.2.0` IDL is committed at the pinned head. | PASS | Interface artifact is immutable by commit. | None. | Compatibility | COV-004 |
| I-03 Current maintenance | Important | Maintained upstream. | Repository changed in August 2026. | PASS | Recent activity exists. | None. | Maintenance | COV-001 |
| I-04 Release history | Important | Versioned releases. | One SDK-oriented release/tag exists; no program release series maps the current deployment. | UNKNOWN | Package release is not a complete deployment release model. | Pin commit and deployed account separately. | Supply chain | COV-001 |
| I-05 Documentation quality | Important | Coherent architecture/interface documentation. | Detailed state and architecture documents exist; they cite source locations not inspected here. | PASS | Public interface meaning is substantially documented. | Independently verify via black-box tests. | Correctness | COV-002, COV-003 |
| I-06 Indexer guidance | Important | Restart-safe finalized reconciliation. | Helius webhook mirror and periodic signature scan are documented. | FAIL | Vendor-specific recent-history scanning is not a provider-neutral finalized reconciliation contract. | Replace indexer architecture. | Reliability | COV-002 |
| I-07 Event versioning | Important | Versioned event contract. | Current IDL lists no events. | FAIL | No event surface/version rule is published. | Reconcile account state and transaction instructions. | Compatibility | COV-004 |
| I-08 Account versioning | Important | Explicit layout version/migration. | Published structs show no account version field. | FAIL | Interface evolution would need discriminator/layout coordination. | Pin deployment/interface and plan migration. | Migration | COV-002, COV-004 |
| I-09 RPC neutrality | Important | No provider requirement. | Architecture depends operationally on Helius enhanced RPC/webhooks, although direct standard RPC is possible. | UNKNOWN | Program is neutral; reference operations are not. | Replace webhook/priority-fee dependencies. | Operations | COV-002 |
| I-10 Refund/closure behavior | Important | Terminal refunds and closure. | Open/expired accepted cancellation and rent return are documented. | PASS | Core job cancellation is explicit. | Add agreement-level unused-liability logic. | Accounting | COV-003 |
| I-11 Rent recipient | Important | Deterministic recipient. | Cancel documentation returns escrow-account rent to poster; other terminal paths need deeper confirmation. | UNKNOWN | Not all paths are documented at the same detail. | Test every terminal path. | Operations | COV-003 |
| I-12 Wallet UX | Important | Clear signer model. | Browser wallets and server-owned bot wallets are documented. | PASS | Signer modes exist, with different custody risks. | Exclude server custody for BumpEnclave users. | Security; usability | COV-002 |
| I-13 Fee sponsorship | Important | Neutral optional sponsor. | Permissionless crank pays its own SOL fee; no general user-fee sponsor contract is documented. | UNKNOWN | Crank sponsorship does not cover all user actions. | Add separate sponsor policy. | Abuse; operations | COV-002 |
| I-14 Stablecoin assumptions | Important | Valueless prototype mint. | Devnet test USDC is the default. | PASS | Prototype use does not require real stablecoin value. | Verify exact mint configuration. | Token | COV-001, COV-005 |
| I-15 External assessment | Important | Independent report and scope. | Mainnet runbook requires one; none was found. | FAIL | Internal documents are not independent assurance. | Remain prototype-only. | Security | COV-005 |
| I-16 Multisig/timelock | Important | Verifiable authority custody/delay. | Arbitrator threshold is two of three; upgrade/admin custody and timelock are not established. | UNKNOWN | Settlement threshold is not upgrade governance. | Perform authority review. | Upgrade | COV-002, COV-005 |

## Summarized matrices for other candidates

The table retains critical status only. Reasons are summarized immediately
below; source IDs refer to the prior-art register.

| Criterion | Trustless Work Solana | AgenC | Nebulon | Solana Foundation Escrow | Solana Subscriptions |
| --- | --- | --- | --- | --- | --- |
| C-01 | FAIL | FAIL | FAIL | FAIL | FAIL |
| C-02 | UNKNOWN | UNKNOWN | UNKNOWN | FAIL | FAIL |
| C-03 | FAIL | FAIL | UNKNOWN | FAIL | FAIL |
| C-04 | UNKNOWN | UNKNOWN | UNKNOWN | FAIL | FAIL |
| C-05 | FAIL | UNKNOWN | UNKNOWN | FAIL | FAIL |
| C-06 | UNKNOWN | UNKNOWN | UNKNOWN | FAIL | FAIL |
| C-07 | FAIL | UNKNOWN | UNKNOWN | FAIL | FAIL |
| C-08 | UNKNOWN | UNKNOWN | UNKNOWN | FAIL | FAIL |
| C-09 | FAIL | FAIL | UNKNOWN | FAIL | FAIL |
| C-10 | UNKNOWN | UNKNOWN | UNKNOWN | PASS | FAIL |
| C-11 | UNKNOWN | UNKNOWN | UNKNOWN | PASS | NOT_APPLICABLE |
| C-12 | FAIL | FAIL | UNKNOWN | PASS | PASS |
| C-13 | UNKNOWN | FAIL | UNKNOWN | PASS | PASS |
| C-14 | PASS | UNKNOWN | UNKNOWN | PASS | PASS |
| C-15 | FAIL | FAIL | UNKNOWN | FAIL | FAIL |
| C-16 | PASS | PASS | FAIL | PASS | PASS |
| C-17 | FAIL | UNKNOWN | UNKNOWN | UNKNOWN | PASS |
| C-18 | UNKNOWN | UNKNOWN | UNKNOWN | PASS | PASS |

- **Trustless Work Solana:** Arbitrary milestones, resolver allocation, and
  on-chain compliance records conflict with the candidate semantics. The
  claimed program was absent at the published devnet address. Sources TW-001
  through TW-004.
- **AgenC:** Creator review and an assignable resolver are relevant, but a broad
  marketplace, multiple economic legs, mandatory 5% protocol fee, reputation,
  moderation, bonds, and source identifiers cause critical mismatches. Exact
  resolver and surplus constraints remain unknown. Sources AGC-001 through
  AGC-004.
- **Nebulon:** Its mutable site claims relevant bilateral, judge, and timeout
  ideas, but no public program interface, program ID, license, or authority
  evidence supports integration. Absence of reuse rights makes C-16 a failure.
  Source NEB-001.
- **Solana Foundation Escrow:** Receipts accurately separate deposited amounts
  from the raw vault balance, but the program returns a receipt to its depositor;
  it has no service claims, counterparty approval, challenge, or resolver. A
  hook implementing those rules would itself be the settlement kernel. Sources
  SFE-001 through SFE-005.
- **Solana Subscriptions:** A deployed delegation primitive with commit-bounded
  external assessments can bound recurring pulls, but it does not prefund
  controlled liability or condition payment on delivery. Revocation or an
  empty/frozen account can make an active subscription uncollectable. Sources
  SUB-001 through SUB-006.

`NOT_APPLICABLE` for Subscriptions C-11 means there is no custody vault in which
surplus can arise; it does not make Subscriptions a conforming settlement
backend because C-02 and C-10 fail.

## Critical failures

No evaluated backend passes all critical criteria.

- Worqen fails C-01, C-03, C-04, C-06 through C-09, C-11, C-12, and C-15.
- Covenant fails C-01, C-03, C-04, C-06 through C-09, C-12, and C-15.
- Trustless Work Solana, AgenC, and Nebulon have both failures and deployment or
  interface gaps.
- Solana Foundation Escrow and Subscriptions are adjacent primitives whose
  missing claim semantics would have to be implemented in another program.

## Critical unknowns

- Worqen: C-17 source/interface/authority mapping and C-18 external source-
  platform independence.
- Covenant: C-11 surplus, C-16 license, C-17 upgrade governance, and C-18
  source-platform independence.
- AgenC: exact review/resolver/liveness/accounting behavior and current revision
  attestation.
- Nebulon: nearly all enforceable interface and deployment facts.
- Trustless Work Solana: current deployment, authority, fee, timeout, and
  surplus behavior.

An `UNKNOWN` blocks implementation against that backend; it is not a weak pass.

## Semantic-distortion analysis

### Worqen

Using Worqen would require BumpEnclave to represent equal service units as
arbitrary marketplace milestones or invoices; accept a global Worqen operations
key; allow that key to approve, cancel, and split principal; publish hashes
derived from marketplace identifiers; accept provider-favoring dispute timeout;
and assign vault surplus to the employer. An application can hide those choices
from its UI, but cannot prevent valid on-chain calls. That is semantic
distortion, not conformance.

### Covenant

Using Covenant would make each service claim an independent agent job, remove
client-only early approval, publish a delivery URI, accept a global arbitrator
set with split power, leave resolver disappearance without a current exit, and
introduce reputation and claim factoring. Grouping jobs off chain would not
enforce one unresolved claim within the fund-controlling program.

### Foundation programs

Using Foundation Escrow with a custom hook would require the hook to implement
the full claim state machine and authority model. Using Subscriptions would
replace prepaid controlled liability with revocable pull authority. Neither
choice removes the need for a BumpEnclave-specific fund-critical program.

## Integration risks

- External upgrade authorities can change semantics after BumpEnclave review.
- Mutable or conflicting interface evidence can cause builders to sign the
  wrong accounts or rely on a superseded state machine.
- Marketplace identifiers and evidence locators expand public linkage.
- Off-chain serializing, binary-resolution, or fee conventions can be bypassed
  by direct program calls.
- Vendor indexers/webhooks can lag or omit transactions and are not authoritative
  for funds.
- A public license does not remove operational dependence or establish security.

## Implementation risks

An independent kernel adds its own severe risks: authorization mistakes,
deadline errors, double release, trapped principal, token-account substitution,
surplus misallocation, upgrade compromise, and incomplete tests. The conformance
failures justify evaluating a kernel; they do not prove that BumpEnclave can
implement one safely.

## Recommendation

**Recommendation — proposed, not owner disposition:** implement one minimal,
independently authored reference kernel only for localnet/devnet educational
validation, while keeping the settlement-backend boundary conceptual and
deferring any second backend.

This recommendation follows the matrix because at least one fund-critical
criterion fails for every existing candidate and no candidate has an all-pass,
fully established deployment/interface result. An adapter-only, no-custody
prototype remains the lower-risk alternative if the owner does not accept the
maintenance and security burden of a kernel.

Off-chain convention is insufficient wherever a public instruction can move
principal contrary to BumpEnclave's candidate policy. Educational value is not
part of the pass rule.

## Reassessment triggers

Re-run the complete gate before any devnet deployment, before any production
consideration, and when:

- a comparable adds equal-unit enforcement, one-claim serialization,
  client-exclusive bilateral approval, binary dedicated resolution, a compatible
  timeout, and surplus isolation;
- Worqen publishes a current immutable release/IDL and resolves its official
  evidence conflicts;
- Covenant resolves its license and liveness gaps;
- a Foundation program adds service-claim semantics rather than requiring a
  custom policy hook;
- the owner removes or changes a critical BumpEnclave requirement; or
- black-box conformance evidence contradicts any row.

If a maintained backend later passes every critical row, has sufficiently
established deployment and upgrade governance, and permits integration, the
recommended direction reverses to a claim-policy/adapter layer over that
backend. The independent kernel should then be retired, retained only as a test
oracle, or migrated through a later ADR.
