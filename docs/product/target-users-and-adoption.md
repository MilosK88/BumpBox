Artifact class: Product evidence, hypotheses, and discovery plan
Status: Architecture audience accepted; market evidence unvalidated
Owner acceptance: Granted for architecture audience on 2026-08-27
Delivery horizon: MVP
Assurance: Prototype only; security unreviewed; legally unreviewed; production blocked
Implementation authority: None
Last updated: 2026-08-27

# Target Users and Adoption

Architecture audience assumption: Accepted on 2026-08-27

Market validation: Not established

Owner response: `GATE-AUDIENCE-001: TWO_LAYER_AUDIENCE`

The audience decision guides AIP-2 and prototype framing. It is not evidence of
demand and does not authorize a pilot or implementation.

## Purpose and evidence boundary

This is an evidence-and-hypothesis document, not a marketing-persona document.
It does not select a target market, establish demand, authorize a pilot, or claim
that interviews have occurred.

Statements use only these classifications:

| Classification | Meaning in this document |
| --- | --- |
| `OWNER_DIRECTIVE` | A drafting boundary supplied by the owner for this sprint. |
| `FOUNDER_SUPPLIED_EVIDENCE` | A founder observation that has not been independently validated. |
| `REPOSITORY_BASELINE` | A statement already recorded in committed governance, research, or a proposed ADR. |
| `EXTERNAL_RESEARCH` | Committed AIP-1B.1 research summarized through repository links; no new research was performed here. |
| `ARCHITECTURAL_RECOMMENDATION` | A proposed direction requiring later owner and architecture review. |
| `PRODUCT_HYPOTHESIS` | A falsifiable belief that future discovery must test. |
| `UNKNOWN` | Evidence is insufficient to make the statement. |

## Evidence inventory

### Owner directives

- **Classification:** `OWNER_DIRECTIVE`.
- BumpBox must remain useful without LuKul.
- Current LuKul users are not the primary MVP cohort.
- No live LuKul adapter, production connection, or private LuKul access belongs
  in the MVP.
- The architecture audience is owner-selected; product validation remains an
  open evidence question.

### Founder-supplied wallet-friction evidence

- **Classification:** `FOUNDER_SUPPLIED_EVIDENCE`.
- The owner estimates that fewer than 10% of current LuKul users would accept
  wallet friction, perhaps approximately two users.
- This estimate is not a statistically representative survey, independently
  validated market research, a general claim about service users, evidence that
  wallet-native settlement has no market, or proof that service platforms reject
  blockchain settlement.

### Committed external research

- **Classification:** `EXTERNAL_RESEARCH`.
- AIP-1B.1 establishes prior art and backend-conformance limits, not demand.
- No reviewed comparable supplies evidence that BumpBox has a validated
  cohort or economic buyer.
- External source details remain authoritative in the
  [prior-art register](../research/prior-art-register.md), not in this document.

### Product hypotheses and unknowns

- **Classification:** `PRODUCT_HYPOTHESIS` — some wallet-tolerant parties using
  prepaid service packages may value reserved principal and incremental release.
- **Classification:** `PRODUCT_HYPOTHESIS` — service-platform integrators may
  value a sanitized claim-policy and reconciliation demonstration.
- **Classification:** `UNKNOWN` — cohort size, frequency of the problem,
  willingness to switch, willingness to pay, acceptable resolver trust, and
  comparative value versus conventional payment methods.

## Candidate audiences

### Current LuKul users

- **Classification:** `FOUNDER_SUPPLIED_EVIDENCE` and `OWNER_DIRECTIVE`.
- They are not the proposed MVP adoption cohort.
- Expected wallet friction is high, and the evidence base is limited to the
  founder estimate above.
- They must not be used to justify wallet-native product adoption or a custody
  kernel.
- Any future LuKul-facing wallet experience requires a separate owner-authorized
  product phase, security review, legal review, sanitized asynchronous boundary,
  and proof that LuKul remains independently operational.

### General non-crypto service clients

- **Classification:** `PRODUCT_HYPOTHESIS` and `UNKNOWN`.
- They are likely to encounter wallet creation, recovery, network selection,
  transaction-fee, token-acquisition, signing, phishing, support, and public-
  ledger friction.
- They have not been validated and are not assumed to be the initial cohort.

### Wallet-tolerant service providers and clients

- **Classification:** `PRODUCT_HYPOTHESIS`.
- A candidate participant already understands Solana wallets or stablecoins and
  already uses prepaid packages, retainers, credits, or service blocks.
- Such a participant may value independently reserved principal and explicit
  incremental release.
- No evidence yet establishes a sufficiently large cohort, repeat usage, or
  willingness to pay.

### Solana developers and platform integrators

- **Classification:** `ARCHITECTURAL_RECOMMENDATION`.
- They are a plausible technical and educational audience for architecture
  review, conformance discussion, adapter experiments, and settlement demos.
- They are not automatically the economic buyer, provider, client, or validated
  product user.

### Service businesses requiring neutral settlement

- **Classification:** `PRODUCT_HYPOTHESIS`.
- Consulting, tutoring, remote instruction, creative services, specialist
  services, and similar prepaid-package models are candidate discovery contexts.
- No demand, segment size, switching intent, or payment preference is claimed
  for any of them.

## Accepted architecture audiences

**Owner-selected architecture assumption — not market validation:**

```text
Technical and educational audience:
Solana developers, architecture reviewers, security reviewers, and
service-platform integrators.

Product-discovery audience:
Wallet-tolerant service providers and clients who already use prepaid
service packages, credits, blocks, or retainers.
```

The technical audience can assess architecture and integration quality without
proving an end-user market. The product-discovery audience can test whether the
problem and workflow matter to people who already tolerate the prerequisite
wallet behavior. Mixing the groups would confuse technical interest with demand.

Evidence supporting the recommendation would include recurring prepaid-service
pain, accurate workflow comprehension, successful synthetic-flow completion,
acceptable resolver trust, preference over an identified conventional method,
repeat-use intent, and willingness to pay. Evidence falsifying it would include
low problem frequency, refusal to authorize transactions, rejection of public
linkability or resolver trust, preference for existing protections, or no value
beyond an educational demonstration.

Current LuKul users are excluded because the founder-supplied evidence predicts
low wallet acceptance and because LuKul must not become an MVP dependency or
market justification.

## Excluded or deferred audiences

The proposed MVP does not target:

- current LuKul users as the primary cohort;
- users requiring invisible wallets;
- users unwilling to authorize transactions;
- users expecting card-style chargebacks;
- users requiring private amounts or unlinkable activity;
- users requiring legally regulated escrow;
- regulated or high-risk financial use;
- production customers;
- users requiring real stablecoin settlement during the prototype; or
- users who cannot tolerate prototype failure and explicit manual recovery.

## Wallet-friction decomposition

Wallet friction is not a single fee problem:

| Friction | Product concern |
| --- | --- |
| Wallet creation | New identity and onboarding step before product value is experienced. |
| Key or passkey custody | User or provider must understand who can authorize transactions. |
| Account recovery | Recovery may introduce loss, support, or third-party trust. |
| Transaction comprehension | Users must understand amount, destination, network, and consequence. |
| SOL fee balance | A user may lack the network token even when the settlement token is available. |
| Stablecoin acquisition | Acquiring and transferring a token adds cost, regulation, and error risk; real stablecoins are excluded from the prototype. |
| Network selection | Devnet/mainnet confusion can produce failed or unsafe expectations. |
| Phishing | A familiar wallet prompt can still originate from a hostile interface. |
| Signing-origin trust | Users need confidence in the page and transaction they authorize. |
| Browser compromise | Extension, dependency, or origin compromise can alter intent. |
| Support burden | Recovery, signing, failed transactions, and token questions create operational work. |
| Tax and accounting perceptions | Users may avoid a workflow they believe creates reporting complexity. |
| Public-chain linkability | Addresses, amounts, timing, and relationships remain observable and correlatable. |

- **Classification:** `OWNER_DIRECTIVE` — Kora can sponsor transaction fees.
- **Classification:** `OWNER_DIRECTIVE` — Wallet Standard can improve wallet
  interoperability.
- **Classification:** `OWNER_DIRECTIVE` — embedded wallets can change onboarding.
- **Classification:** `REPOSITORY_BASELINE` — none of those alone removes user
  consent, custody, recovery, signing-origin, public-ledger, or trust concerns.

This document selects neither Kora nor an embedded-wallet provider.

## Required future user discovery

No interview has occurred under this sprint. A later owner-authorized discovery
phase should recruit at least:

- five relevant service providers with prepaid-package, credit, or retainer
  experience; and
- five relevant clients with prepaid-service experience.

Provider and client findings must be reported separately, with wallet familiarity
recorded rather than assumed. The method should avoid collecting private service
content in this repository and should distinguish spontaneous problems from
answers prompted by a blockchain solution.

The interview guide should cover:

1. current prepayment method and package structure;
2. why the provider requires prepayment;
3. why the client hesitates or seeks protection;
4. refund, cancellation, non-delivery, and dispute experience;
5. value or burden of incremental release;
6. willingness to approve individual units;
7. acceptable review and challenge windows;
8. wallet creation, recovery, signing, fee, and stablecoin friction;
9. resolver selection, trust, cost, and timeout expectations;
10. reasons to prefer or reject conventional payment methods;
11. likelihood of using the workflow again; and
12. willingness to pay and who would pay.

Answers must not be fabricated, backfilled, or represented by the founder's
estimate.

## Proposed adoption gates

The thresholds below are `ARCHITECTURAL_RECOMMENDATION` values for owner review.
They are minimum evidence gates, not current results and not proof of product-
market fit.

| Gate | Proposed measurable evidence |
| --- | --- |
| Segment coverage | At least five relevant providers and five relevant clients, reported separately, with prepaid-service experience confirmed. |
| Wallet familiarity | Record prior wallet and stablecoin experience for every participant; report results by familiar and unfamiliar groups. |
| Comprehension | At least eight of ten participants accurately explain claim, challenge, finalization, and refund limitations after one neutral walkthrough. |
| Synthetic-flow completion | At least seven of ten complete the applicable synthetic flow without a critical signing or settlement misunderstanding; record every abandonment reason. |
| Repeat-use intent | At least three providers and three clients identify a concrete scenario in which they would use the flow again. |
| Willingness to pay | At least three provider-side or integrator participants state a non-zero acceptable price or fee and explain the value received. |
| Resolver trust | At least four participants in each segment accept the specified resolver model or identify a testable alternative; objections remain visible. |
| Conventional comparison | At least six of ten identify a defined scenario where the proposed protection is preferable to their current method, with costs and lost protections stated. |
| Evidence quality | Method, recruitment, questions, raw counts, segment breakdown, dissent, and limitations receive owner review without invented or selectively omitted findings. |

Before using **product-validated**, the minimum discovery and comprehension gates
must pass and receive owner review. Before using **pilot-ready**, those gates plus
synthetic-flow, security, privacy, legal, support, and operational readiness must
pass. The ten-person discovery minimum is insufficient by itself for **market
demand** or **product-market fit**; those terms require a separately authorized,
broader evidence standard and observed repeat behavior.

## Pivot and stop criteria

Recommend narrowing, pivoting, or stopping if:

- no credible wallet-tolerant service cohort is found;
- participants reject resolver trust or no acceptable alternative exists;
- the challenge workflow creates more friction than protection;
- users prefer conventional protections after understanding both choices;
- an existing backend plus ordinary application logic becomes sufficient;
- legal, security, support, or operational burden exceeds product value;
- sanitized service-event orchestration is useful but custody is not;
- the project is valuable only as an educational artifact; or
- evidence would require current LuKul users, real funds, private data, or
  mainnet to manufacture apparent value.

## Source basis and decision dependencies

- [ADR-0000](../decisions/ADR-0000-project-identity-and-positioning.md) records
  accepted positioning and the LuKul adoption boundary.
- [ADR-0021](../decisions/ADR-0021-reference-kernel-strategy.md) selects one
  reference-kernel strategy while keeping adapter-only and abandonment paths
  available for reassessment.
- [ADR-0022](../decisions/ADR-0022-public-branding.md) records BumpBox as the
  accepted current name; the architecture audience is separately accepted in
  the [owner decision record](owner-decision-record-2026-08-27.md).
- [Prior-art register](../research/prior-art-register.md) is the authority for
  external comparable-system evidence.
- [Settlement-backend conformance](../research/settlement-backend-conformance.md)
  informs backend fit, not user demand.
- [Differentiation analysis](../research/differentiation-analysis.md) records the
  founder-supplied wallet-friction evidence and target-user hypothesis.
- [Open questions](../decisions/open-questions.md) records OQ-PRODUCT-001 as
  resolved for AIP-2 and keeps OQ-VALIDATION-001 and other technical, naming,
  and security gates visible.

The architecture audience is accepted. The minimum evidence standard and actual
market validation remain unresolved.
