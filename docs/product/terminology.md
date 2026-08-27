Artifact class: Product vocabulary authority
Status: Accepted current vocabulary for AIP-2
Owner acceptance: Granted on 2026-08-27
Delivery horizon: MVP
Assurance: Prototype only; security unreviewed; legally unreviewed; production blocked
Implementation authority: None
Last updated: 2026-08-27

# Terminology

Uppercase normative terms describe the accepted current product vocabulary for
AIP-2. Terminology acceptance does not authorize implementation.

## Purpose and use

This document defines accepted product meanings for architecture use. It does
not prescribe program
types, stored-data structures, transaction call signatures, serialization,
deadlines, or instruction-level enforcement of accepted address relationships.
Architecture specifications may add precision but must not silently change
these meanings.

## Canonical vocabulary

| Canonical term | Plain-language definition | Developer meaning | Allowed contexts | Avoid or prohibit | Public/privacy note |
| --- | --- | --- | --- | --- | --- |
| BumpBox | The accepted current project name for the prototype service-delivery claim and settlement-policy layer. | Product/orchestration boundary above a settlement backend and beside an independent source platform. | Internal and public prototype and architecture documentation. | Implication that every component or account uses a PDA; legal-clearance or permanent-production-brand claim. | “Bump” is a branding reference to Solana PDA bump seeds; the name supplies no privacy or storage assurance. |
| Package Vault | Provisional component codename for the selected Solana reference settlement kernel strategy. | Architecture reference backend whose realization has not started. | Architecture comparison and accepted prototype scope. | Final public brand; product moat; novel escrow; insured vault; regulated custodian. | Public settlement metadata would remain visible. |
| Service agreement | The private commercial understanding about service content and terms. | Source-platform-owned private record; not the public settlement representation. | Private source-platform and product-boundary discussion. | On-chain readable contract; settlement source of truth. | May contain sensitive service, identity, and commercial data and stays off chain. |
| Settlement agreement | The proposed public arrangement governing controlled principal, units, parties, and settlement policy. | Backend-recognized generic settlement state, without human-readable service content. | Product workflow and settlement status. | Copy of the private service agreement; legal escrow agreement. | Addresses, amounts, timing, and relationships may be public. |
| Service package | A finite prepaid bundle of interchangeable service units. | Product grouping with a fixed unit count and price assumption. | Product scope and user explanations. | Subscription entitlement; arbitrary milestone list. | Package size and value may be inferable from public settlement data. |
| Service unit | One interchangeable portion of the package at the fixed unit price. | Integer claim quantity multiplied by one agreement-level unit price; exact mechanics remain unresolved. | Product requirements and accounting explanations. | Fractional display arithmetic; unique milestone with arbitrary price. | Unit counts may be public and linkable to activity. |
| Client | Party that reviews and funds the proposed settlement agreement and exercises client confirmation rights. | Product role; `client != provider` is accepted for AIP-2, while exact instruction enforcement is deferred. | Product workflows, UX, and later role architecture. | Employer, buyer, patient, trainee, or LuKul-specific role as canonical vocabulary. | A public address need not reveal a legal identity, but may be linkable. |
| Provider | Party eligible to receive controlled value for finalized delivered-unit claims. | Product role; not necessarily the claim submitter. | Product workflows, UX, and later role architecture. | Worker or seller as required marketplace semantics. | Provider address and receipts may be public. |
| Claim submitter | Authorized party that proposes a sanitized claim. | May equal the provider; if distinct, accepted AIP-2 assumptions permit eligible proposal or cancellation but no approval, rejection, challenge, early finalization, resolution, principal receipt or redirection, or administrator authority. Exact instruction enforcement is deferred. | Product and trust-boundary discussion. | Oracle; automatic payer; proof that service occurred. | Its address or activity may be observable even when service content is absent. |
| Resolver | Dedicated party proposed to decide a challenged claim within bounded authority. | Accepted AIP-2 assumptions separate its address from client, provider, claim submitter, and protocol administrator; exact powers, rotation, timeout, instruction enforcement, and real-world independence remain unresolved. | Product explanations and future authority models. | Judge of service quality; global administrator; guaranteed neutral arbitrator. | Resolver identity/address and timing may be public and correlatable. |
| Delivery event | Authoritative private source-platform record that a delivery-related fact occurred. | Versioned private input that may be sanitized into claim intent. | Source-platform and adapter contracts. | On-chain evidence; direct release command. | Private content and source identifiers must not enter public state. |
| Claim proposal | Sanitized intent to request settlement for a number of units. | Off-chain or pre-submission product object that has no fund-moving authority. | Adapter, SDK, and review workflows. | Final settlement; payment instruction; proof of quality. | Must exclude private service content and private source identifiers. |
| Claim | A settlement request subject to the selected confirmation and resolution policy. | Backend-recognized request for a controlled amount derived from proposed units. | Product state and settlement explanations. | Invoice with arbitrary marketplace semantics; private dispute narrative. | Amount, timing, parties, and state may be public. |
| Settlement policy | The selected rules for confirmation, challenge, finalization, resolution, and exit. | Product-level policy whose exact state guards require later ADRs. | Product and architecture documentation. | Operational promise that bypasses program enforcement. | Public mode and deadlines can reveal behavioral patterns. |
| Bilateral confirmation | A policy requiring explicit client action on a submitted claim. | Candidate confirmation mode with client approval or rejection; exact timing is deferred. | MVP product explanations. | Platform approval on the client's behalf; optimistic silence. | Client response and timing may be public. |
| Optimistic confirmation | A policy allowing client challenge during a defined window and eligible finalization after no challenge. | Candidate mode with complementary challenge/finalization boundaries; exact inequalities are deferred. | MVP product explanations. | Automatic service judgment; guaranteed provider payout. | Silence and challenge timing are public behavioral signals. |
| Review period | Time available for a party to examine and respond under the selected policy. | Product term covering a later-defined response interval. | User explanations where mode-specific wording is unnecessary. | Exact deadline claim before ADR-0009; unlimited review. | Period length and response timing may be public. |
| Challenge window | Interval in optimistic confirmation during which the client may challenge. | Later-defined time guard paired with the finalization boundary. | Optimistic-policy UX and architecture. | Bilateral approval period; vague grace period. | Challenge activity and boundary timing may be public. |
| Resolution window | Interval proposed for a resolver to act on a challenged claim. | Later-defined liveness interval with an unresolved timeout outcome. | Resolution and risk explanations. | Guaranteed dispute completion; indefinite resolver wait. | Resolver response or absence may be publicly observable. |
| Controlled principal | Token amount that the settlement backend has accepted as the agreement's fund obligation. | Recorded protocol-controlled value, distinct from raw vault balance. | Funding, conservation, release, and refund explanations. | Total wallet balance; raw token-account balance; insured deposit. | Mint and amount may be public. |
| Remaining controlled liability | Controlled principal not yet released or refunded and still owed to an allowed terminal path. | Accounting obligation derived from recorded settlement state. | Accounting and exit explanations. | Spendable surplus; raw vault residue. | Remaining value may be derivable from public state. |
| Released amount | Controlled value already transferred through eligible finalized settlement. | Cumulative settlement output counted once in conservation. | Receipts, status, and accounting. | Clicked amount; requested amount; merely indexed amount. | Recipient, amount, and timing may be public. |
| Refundable amount | Portion of controlled liability eligible for client return under the current state and owner-accepted rules. | State-derived amount, not an unconditional promise. | Exit and refund explanations. | Guaranteed refund; raw vault balance. | Eligibility and eventual transfer may be public. |
| Surplus vault balance | Same-mint tokens present beyond recorded controlled liability. | Unsolicited or unidentified balance that must remain separate from earnings and refunds. | Accounting-risk and later recovery design. | Client windfall; provider earnings; controlled principal. | A transfer may be public even when its sender or purpose is unknown. |
| Settlement backend | System that enforces custody, authorization, deadlines, releases, refunds, conservation, and terminal settlement. | Replaceable conceptual boundary; Package Vault is selected as the one MVP reference strategy, while its concrete interface and implementation remain unresolved. | Product boundary and conformance evaluation. | Source platform; UI policy; authoritative service database. | Its ledger exposes settlement metadata according to the selected network. |
| Source platform | Independently usable system authoritative for private service records and source-event correctness. | External trust boundary that may later emit sanitized asynchronous intent. | Integration and source-of-truth documentation. | Fund-settlement authority; required LuKul dependency. | Private records stay off chain and outside the settlement repository. |
| Commitment | Public integrity value intended to detect whether independently held private material changed. | Versioned integrity commitment whose encoding and domain separation are unresolved. | Integrity and reconciliation discussion with limitations. | Encryption; confidentiality; anonymity; deletion; proof that content is true. | Low-entropy or linkable inputs may still leak through guessing and correlation. |
| Permissionless finalization | Ability for any address to submit an already eligible finalization transaction. | Caller advances a deterministic eligible transition but cannot choose amount or destination. | Optimistic liveness explanations. | Automatic execution; discretionary payout; free transaction. | A fee payer and submitted transaction are still required. |
| Submitted | A transaction or intent was sent but has no durable settlement assurance. | Earliest product lifecycle label before observed execution. | Transaction-status UI. | Paid; complete; finalized. | Submission metadata may be logged or public if broadcast. |
| Processed | A node observed execution in a preliminary state. | Non-durable chain observation that may still disappear or be rejected by later state. | Transaction-status UI with warning. | Finalized; reconciled; guaranteed success. | Preliminary activity may be visible through RPC. |
| Confirmed | The chain has stronger evidence for a transaction than processed, but it is not the product's durable-effect boundary. | Intermediate chain commitment label kept distinct from finalized. | Transaction-status UI and operations. | Finalized; indexed; reconciled. | Confirmation does not remove public metadata or all rollback risk. |
| Finalized | The chain reports its durable commitment state for the transaction or account observation. | Authoritative chain commitment level proposed before durable downstream effects. | Settlement receipts and reconciliation input. | Indexed; reconciled; application-complete. | Finality does not hide or delete ledger history. |
| Indexed | A derived read model has stored an observation. | Non-authoritative off-chain ingestion state that may lag, duplicate, omit, or diverge. | Search, UI, and operational status. | Finalized; authoritative for funds. | Indexes can replicate and expand public metadata. |
| Reconciled | A derived record has been compared with authoritative finalized chain state under a defined recovery process. | Read-model state after identity, finality, gaps, duplicates, and account state are checked. | Durable off-chain workflow and operational status. | Merely received webhook; merely indexed. | Reconciliation improves correctness, not privacy. |
| Synthetic adapter | Prototype component that converts generated, non-customer delivery events into sanitized claim proposals. | Test-only adapter contract consumer with no live source-platform dependency. | MVP demo and adapter-contract verification. | Production connector; LuKul adapter; source of fund authority. | Inputs must contain no real identity, private source ID, or service content. |
| Protected prepay | Limited explanatory phrase for a prototype that separates reserved controlled value from claim release. | Non-canonical UX shorthand requiring nearby limitations. | Prototype copy only with explicit custody, resolver, wallet, and refund caveats. | Guarantee, insurance, regulated protection, assured refund. | Does not imply private amounts, anonymity, or legal protection. |
| Escrow | Technical comparison term for prior-art or custody patterns. | Descriptive category, not the primary legal or product identity. | Qualified research and architecture comparison. | Unqualified legal claim; regulated escrow representation. | Public custody does not provide confidentiality or legal status. |

## Naming and semantic safeguards

- BumpBox is the accepted current project name under
  [ADR-0022](../decisions/ADR-0022-public-branding.md), subject to production
  naming diligence.
- Package Vault is a provisional component codename.
- “Bump” is a branding reference to Solana PDA bump seeds.
- The name does not mean every BumpBox component or account uses a PDA.
- “Box” does not imply insured, secret, private, or legally regulated storage.
- The BumpEnclave former working name was retired because it created TEE and
  confidential-execution ambiguity; it is historical terminology only.
- “Vault” does not imply insured, legally regulated, inaccessible, or risk-free
  custody.
- “Commitment” means an integrity commitment, not encryption.
- “Permissionless finalization” means any address may submit an eligible
  transaction but cannot choose its amount or destination.
- “Finalized” is a chain commitment state and is not the same as indexed or
  reconciled.
- “Protected prepay” may be used only as explanatory prototype copy with clear
  limitations.
- “Escrow” may appear in technical comparison but must not be used as an
  unqualified legal claim.

## Misleading or prohibited primary product language

Do not use the following as affirmative BumpBox product claims:

- trustless;
- anonymous;
- private blockchain;
- confidential escrow;
- secure enclave;
- guaranteed refund;
- guaranteed fairness;
- walletless;
- gas-free;
- audited;
- production-ready;
- legally regulated escrow;
- automatic execution; or
- smart-contract magic.

Negation, risk explanation, and attributed prior-art comparison may use a term
when needed to prevent misunderstanding.

## Source basis and decision dependencies

- [Product contract](product-contract.md) is the accepted normative source for
  the product boundaries summarized by these terms.
- [ADR-0000](../decisions/ADR-0000-project-identity-and-positioning.md) governs
  accepted positioning, confidentiality limitations, and the LuKul boundary.
- [ADR-0021](../decisions/ADR-0021-reference-kernel-strategy.md) governs the
  accepted reference-backend strategy and replacement path.
- [ADR-0022](../decisions/ADR-0022-public-branding.md) governs the accepted
  current project and repository name and historical-name treatment.
- [Prior-art register](../research/prior-art-register.md),
  [settlement-backend conformance](../research/settlement-backend-conformance.md),
  and [differentiation analysis](../research/differentiation-analysis.md) support
  the prior-art and scope limits without making these terms novelty claims.
- [Open questions](../decisions/open-questions.md) keeps production naming
  diligence, validation, timing, custody, instruction enforcement, and
  implementation gates visible, including realization limits on resolved
  architecture choices.
