Artifact class: Owner decision record
Status: Accepted
Owner acceptance: Recorded
Delivery horizon: MVP architecture
Assurance: Prototype only; security unreviewed; legally unreviewed; production blocked
Implementation authority: AIP-2 documentation only
Decision date: 2026-08-27

# Owner Decision Record — 2026-08-27

> This record authorizes AIP-2 architecture documentation only. It does not authorize toolchain installation, Anchor initialization, state-machine design, deadline design, account or PDA design, token custody, program source, client source, tests, deployment, mainnet, real funds, or LuKul integration.

## Recorded responses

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

These are the complete owner responses recorded by this decision. No other
ADR, protocol behavior, implementation mechanism, toolchain, framework,
deployment model, or production posture is accepted by implication.

## Decision summary

| Gate | Owner response | Decision status | Realization status | Blocks removed | Still blocked |
| ---- | -------------- | --------------- | ------------------ | -------------- | ------------- |
| `GATE-POSITION-001` | `ACCEPT` | Accepted | Designed | AIP-2 product-position premise | Product-market validation; implementation; mainnet; real funds |
| `GATE-PRODUCT-001` | `ACCEPT` | Accepted for architecture use | Normative input recorded | AIP-2 product-input premise | Implementation; exact program behavior; market validation |
| `GATE-KERNEL-001` | `OPTION_2` | Accepted | Not started | AIP-2 backend assumption | Kernel code, custody, testing, deployment, and a second backend |
| `GATE-AUDIENCE-001` | `TWO_LAYER_AUDIENCE` | Accepted for architecture use | Assumption recorded | AIP-2 audience premise | Market validation, interviews, pilot, and production UX |
| `GATE-LUKUL-001` | `ACCEPT` | Accepted boundary | Architecture input recorded | AIP-2 dependency and privacy premise | LuKul access, adapter, bridge, signing, and customer testing |
| `GATE-ROLE-001` | `ACCEPT_RECOMMENDED` | Accepted for AIP-2 | Address-level assumptions recorded | AIP-2 trust-model premise | Instruction enforcement, signer rules, and upgrade governance |
| `GATE-LICENSE-001` | `APACHE_2_0` | Accepted | Implemented on 2026-08-27 | License selection and root `LICENSE` realization | Legal review, evolving `NOTICE` obligations, compatibility review, and contribution policy |
| `GATE-AIP2-001` | `AUTHORIZE_AFTER_GATE_PASS` | Accepted and effective | Entry gate passed | AIP-2 documentation | AIP-2 content in this sprint, AIP-3, and implementation |

## GATE-POSITION-001 — Product positioning

- **Owner response:** `GATE-POSITION-001: ACCEPT`.
- **Accepted meaning:** BumpBox is a privacy-minimizing service-delivery claim
  and settlement-policy layer for recurring prepaid services. It is not
  positioned as a novel generic escrow primitive. Package Vault is a reference
  settlement kernel, not the product moat. The accepted differentiation is the
  constrained combination of recurring interchangeable equal-price units,
  narrow claim-policy semantics, strict public/private vocabulary separation,
  sanitized authoritative-event ingestion, source-platform independence, and
  finalized settlement reconciliation. The project remains an educational
  localnet/devnet prototype.
- **Affected decision:**
  [ADR-0000](../decisions/ADR-0000-project-identity-and-positioning.md).
- **Architectural consequence:** AIP-2 must use this position as its product
  boundary and must treat generic custody and settlement mechanisms as prior
  art rather than claimed differentiation.
- **Explicit non-authorizations:** No Package Vault implementation, mainnet,
  real funds, production use, final Package Vault branding, product-market-fit
  claim, audit claim, legal-escrow claim, anonymity claim, or confidentiality
  claim is authorized.
- **Remaining open decisions:** Exact protocol behavior, toolchain, deployment,
  production posture, and product validation.
- **Review triggers:** Material product evidence, a positioning conflict,
  production planning, or a proposed expansion beyond the accepted boundary.

## GATE-PRODUCT-001 — Product contract

- **Owner response:** `GATE-PRODUCT-001: ACCEPT`.
- **Accepted meaning:** The [product contract](product-contract.md),
  [MVP and non-goals](mvp-and-non-goals.md), and
  [terminology](terminology.md) are normative product inputs for AIP-2. Owner
  directives are binding architecture inputs; assumptions and hypotheses remain
  explicitly unvalidated. Later ADRs may refine mechanisms but may not silently
  weaken an accepted product requirement.
- **Affected documents:** The three accepted product inputs named above.
- **Architectural consequence:** AIP-2 must trace its context, boundaries, and
  quality scenarios to those accepted product requirements.
- **Explicit non-authorizations:** No implementation, product-demand claim,
  toolchain choice, exact program behavior, or acceptance of every informative
  recommendation is authorized.
- **Remaining open decisions:** Technical realization, verification evidence,
  architecture mechanisms, and market validation.
- **Review triggers:** A contradiction discovered during architecture work, a
  proposed requirement amendment, or evidence that invalidates an assumption.

## GATE-KERNEL-001 — Reference settlement strategy

- **Owner response:** `GATE-KERNEL-001: OPTION_2`.
- **Accepted meaning:** Design one minimal, independently authored Package Vault
  reference kernel for localnet/devnet, preserve a conceptual settlement-backend
  boundary, and implement no second settlement backend in the MVP. It must be
  limited to accepted settlement semantics and must not become a marketplace,
  reputation system, employment system, arbitration network, or generic
  milestone engine. Package Vault remains a provisional component name.
- **Affected decision:**
  [ADR-0021](../decisions/ADR-0021-reference-kernel-strategy.md).
- **Architectural consequence:** AIP-2 may model one reference kernel and its
  replaceable backend boundary at architecture level.
- **Explicit non-authorizations:** No Rust, Anchor, compile-safe skeleton,
  custody, token transfer, test runtime, devnet deployment, real-value behavior,
  or second backend is authorized.
- **Remaining open decisions:** Exact state, authority, timing, accounting,
  custody, framework, and implementation authorization.
- **Review triggers:** Before devnet, before production consideration, when a
  conforming maintained backend appears, or when the accepted semantics change.

## GATE-AUDIENCE-001 — Architecture audiences

- **Owner response:** `GATE-AUDIENCE-001: TWO_LAYER_AUDIENCE`.
- **Accepted meaning:** The technical and educational audience is Solana
  developers, architecture reviewers, security reviewers, and service-platform
  integrators. The product-discovery audience is wallet-tolerant service
  providers and clients who already use prepaid service packages, credits,
  blocks, or retainers.
- **Affected document:**
  [Target users and adoption](target-users-and-adoption.md).
- **Architectural consequence:** AIP-2 may use these two audiences to frame
  stakeholder concerns, terminology, and prototype-oriented quality scenarios.
- **Explicit non-authorizations:** No market-validation claim, public pilot,
  interview, current-LuKul-user cohort, production UX investment, or
  implementation is authorized.
- **Remaining open decisions:** Structured provider and client discovery,
  evidence thresholds, pilot authorization, and product-market assessment.
- **Review triggers:** Discovery evidence, wallet-friction findings, a cohort
  change, or public-pilot planning.

## GATE-LUKUL-001 — LuKul isolation

- **Owner response:** `GATE-LUKUL-001: ACCEPT`.
- **Accepted meaning:** LuKul isolation is a binding architecture boundary. No
  LuKul source, database, private identifier, customer record, or secret may
  enter this repository or the MVP. BumpBox must operate independently. LuKul
  must remain usable during BumpBox, Solana, RPC, indexer, or adapter outage. No
  signing may occur on the current LuKul origin, and no wallet or BumpBox secret
  may be placed in the current LuKul frontend. Any future integration requires a
  separately authorized phase and a sanitized, asynchronous, idempotent,
  reversible, reconciliation-based interface. Future LuKul intent may propose a
  claim but may not release funds; any future status view is read-only from
  LuKul.
- **Affected documents:** This record, the
  [owner gate packet](owner-decision-gates.md), and the
  [AIP-2 entry gate](../architecture/aip-2-entry-gate.md), with the accepted
  boundary reflected in the [product contract](product-contract.md).
- **Architectural consequence:** AIP-2 must model LuKul as an inaccessible,
  non-dependent external boundary with no fund authority.
- **Explicit non-authorizations:** No LuKul access, adapter, production bridge,
  outbox, shared authentication, signing surface, or customer testing is
  authorized.
- **Remaining open decisions:** Whether a later boundary ADR is needed and the
  design of any separately authorized future integration.
- **Review triggers:** Any proposed LuKul integration, signing, shared-data,
  customer-testing, or availability dependency.

## GATE-ROLE-001 — Address-level role assumptions

- **Owner response:** `GATE-ROLE-001: ACCEPT_RECOMMENDED`.
- **Accepted meaning:** AIP-2 may assume:

  ```text
  client != provider

  provider may equal claim_submitter

  if claim_submitter differs from provider:
    claim_submitter may propose eligible claims
    claim_submitter may cancel eligible claims
    claim_submitter may not approve claims
    claim_submitter may not reject claims
    claim_submitter may not challenge claims
    claim_submitter may not finalize early
    claim_submitter may not resolve claims
    claim_submitter may not receive agreement principal
    claim_submitter may not redirect principal
    claim_submitter may not receive administrator powers

  resolver != client
  resolver != provider
  resolver != claim_submitter
  resolver != protocol_administrator

  protocol_administrator != resolver
  ```

  Address inequality proves only that public keys differ. It does not prove
  separate beneficial ownership, independent human control, absence of
  collusion, absence of custodial control, or resolver neutrality.
- **Affected documents:** This record, the
  [owner gate packet](owner-decision-gates.md), and the
  [AIP-2 entry gate](../architecture/aip-2-entry-gate.md), with the accepted
  premises reflected in the [product contract](product-contract.md).
- **Architectural consequence:** AIP-2 may use these premises in its future
  actor, authority, and trust-boundary models.
- **Explicit non-authorizations:** No signer check, instruction account list,
  PDA authority, state transition, principal movement, or upgrade-authority
  separation is authorized.
- **Remaining open decisions:** Exact AIP-3 instruction enforcement, key
  governance, rotation, recovery, and deployment authority.
- **Review triggers:** AIP-3 entry, persisted role design, deployment-governance
  planning, or evidence of custodial/control overlap.

## GATE-LICENSE-001 — Public repository license

- **Owner response:** `GATE-LICENSE-001: APACHE_2_0`.
- **Accepted meaning:** Apache License 2.0 is selected for future repository
  licensing of source, documentation, future program code, generated clients,
  SDKs, and generic adapter contracts, subject to dependency and generated-
  artifact review. Trademark rights, naming, hosted services, private material,
  third-party dependencies, and future commercial agreements remain separate.
- **Affected decision:**
  [ADR-0023](../decisions/ADR-0023-public-license.md).
- **License decision:** Apache License 2.0.
- **License realization:** Implemented on 2026-08-27.
- **License artifact:** [../../LICENSE](../../LICENSE).
- **NOTICE:** Not created for the current repository state. The repository
  contains project-authored documentation and no incorporated third-party
  source or existing upstream `NOTICE` file known to require preservation in a
  root `NOTICE` artifact. This conclusion is limited to the present repository
  state and must be reassessed when dependencies, generated artifacts, copied
  assets, or external contributions are introduced. Legal review remains
  absent.
- **Architectural consequence:** Future distribution and contribution planning
  may use the realized Apache-2.0 artifact, subject to its terms and the stated
  scope boundaries.
- **Explicit non-authorizations:** No `NOTICE` or contribution policy is
  created, no contribution invitation is made, and no code is authorized. The
  decision and realization are legally unreviewed and are not legal advice.
- **Remaining open decisions:** Evolving `NOTICE` obligations, dependency
  compatibility, generated-artifact treatment, and contribution guidance.
- **Review triggers:** The realization sprint, first external contribution,
  first published package, first deployed release, incompatible dependency,
  entity formation, commercial distribution, or legal advice.

## GATE-AIP2-001 — AIP-2 documentation authorization

- **Owner response:** `GATE-AIP2-001: AUTHORIZE_AFTER_GATE_PASS`.
- **Accepted meaning:** Because every mandatory architecture-input gate is
  recorded consistently and the [AIP-2 entry gate](../architecture/aip-2-entry-gate.md)
  passes, AIP-2 documentation is authorized.
- **Affected document:** The AIP-2 entry gate linked above.
- **Architectural consequence:** A later bounded AIP-2 sprint may create system
  context, stakeholder and concern analysis, C4 context and container views,
  trust-boundary analysis, an authority matrix, a source-of-truth matrix, an
  on-chain/off-chain responsibility boundary, measurable quality-attribute
  scenarios, and proposed ADR-0006 and ADR-0007.
- **Explicit non-authorizations:** No AIP-2 content is created in this sprint.
  AIP-3, exact state machines, deadlines, resolver timeout behavior, PDA seeds,
  account layouts, token custody, source code, toolchain work, manifests, tests,
  builds, and deployment remain unauthorized.
- **Remaining open decisions:** All protocol and implementation decisions
  deferred to later phases and their explicit owner gates.
- **Review triggers:** Any AIP-2 scope expansion, contradiction, implementation
  request, or proposed transition into AIP-3.

## Source basis and decision dependencies

- [Owner decision gates](owner-decision-gates.md)
- [AIP-2 entry gate](../architecture/aip-2-entry-gate.md)
- [ADR-0000: Project identity and positioning](../decisions/ADR-0000-project-identity-and-positioning.md)
- [ADR-0021: Reference-kernel strategy](../decisions/ADR-0021-reference-kernel-strategy.md)
- [ADR-0022: Public branding](../decisions/ADR-0022-public-branding.md)
- [ADR-0023: Public license](../decisions/ADR-0023-public-license.md)
