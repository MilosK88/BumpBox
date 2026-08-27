Artifact class: Architecture phase-entry gate
Status: Proposed
Owner acceptance: Pending
Delivery horizon: MVP architecture
Assurance: Prototype only; security unreviewed; legally unreviewed; production blocked
Implementation authority: None
Last updated: 2026-08-27

# AIP-2 Entry Gate

## Purpose

This document defines the conditions under which AIP-2 architecture documentation may begin. It does not itself satisfy those conditions and does not authorize implementation.

The current entry-gate outcome is `BLOCKED` pending owner response and a later
authorized decision-recording sprint. No recommendation, draft, or partial
response is a pass.

## Mandatory pass conditions

AIP-2 status is `PASS` only when all are true:

1. `GATE-POSITION-001` is resolved with a concrete accepted position.

2. `GATE-PRODUCT-001` accepts or explicitly amends the normative product input.

3. `GATE-KERNEL-001` selects one architecture assumption:

   - an existing backend;
   - one independent reference kernel;
   - no-custody adapter-only; or
   - an explicitly backend-neutral AIP-2 scope.

4. `GATE-AUDIENCE-001` identifies the intended technical and product-discovery
   audiences for architecture purposes.

5. `GATE-LUKUL-001` establishes the LuKul dependency and privacy boundary.

6. `GATE-ROLE-001` establishes address-level role assumptions for the trust and
   authority models.

7. No accepted gate contradicts:

   - the [product contract](../product/product-contract.md);
   - [ADR-0022](../decisions/ADR-0022-public-branding.md);
   - [clean-room provenance](../research/clean-room-provenance.md);
   - the [prior-art register](../research/prior-art-register.md);
   - the [backend-conformance findings](../research/settlement-backend-conformance.md);
   - prototype/mainnet restrictions.

8. The owner explicitly authorizes AIP-2 through `GATE-AIP2-001`.

An amended response passes only when its replacement is concrete, internally
consistent, within the documentation-only AIP-2 boundary, and recorded through
the later process below. A deferred mandatory response does not pass unless the
owner supplies a complete narrower AIP-2 scope that satisfies every applicable
condition.

## Non-blocking decisions

The following do not block AIP-2:

- final public license;
- exact toolchain;
- program framework;
- package manager;
- filesystem layout;
- exact state transitions;
- token-account design;
- commitment encoding;
- indexer vendor;
- web framework;
- Kora; and
- Package Vault final public component name.

They remain required at their later gates. In particular, a license decision
does not authorize license realization, and the absence of a license does not
authorize public reuse.

## What AIP-2 may produce

AIP-2 may create:

- system context;
- stakeholder register;
- C4 context and container views;
- trust-boundary views;
- actor and authority matrix;
- source-of-truth matrix;
- on-chain/off-chain responsibility boundary;
- quality-attribute scenarios;
- backend boundary at the level authorized by `GATE-KERNEL-001`; and
- proposed ADRs for protocol/backend boundaries and role separation.

Every artifact remains architecture documentation and must preserve its source
classification, owner status, assurance boundary, and deferred decisions.

## What AIP-2 may not produce

AIP-2 may not:

- define exact agreement or claim transitions;
- choose deadline inequalities;
- define resolver timeout behavior;
- define PDA seeds;
- define account sizes;
- define instruction account lists;
- define token CPIs;
- initialize Anchor;
- install a toolchain;
- create manifests;
- write Rust or TypeScript;
- generate clients;
- connect to Solana; or
- deploy anything.

It also may not convert an accepted architecture assumption into program
behavior or production authorization.

## Gate-status table

The seven required owner gates are shown with `Required` set to `Yes`. The
license gate is included for decision-packet completeness and is explicitly
non-blocking.

| Gate | Required | Current status | Evidence | Pass condition |
| ---- | -------: | -------------- | -------- | -------------- |
| `GATE-POSITION-001` | Yes | Pending owner response | [Owner packet](../product/owner-decision-gates.md#gate-position-001); proposed [ADR-0000](../decisions/ADR-0000-project-identity-and-positioning.md) | Concrete accepted or precisely amended position is recorded. |
| `GATE-PRODUCT-001` | Yes | Pending owner response | [Owner packet](../product/owner-decision-gates.md#gate-product-001); proposed [product contract](../product/product-contract.md) | Normative AIP-2 product input is accepted or precisely amended and recorded. |
| `GATE-KERNEL-001` | Yes | Pending owner response | [Owner packet](../product/owner-decision-gates.md#gate-kernel-001); proposed [ADR-0021](../decisions/ADR-0021-reference-kernel-strategy.md) | One permitted backend assumption or a complete consistent amendment is recorded. |
| `GATE-AUDIENCE-001` | Yes | Pending owner response | [Owner packet](../product/owner-decision-gates.md#gate-audience-001); proposed [audience evidence](../product/target-users-and-adoption.md) | Technical and product-discovery audiences for architecture use are explicit. |
| `GATE-LUKUL-001` | Yes | Pending owner response | [Owner packet](../product/owner-decision-gates.md#gate-lukul-001); proposed [product contract](../product/product-contract.md) | Dependency, privacy, signing, authority, outage, and future-adapter boundary is explicit. |
| `GATE-ROLE-001` | Yes | Pending owner response | [Owner packet](../product/owner-decision-gates.md#gate-role-001); proposed actor model in the [product contract](../product/product-contract.md) | Complete address-level relationships for AIP-2 trust modelling are recorded. |
| `GATE-LICENSE-001` | No | Pending owner response | [Owner packet](../product/owner-decision-gates.md#gate-license-001); proposed [ADR-0023](../decisions/ADR-0023-public-license.md) | Non-blocking; any selection still requires a later realization sprint. |
| `GATE-AIP2-001` | Yes | Pending owner response | [Owner packet](../product/owner-decision-gates.md#gate-aip2-001); this entry gate | Owner authorization is explicit and all mandatory prerequisites pass. |

## Failure conditions

AIP-2 status is `FAIL` or `BLOCKED` if:

- a mandatory gate is omitted;
- the owner defers a mandatory gate without authorizing a narrower AIP-2 scope;
- product and backend assumptions contradict;
- LuKul becomes an MVP dependency;
- the source platform becomes authoritative for funds;
- the settlement backend becomes authoritative for private service records;
- the role model permits an obvious unilateral release or dispute path; or
- the requested AIP-2 scope contains implementation work.

`UNKNOWN` or an ambiguous amendment cannot be promoted to `PASS`.

## Post-owner-response process

A separate authorized sprint must:

1. read the owner response;
2. validate every response value;
3. update the relevant ADRs and product status;
4. update this entry gate;
5. create a reviewed decision commit;
6. push the decision branch; and
7. verify that AIP-2 is either authorized or blocked.

Those steps are not performed in AIP-1B.3.

## Source basis and decision dependencies

- [Owner-decision packet](../product/owner-decision-gates.md)
- [Product contract](../product/product-contract.md)
- [Target users and adoption](../product/target-users-and-adoption.md)
- [ADR-0000: Project identity and positioning](../decisions/ADR-0000-project-identity-and-positioning.md)
- [ADR-0021: Reference-kernel strategy](../decisions/ADR-0021-reference-kernel-strategy.md)
- [ADR-0022: Public branding](../decisions/ADR-0022-public-branding.md)
- [Open owner questions](../decisions/open-questions.md)
