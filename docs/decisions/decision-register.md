# Decision Register

This inventory is the review queue for significant BumpBox decisions. ADR-0000,
ADR-0021, ADR-0022, and ADR-0023 are owner-accepted within their recorded
boundaries; every other listed ADR remains `proposed`. Planned ADR numbers
reserve a stable reference but do not imply that an ADR file or implementation
exists.

| ID and topic | Decision question | Decision status | Owner | Dependency | Reversibility | Risk | Evidence required | Delivery horizon |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ADR-0000 Project identity and positioning | Should the narrow claim/policy positioning be approved for public use? | accepted | Project owner | ADR-0022 accepted branding; OQ-NAME-003; reviewed prior art | Medium before public launch | High: misleading positioning or product claims | Explicit owner approval recorded 2026-08-27; naming diligence remains open | mvp |
| ADR-0001 Toolchain | Should the exact WSL, Rust, Solana, Anchor, Node, SDK, generation, and test-tool pins become the build baseline? | proposed | Project owner | Compatibility smoke test; ADR-0002 | Medium while no manifests exist | High: unresolved version conflicts can block builds or produce misleading tests | Reproducible version capture; dependency resolution; build, generation, LiteSVM, and Surfpool smoke evidence | mvp |
| ADR-0002 Program framework | Should the settlement program use Anchor, native Rust, or another approved framework boundary? | proposed | Project owner | ADR-0001; account and upgrade constraints | Medium before implementation | High: framework shapes accounts, IDL, security review, and migration | Option spike; SBF build; account validation review; IDL/client workflow evidence | mvp |
| ADR-0003 Token model | How will fixed equally priced service units use a standard SPL test token without adding speculative economics? | proposed | Project owner | ADR-0002; ADR-0012 | Medium before state is created | High: token authority or accounting errors can affect settlement | Mint/authority model; decimal and rounding tests; supply and custody invariants | mvp |
| ADR-0004 Confirmation modes | What exact bilateral and optimistic confirmation transitions are permitted, with attested mode excluded from v1? | proposed | Project owner | ADR-0008; ADR-0009; ADR-0010 | Low after accounts are live | High: ambiguous confirmation can release value incorrectly | Complete state matrix; signer authorization tests; timeout and dispute scenarios | mvp |
| ADR-0005 Resolver model | What powers, limits, rotation, and liveness duties apply to the dedicated resolver? | proposed | Project owner | ADR-0007; ADR-0010; ADR-0017 | Low after authority is embedded | High: privileged resolution and liveness concentration | Threat model; authority matrix; failure/recovery tests; owner approval | mvp |
| ADR-0006 Define the BumpBox policy, settlement-backend, and source-platform boundary | Which responsibilities, authoritative facts, data flows, failure guarantees, and replacement boundaries belong to BumpBox, Package Vault, and private source platforms, and which supporting surfaces remain derived or backend-neutral? | proposed; realization `not_started` | Project owner | ADR-0000; ADR-0021; accepted product contract; proposed AIP-2 context, source, and data-boundary specifications. Blocks: AIP-2C boundary acceptance, AIP-3 entry, and later SDK, adapter, reconciliation, and backend-replacement design. | High before implementation; lower after persistent on-chain state and external integrations | High architecture, security, privacy, and operational risk | Source-of-truth matrix; on-chain/off-chain boundary; responsibility and conflict inventories; official Solana authority/finality evidence; owner review | mvp |
| ADR-0007 Role separation | Which roles may propose, fund, deliver, confirm, resolve, pause, upgrade, or observe, and which combinations are forbidden? | proposed | Project owner | ADR-0004; ADR-0005; ADR-0017 | Low after deployment | High: privilege overlap can bypass controls | Role/permission matrix; signer tests; separation-of-duty threat scenarios | mvp |
| ADR-0008 One-active-claim rule | How is at most one unresolved claim per agreement enforced across creation, resolution, expiry, and retry? | proposed | Project owner | ADR-0004; ADR-0009 | Low after account layout freezes | High: concurrent claims can double-settle or deadlock | State invariant; concurrency/adversarial tests; account-lock analysis | mvp |
| ADR-0009 Deadline semantics | Which time source, units, inclusivity rules, and transition boundaries govern agreement and claim deadlines? | proposed | Project owner | ADR-0004; ADR-0010 | Low after persisted timestamps exist | High: off-by-one or clock ambiguity changes rights | Boundary-value matrix; clock/slot rationale; deterministic tests | mvp |
| ADR-0010 Resolver timeout and liveness | What happens when a resolver does not act, and who can advance or exit after each timeout? | proposed | Project owner | ADR-0005; ADR-0009; ADR-0011 | Medium before state machine release | High: locked funds or unauthorized fallback | Liveness scenarios; timeout simulation; recovery and terminal-state proof | mvp |
| ADR-0011 Pause and exit behavior | Which operations may pause, which remain available during pause, and how can parties safely exit? | proposed | Project owner | ADR-0007; ADR-0010; ADR-0017 | Low after deployment | High: pause can become a custody or denial-of-service mechanism | Pause matrix; exit invariants; authority and recovery tests | mvp |
| ADR-0012 Vault and surplus accounting | How are deposits, liabilities, payouts, refunds, dust, and unexpected surplus represented and reconciled? | proposed | Project owner | ADR-0003; ADR-0004 | Low after balances exist | High: conservation errors can strand or leak assets | Conservation equations; token-account ownership review; fuzz/property tests | mvp |
| ADR-0013 Commitment canonicalization | What exact domain separation, field order, encoding, and version produce a delivery commitment? | proposed | Project owner | ADR-0004; ADR-0014 | Low after commitments are published | High: ambiguous encodings can collide semantically or fail interoperability | Canonical byte specification; test vectors; cross-language round trips | mvp |
| ADR-0014 Account and event versioning | How are account layouts, instruction data, errors, and events versioned and evolved? | proposed | Project owner | ADR-0002; ADR-0013; ADR-0017 | Low after consumers depend on formats | High: incompatible evolution can corrupt reads or integrations | Compatibility matrix; discriminator/version tests; migration design | mvp |
| ADR-0015 Adapter and idempotency contract | What sanitized asynchronous commands and read-only statuses may a future LuKul adapter exchange, and how are duplicates handled? | proposed | Project owner | ADR-0006; ADR-0013; ADR-0014; ADR-0016 | Medium before an adapter exists | High: privacy leakage, replay, or coupling to private systems | Data-minimization review; schema contract; idempotency and replay tests | future |
| ADR-0016 Indexer finality and reconciliation | Which commitment level, replay behavior, source of truth, and repair process govern indexed status? | proposed | Project owner | ADR-0014; ADR-0015 | Medium before consumers rely on indexes | High: stale or forked views can misstate settlement | Finality scenarios; reorg/replay tests; source-of-truth and reconciliation matrix | stretch |
| ADR-0017 Upgrade authority | Is the program upgradeable, who controls authority, and what delay, transparency, migration, or immutability gates apply? | proposed | Project owner | ADR-0007; ADR-0011; production gates | Low after deployment posture is selected | High: upgrade power can alter all guarantees | Authority design; key-management plan; upgrade/rollback rehearsal; security review | mvp |
| ADR-0018 Web signing origin | Which web origin, wallet standard, transaction preview, and anti-phishing controls govern browser signing? | proposed | Project owner | ADR-0006; ADR-0014; ADR-0022; OQ-NAME-003 | Medium before public origin use | High: users may sign misleading transactions | Origin ownership evidence; wallet compatibility tests; signing threat model and UX review | stretch |
| ADR-0019 Fee abstraction and Kora | Is any future fee abstraction, including Kora, justified, and what new authority and abuse risks would it create? | proposed | Project owner | Wallet adoption evidence; ADR-0018; production gates | High while excluded | High: sponsored fees add policy, abuse, and operational dependencies | Measured wallet-friction evidence; cost model; threat model; compatibility spike | future |
| ADR-0020 Production and mainnet gates | What independent security, legal, operational, data, wallet, incident, and owner approvals would be required before reconsidering the current prohibition? | proposed | Project owner | All MVP ADRs; security and legal reviews | High while prototype-only | Critical: premature use could expose funds or users | Explicit gate checklist; independent reviews; rehearsals; owner approval | future |
| ADR-0021 Reference-kernel strategy | Should BumpBox integrate an existing backend, implement one narrow reference kernel, demonstrate only claim/adapter policy, support multiple backends, or pivot away? | accepted | Project owner | ADR-0000 accepted; OQ-BACKEND-001 resolved for MVP architecture; OQ-WORQEN-001 remains open. Realization not started; implementation authority none. | High before program code or deployed accounts; medium after interfaces persist | Critical: selecting a non-conforming backend or unnecessary custody kernel can misallocate or lock principal and expand public data | Complete critical conformance matrix; clean-room record; explicit owner response `OPTION_2`; reassessment before devnet and production | AIP-1B / mvp |
| ADR-0022 Public branding | BumpBox is the current project and repository name. | accepted | project owner | Explicit project-owner decision; OQ-NAME-003 remains open | High before public adoption; lower after package, domain, or protocol namespaces depend on the name | Remaining risk: legal and market name clearance remains incomplete | Realization: implemented in local folder, GitHub repository, and documentation | mvp |
| ADR-0023 Public license | Which public software license, if any, should govern repository source, documentation, future program code, generated clients, SDKs, and adapter contracts? | accepted | project owner | Apache-2.0 selected; realization implemented; license artifact `LICENSE`; `NOTICE` not currently required by known repository content and must be reassessed later; contribution policy and package publication remain separate | Moderate now, costly after third-party contributions | High legal/operational | Official license text and verified hash; explicit owner response; later compatibility and legal review | AIP-1B |

## ADR-0022 accepted branding decision

- **Status:** accepted.
- **Owner:** project owner.
- **Decision:** BumpBox is the current project and repository name.
- **Realization:** implemented in local folder, GitHub repository, and
  documentation.
- **Remaining risk:** legal and market name clearance remains incomplete.

## AIP-1B.3D accepted decision realization

- **ADR-0000:** accepted; realization is designed.
- **ADR-0021:** accepted; realization is not started; implementation authority
  is none.
- **ADR-0023:** accepted; realization is implemented; the license artifact is
  [`LICENSE`](../../LICENSE). `NOTICE` is not currently required by known
  repository content and must be reassessed as content evolves.
- **AIP-2 documentation:** authorized.
- **Program implementation:** unauthorized.
- **Authority:** Exact project-owner responses recorded on 2026-08-27 in the
  [owner decision record](../product/owner-decision-record-2026-08-27.md).

## Register maintenance

- Update this register when an ADR is proposed, decided, superseded, or moved
  between delivery horizons.
- A status change requires the evidence specified by the ADR governance model.
- The detailed question, option analysis, and consequences belong in one ADR;
  the register remains a concise inventory.
