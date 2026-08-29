---
id: ADR-0007
title: Define address-level role separation and authority limitations
decision_status: proposed
realization_status: not_started
delivery_horizon: mvp
assurance_status: prototype_only
date: 2026-08-29
deciders:
  - project-owner
authors: []
reviewers: []
---

# ADR-0007 — Define Address-Level Role Separation and Authority Limitations

## Decision summary

OPTION_2, logical-role separation with minimum address guards, is recommended
for owner review. It preserves accepted address inequalities, makes bounded
capabilities and explicit non-authorities visible, separates role/address/
controller/human identity, and represents upgrade authority as a distinct
potential superuser. The recommendation is **not accepted**; the owner gate
remains pending, realization has not started, and implementation authority is
none.

## Context

The accepted product contract defines clients, providers, claim submitters,
resolvers, permissionless finalization, controlled principal, and private-
source separation. The owner accepted a minimum set of address-level role
relationships through `GATE-ROLE-001`, while explicitly deferring instruction
enforcement, key governance, rotation, recovery, and deployment authority.

The proposed [trust model](../architecture/trust-model.md) now exposes protected
assets, trust zones, superusers, and abuse cases. The proposed
[authority matrix](../architecture/authority-matrix.md) classifies every
protected action against every logical role. These artifacts show why an
address-only model is necessary but insufficient: different public keys do not
prove different people, controllers, beneficial owners, custodians, multisig
signers, neutrality, or non-collusion.

Without a context-level decision, AIP-3 could accidentally invent signer
permissions or treat operational components as authorities. Conversely, an
overly strict rule requiring every logical role to use a separate address would
add keys, liveness failure, privacy linkage, and custody burden without proving
real-world independence.

## Decision question

> Which logical roles may share addresses or controllers, which must be
> address-distinct, what capabilities belong to each role, and what
> limitations remain because public-key separation cannot prove real-world
> independence?

## Scope

This ADR covers:

- logical role definitions;
- accepted address inequalities;
- provider/claim-submitter overlap;
- distinct claim-submitter limits;
- resolver limits;
- administrator limits;
- permissionless-caller limits;
- upgrade authority as a separate logical role;
- address versus signer versus controller versus human identity;
- custodial and multisig common-control risks;
- context-level allowed and prohibited powers;
- authority lifecycle and rotation principles; and
- implications for later signer-negative tests.

## Out of scope

This ADR does not decide exact instruction signer lists or accounts, Anchor
account constraints, PDA authorities or seeds, account layouts, exact state
guards or transitions, exact deadlines, resolver-timeout result, cancellation
or terminality rules, token CPI behavior, custody/accounting equations, exact
pause semantics, upgrade-authority retention or revocation, a multisig or
timelock product/duration, deployment mechanics, real-world identity
verification, KYC, legal neutrality, or production custody.

## Architectural drivers

- Apply least privilege and separation of duties to every protected action.
- Prevent any ordinary role from unilaterally moving or redirecting principal.
- Keep claim-submitter authority narrow and resolver authority claim-bounded.
- Preserve liveness without describing eligible submission as automatic or
  discretionary.
- Make upgrade authority visible as potential total logic replacement.
- Avoid claiming controller independence that public keys cannot prove.
- Avoid unnecessary mandatory keys, custody burden, and public linkability.
- Give AIP-3 a context-level authorization contract without designing
  instructions.
- Preserve reversibility before program/account assumptions persist.
- Remain compatible with proposed ADR-0006 and accepted product requirements.

## Binding constraints

The following accepted address-level inputs MUST be preserved:

```text
client != provider

provider may equal claim_submitter

resolver != client
resolver != provider
resolver != claim_submitter
resolver != protocol_administrator

protocol_administrator != resolver
```

The decision must also preserve these boundaries:

- A distinct claim submitter is proposal/cancellation only, with no approval,
  rejection, challenge, resolution, release, redirection, receipt, or
  administrator authority by virtue of that role.
- Protocol administrator has no principal withdrawal or provider-payout/client-
  refund redirection authority and is not resolver or upgrade authority by
  implication.
- Frontend, RPC, indexer, reconciler, source platform, adapter, webhook,
  application database, and read model have no financial authority.
- Permissionless callers have no result, amount, destination, eligibility, or
  policy discretion.
- Address inequality cannot prove real-world independence.
- Exact enforcement remains AIP-3.
- Upgrade-governance realization remains ADR-0017/AIP-4 or later.

## Assumptions

- The accepted role relationships remain valid architecture inputs.
- Package Vault remains the one proposed reference settlement authority for the
  MVP boundary, pending ADR-0006/AIP-2C acceptance.
- Logical roles can be modelled independently of addresses and operational
  controllers.
- Later instructions can enforce accepted address inequalities and capability
  bounds without determining beneficial ownership.
- A resolver remains a trusted bounded decision party rather than a neutral
  fact oracle.
- A retained upgrade authority would remain a critical trust dependency even
  if its address differs from every ordinary role.
- No role or overlap described here is implemented.

## Credible options

### OPTION_1 — Minimal accepted address separation only

Record only already accepted address inequalities and defer complete capability
and negative-authority modelling. This has the lowest immediate documentation
cost and avoids new recommendations, but leaves AIP-3 without a complete
context-level authorization contract. It hides important operational negative
authorities and upgrade risk.

### OPTION_2 — Logical-role separation with minimum address guards

Preserve accepted inequalities, define bounded capabilities and explicit non-
authorities, separate role/address/controller/human identity, represent upgrade
authority separately, and defer exact instruction and governance realization.
This option makes every protected action reviewable without adding unverifiable
identity claims or unnecessary mandatory address separation.

### OPTION_3 — Maximal address separation

Require every logical role to use a different public address. This is simple to
state and test at address level but adds key/custody/liveness burden, increases
public role linkage, conflicts with the accepted provider/submitter overlap,
and still cannot prove separate humans, controllers, beneficial owners,
multisig signers, or custodians.

### OPTION_4 — Controller-aware off-chain governance declarations

Add off-chain declarations or attestations concerning beneficial ownership,
custodial control, or common controllers. This may improve disclosure for later
operations, but introduces identity, privacy, truthfulness, retention,
enforcement, and governance dependencies outside current scope. Declarations
do not cryptographically prove independence.

### OPTION_5 — Defer ADR-0007 entirely to AIP-3

Do not establish a context-level authority model until exact instructions are
designed. This reduces current documentation but risks mechanism-first role
design, duplicated authority definitions, missed negative permissions, and
silent expansion of administrator, submitter, operational, or upgrade power.

## Evaluation criteria

Every option is evaluated against:

- least privilege;
- prevention of unilateral principal movement;
- clarity of negative authority;
- resolver boundedness;
- address-level enforceability;
- resistance to false independence claims;
- key-management burden;
- liveness;
- privacy and linkability;
- custodial-wallet compatibility;
- multisig compatibility;
- upgrade-authority visibility;
- implementation neutrality;
- testability;
- reversibility; and
- compatibility with ADR-0006 and accepted product requirements.

## Option analysis

| Criterion | OPTION_1 | OPTION_2 | OPTION_3 | OPTION_4 | OPTION_5 |
| --- | --- | --- | --- | --- | --- |
| Least privilege | Preserves minimum inequalities but leaves many powers implicit. | Complete bounded capabilities and negative authorities. | Separates addresses but not capability quality. | Adds declarations, not enforceable capability bounds. | Risks mechanism-driven overreach. |
| Unilateral principal movement | Product constraints remain but full role review is absent. | Explicitly denies submitter/admin/operational withdrawal or redirection. | Address count alone does not stop unsafe powers. | Declarations do not enforce settlement. | Depends entirely on later instruction design. |
| Resolver boundedness | Minimum inequality only. | Explicit binary claim-bounded model; exact outcome deferred. | Separate address but no additional outcome bound. | Could disclose controllers but not ensure neutrality. | Bound may be discovered too late. |
| Address enforceability | High for accepted minimum only. | High for minimum; honest about non-enforceable controller facts. | High for many inequalities, with high burden. | Low on chain; off-chain truth/governance required. | Deferred. |
| False independence claims | Weak; limitations can be overlooked. | Strong explicit non-assumption. | Poor if many addresses are mistaken for independence. | Better disclosure but unverifiable/operational. | Weak until later. |
| Key burden and liveness | Lowest. | Bounded; adds no mandatory inequality beyond accepted set. | Highest key, custody, recovery, and outage burden. | Adds governance/identity burden. | Unknown until implementation design. |
| Privacy/linkability | Minimum public roles. | Makes unavoidable public/controller limitations explicit. | More public role addresses and correlation. | Adds potentially sensitive controller data. | Risks unexamined leakage later. |
| Custodial/multisig compatibility | Compatible but under-modelled. | Compatible with explicit common-control limitations. | Superficial separation may fail under shared signers/custodian. | Requires declarations and ongoing verification. | Unresolved. |
| Upgrade visibility | Missing/weak. | Separate critical superuser without deciding retention. | Separate address but still common control possible. | Controller declarations add governance scope. | Can be omitted until too late. |
| Implementation neutrality | High but incomplete. | High; defines contract, not mechanisms. | Medium; mandates deployment/key topology. | Low/medium; mandates off-chain governance data. | High now, lower risk control. |
| Testability | Minimum inequality tests only. | Complete role/action and negative-authority tests can be derived later. | Many simple inequality tests but poor controller assurance. | Declaration/process tests, not independence proof. | No architecture-level test oracle. |
| Reversibility | High. | High before AIP-3; no new mandatory inequality. | Lower because clients/custody assume many keys. | Lower due identity/governance records. | High now but may create costly late redesign. |
| ADR-0006/product compatibility | Does not fully route operational non-authority. | Strong alignment with layered responsibility and accepted role rules. | Conflicts with accepted provider/submitter overlap unless amended. | Expands privacy/governance scope. | Weakens architecture-before-implementation sequencing. |

OPTION_2 best satisfies the complete set. OPTION_3 is not stronger real-world
separation; it is only more address separation. OPTION_4 may become useful for
production governance but is not justified for the educational MVP. OPTION_1
and OPTION_5 leave material authority ambiguity.

## Decision

**Recommendation:** `OPTION_2`.

OPTION_2 is recommended because it preserves accepted minimum inequalities,
makes capabilities and prohibitions explicit, keeps claim-submitter authority
narrow, keeps resolver authority bounded, removes administrator principal
authority, distinguishes address from controller/human identity, makes upgrade
authority visible as a separate superuser, avoids excessive mandatory key
separation and unverifiable controller assertions, gives AIP-3 an architecture-
level authorization contract, and remains reversible before implementation.

No decision is accepted by this recommendation.

Question:

Should ADR-0007 accept OPTION_2, preserving the accepted minimum address
inequalities while defining bounded logical-role capabilities, explicit
non-authorities, controller-overlap limitations, and a separate future
upgrade-authority trust boundary?

Response syntax:

```text
GATE-ADR0007-001: ACCEPT_OPTION_2
GATE-ADR0007-001: REJECT
GATE-ADR0007-001: DEFER
GATE-ADR0007-001: AMEND: <complete replacement role model>
```

Current status:

Pending owner response

## Normative consequences

Only if the owner later accepts OPTION_2:

1. Logical role, address, signer, controller, wallet, custodian, multisig, and
   beneficial owner MUST remain distinct concepts.
2. Accepted address inequalities MUST remain mandatory.
3. Provider MAY equal claim submitter.
4. A distinct claim submitter MUST remain proposal/cancellation only.
5. Resolver MUST remain distinct from parties, submitter, and administrator.
6. Resolver MUST NOT receive arbitrary amount or destination discretion.
7. Administrator MUST NOT receive principal withdrawal or redirection
   authority.
8. Permissionless callers MUST submit deterministic eligibility only.
9. Frontend and operational observers MUST remain non-authoritative for funds.
10. Upgrade authority MUST remain a separate potential total-replacement role.
11. No additional address inequality MUST become mandatory without another
    accepted decision.
12. Exact instruction/account enforcement MUST remain AIP-3.

If accepted, the [authority matrix](../architecture/authority-matrix.md) would
become the context-level capability source and the
[trust model](../architecture/trust-model.md) the trust/abuse source. Neither
would authorize implementation.

## Positive consequences

- Every protected action has an explicit context-level permission status.
- Security reviewers can see negative authority, not merely positive roles.
- Submitter compromise cannot be mistaken for release authority.
- Resolver and administrator powers remain separately bounded.
- Permissionless liveness remains compatible with no caller discretion.
- Upgrade risk is visible without prematurely choosing governance.
- AIP-3 receives stable authorization intent while preserving exact design
  freedom.
- Controller, multisig, and custody limitations prevent false independence
  claims.

## Negative consequences and accepted trade-offs

- The role/action matrix is large and requires disciplined traceability.
- Logical role separation does not prove real-world separation.
- Resolver boundedness still leaves wrong-outcome and liveness risk.
- Custodial wallets and multisigs can combine nominal roles invisibly or
  opaquely.
- Later key recovery/rotation work remains substantial.
- Explicit prohibitions require extensive signer/account/state negative tests
  in AIP-3 and later phases.
- Upgrade authority remains a critical residual risk until ADR-0017/AIP-4 and
  operational gates decide it.

## Security and privacy impact

**Security.** OPTION_2 minimizes ordinary role privilege, prevents admin/
submitter/supporting-system principal authority, and exposes logic replacement
as a separate superuser path. Compromise impact is limited to each role's
accepted/proposed bounds only if later instruction/account/state checks enforce
the matrix. Common controller, custodial control, collusion, malicious wallet
signing, and valid malicious upgrade remain residual threats.

**Liveness.** Minimum address guards avoid unnecessary key proliferation, but
dedicated resolver and later administrator/upgrade roles add availability and
recovery dependencies. Resolver timeout, claim cancellation, terminality,
pause/exit, and key loss remain later decisions. Permissionless callers can
improve submission liveness without deciding outcomes.

**Privacy and linkability.** More role addresses can disclose relationships;
fewer addresses can combine powers. OPTION_2 mandates only accepted minimum
inequalities and explicitly disclaims anonymity/independence. Public authority
addresses, fee payers, multisig signers where visible, timing, and transaction
relationships may remain correlatable. Off-chain controller declarations are
not selected.

**Key-management burden.** OPTION_2 avoids maximal separation but still requires
client, provider, resolver, and later governance keys/controllers. Custodial
wallets may improve recovery while concentrating control; multisigs may spread
signing while sharing signers across nominal roles. Neither product nor custody
arrangement is selected.

**Resolver neutrality.** Address separation reduces direct same-address overlap
but does not prove neutral judgment, separate beneficial ownership, or non-
collusion. The architecture promises bounded authority, not neutral/fair
resolution.

**Administrator abuse.** Administrator cannot seize/redirection principal or
act as resolver/upgrade authority by implication, but future pause/default
powers may still deny service. Exact fields, exits, and rotation are AIP-4.

**Upgrade authority.** Retained authority can replace all logic and defeat
ordinary controls. Separate role representation improves visibility but does
not select retention, controller, custody, quorum, delay, recovery, revocation,
or immutability.

## Operational impact

Later operations must inventory each controller, custody dependency, rotation,
revocation, loss/recovery path, and combined-role risk. Public monitoring should
distinguish role-address changes, program/upgrade authority, deployment
identity, version, and derived status. AIP-7 must decide custody, incident
response, release authorization, and production controls.

No wallet, custodian, multisig, timelock, deployment process, monitoring tool,
or provider is selected. No operational role exists merely because this ADR
names it.

## Compatibility and migration

OPTION_2 is compatible with proposed ADR-0006's layered responsibility: source
and adapters carry private-domain/intent responsibilities, Package Vault owns
proposed settlement, SPL Token owns raw token state, and observers remain
derived. It preserves the accepted provider/submitter overlap and minimum
inequalities.

Before implementation, changing the context-level role model is primarily a
documentation change. After accounts, instructions, clients, indexes, custody,
or deployment assumptions persist, changing role inequalities or authorities
could require versioning, account migration, key rotation, client updates, and
bounded exits. Those mechanisms are not designed here.

## Reversibility and exit strategy

The recommendation is highly reversible before AIP-3. It adds no mandatory
inequality beyond accepted rules and avoids selecting real-world identity or
governance products. If later evidence shows the minimum model is insufficient,
the owner can amend/supersede this ADR before implementation or accept a later
governance ADR with additional operational separation.

Once deployed roles and controller assumptions persist, reversal becomes
costly. Later designs must retain bounded exits and explicit authority lifecycle
so role rotation or backend migration does not create dual authority or strand
principal.

## Verification and fitness functions

Required architecture verification before acceptance:

- all 24 roles, 40 actions, and 960 matrix cells are complete;
- every allowed cell traces to accepted evidence;
- every unresolved/future cell names a later owner;
- accepted inequalities are exact and no additional inequality is hidden;
- submitter, resolver, administrator, permissionless, operational, project-
  owner, and upgrade negative authorities are explicit;
- controller/custodial/multisig limitations and every required overlap case are
  recorded;
- all nine authority lifecycles and 28 abuse cases are complete; and
- ADR-0006/ADR-0007 status and AIP-2C gates remain pending.

If later accepted, AIP-3 must derive positive and negative signer/account/state
tests from this authority contract. AIP-2B.4 must add measurable compromise,
authority-loss, liveness, privacy, and usability scenarios. AIP-4/6/7 must add
upgrade/admin/deployment/operational evidence. No tests are created or run by
this ADR sprint.

## Residual risks

- **Critical — upgrade authority:** potential total logic replacement until a
  later retain/revoke and governance decision.
- **Critical — resolver liveness/outcome:** timeout and recovery are unresolved;
  bounded authority does not ensure correctness or neutrality.
- **High — common control:** address inequality cannot prove separate
  controllers, beneficial owners, custodians, or multisig signers.
- **High — administrator abuse:** exact future powers and bounded-exit behavior
  remain unresolved.
- **High — signing deception:** a valid signature may follow hostile frontend,
  wallet, custodian, or social engineering.
- **High — private evidence:** access, disclosure, retention, and breach controls
  remain AIP-5/AIP-7.
- **High — implementation drift:** AIP-3 could violate the context matrix unless
  complete positive/negative traceability is required.

## Deferred decisions

- AIP-2B.4 measurable quality/security/privacy/liveness scenarios.
- ADR-0004 confirmation transitions.
- ADR-0005 exact resolver model.
- ADR-0010 resolver timeout and liveness outcome.
- ADR-0011 pause and exit behavior.
- ADR-0017/AIP-4 upgrade retention, governance, rotation, revocation,
  multisig/timelock, and immutability.
- AIP-3 exact states, signers, accounts, guards, deadlines, cancellation,
  permissionless eligibility, terminality, and negative tests.
- AIP-4 custody/accounting/admin fields and lifecycle.
- AIP-5 adapter/evidence/commitment/privacy mechanisms.
- AIP-6 wallet/signing/deployment technology and artifact verification.
- AIP-7 custody, monitoring, incident, release, security, and production gates.

## Review triggers

Review this ADR when:

- an AIP-2C owner response is recorded;
- AIP-3 proposes any signer/account/state permission;
- a new role, protected action, or authority appears;
- a role overlap or controller/custody dependency changes;
- resolver timeout or evidence access is selected;
- administrator/pause/exit powers are proposed;
- upgrade retention, custody, rotation, or immutability is proposed;
- wallet, multisig, custodian, deployment, or release architecture is selected;
- security/privacy scenarios contradict an assumption; or
- work approaches devnet, real value, mainnet, or production.

## References

- [Accepted owner decision record](../product/owner-decision-record-2026-08-27.md)
- [Accepted product contract](../product/product-contract.md)
- [Accepted MVP and non-goals](../product/mvp-and-non-goals.md)
- [Accepted terminology](../product/terminology.md)
- [Proposed system context](../architecture/system-context.md)
- [Proposed stakeholders and concerns](../architecture/stakeholders-and-concerns.md)
- [Proposed source-of-truth matrix](../architecture/source-of-truth-matrix.md)
- [Proposed on-chain/off-chain boundary](../architecture/onchain-offchain-boundary.md)
- [Proposed trust model](../architecture/trust-model.md)
- [Proposed authority matrix](../architecture/authority-matrix.md)
- [Proposed ADR-0006](ADR-0006-protocol-and-backend-boundary.md)
- [Decision register](decision-register.md)
- [Open owner questions](open-questions.md)
- [ADR governance and template](README.md)

Official signer, account, CPI/PDA, token, transaction, upgrade, wallet, fee-
payer, public-authority, and conceptual multisig facts were reused from the
completed AIP-2B.3A read-only discovery. They were not re-accessed on
2026-08-29. Source links and limitations are preserved in the proposed
[trust model](../architecture/trust-model.md#17-sources-and-references); no
external fact establishes an implemented BumpBox control.
