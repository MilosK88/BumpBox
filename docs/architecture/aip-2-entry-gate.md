Artifact class: Architecture phase-entry gate
Status: PASS
Owner acceptance: Recorded on 2026-08-27
Delivery horizon: MVP architecture
Assurance: Prototype only; security unreviewed; legally unreviewed; production blocked
Implementation authority: AIP-2 documentation only
Last updated: 2026-08-27

# AIP-2 Entry Gate

## Purpose

This document defines and records the conditions under which AIP-2 architecture
documentation may begin. The conditions are satisfied by the explicit owner
responses recorded on 2026-08-27. This gate does not authorize implementation.

The current entry-gate outcome is `PASS`. The authoritative responses are in the
[owner decision record](../product/owner-decision-record-2026-08-27.md); no
recommendation, draft, partial response, or inferred choice produced this pass.

```text
AIP-2 documentation is authorized.

AIP-2 content has not yet begun.

AIP-3 is not authorized.

Program implementation remains blocked.
```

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

Every condition above is satisfied by the exact accepted responses shown in the
gate-status table. No amendment or deferred mandatory response was used.

## Non-blocking decisions

The following do not block AIP-2:

- later license, `NOTICE`, dependency, and distribution compliance review;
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

They remain required at their later gates. Apache License 2.0 is selected and
realized in the repository [LICENSE](../../LICENSE). That realization remains
legally unreviewed, licenses no third-party material or BumpBox branding, and
does not change the documentation-only AIP-2 authorization.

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
- backend boundary at the level authorized by `GATE-KERNEL-001`;
- proposed ADR-0006 for protocol/backend boundaries; and
- proposed ADR-0007 for role separation.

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
license gate is included for decision-record completeness and remains
non-blocking for AIP-2.

| Gate | Required | Exact owner response | Decision record and affected accepted artifact | Result |
| ---- | -------: | -------------------- | ---------------------------------------------- | ------ |
| `GATE-POSITION-001` | Yes | `GATE-POSITION-001: ACCEPT` | [Owner record](../product/owner-decision-record-2026-08-27.md); accepted [ADR-0000](../decisions/ADR-0000-project-identity-and-positioning.md) | PASS |
| `GATE-PRODUCT-001` | Yes | `GATE-PRODUCT-001: ACCEPT` | [Owner record](../product/owner-decision-record-2026-08-27.md); accepted [product contract](../product/product-contract.md), [MVP boundary](../product/mvp-and-non-goals.md), and [terminology](../product/terminology.md) | PASS |
| `GATE-KERNEL-001` | Yes | `GATE-KERNEL-001: OPTION_2` | [Owner record](../product/owner-decision-record-2026-08-27.md); accepted [ADR-0021](../decisions/ADR-0021-reference-kernel-strategy.md) | PASS |
| `GATE-AUDIENCE-001` | Yes | `GATE-AUDIENCE-001: TWO_LAYER_AUDIENCE` | [Owner record](../product/owner-decision-record-2026-08-27.md); accepted architecture [audience assumption](../product/target-users-and-adoption.md) | PASS |
| `GATE-LUKUL-001` | Yes | `GATE-LUKUL-001: ACCEPT` | [Owner record](../product/owner-decision-record-2026-08-27.md); binding boundary in the accepted [product contract](../product/product-contract.md) | PASS |
| `GATE-ROLE-001` | Yes | `GATE-ROLE-001: ACCEPT_RECOMMENDED` | [Owner record](../product/owner-decision-record-2026-08-27.md); address-level assumptions reflected in the accepted [product contract](../product/product-contract.md) | PASS |
| `GATE-LICENSE-001` | No | `GATE-LICENSE-001: APACHE_2_0` | [Owner record](../product/owner-decision-record-2026-08-27.md); accepted and implemented [ADR-0023](../decisions/ADR-0023-public-license.md); [LICENSE](../../LICENSE) | PASS (non-blocking; realization implemented) |
| `GATE-AIP2-001` | Yes | `GATE-AIP2-001: AUTHORIZE_AFTER_GATE_PASS` | [Owner record](../product/owner-decision-record-2026-08-27.md); this entry gate | PASS |

## Contradiction review

- Positioning is accepted through ADR-0000.
- The product contract is accepted for architecture use.
- Package Vault is selected as one minimal reference kernel; no second backend
  implementation is authorized.
- The two-layer audience is accepted for architecture use; market validation is
  not established.
- LuKul isolation is a binding architecture boundary.
- Address-level role assumptions are accepted; instruction enforcement remains
  unresolved.
- No accepted response contradicts accepted branding ADR-0022, the clean-room
  policy and provenance, the prior-art register, backend-conformance findings,
  or prototype/mainnet restrictions.
- `GATE-AIP2-001` explicitly authorizes AIP-2 documentation after this pass.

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

## Completed owner-response realization process

AIP-1B.3D is authorized to:

1. read the owner response;
2. validate every response value;
3. update the relevant ADRs and product status;
4. update this entry gate;
5. create a reviewed decision commit;
6. push the decision branch; and
7. verify that AIP-2 is either authorized or blocked.

The decision and entry-gate updates are recorded in this sprint. Commit and
remote preservation occur only after the complete validation required by the
AIP-1B.3D work order. AIP-2 content has not begun.

## Source basis and decision dependencies

- [Owner-decision packet](../product/owner-decision-gates.md)
- [Product contract](../product/product-contract.md)
- [Target users and adoption](../product/target-users-and-adoption.md)
- [ADR-0000: Project identity and positioning](../decisions/ADR-0000-project-identity-and-positioning.md)
- [ADR-0021: Reference-kernel strategy](../decisions/ADR-0021-reference-kernel-strategy.md)
- [ADR-0022: Public branding](../decisions/ADR-0022-public-branding.md)
- [Open owner questions](../decisions/open-questions.md)

## AIP-2 progress clarification — 2026-08-28

- **Date:** 2026-08-28.
- **Current progress:** AIP-2 proposed documentation is now in progress.
  AIP-2B.1 is committed on its documentation branch. AIP-2B.2 proposed
  responsibility and data-boundary documents are being drafted. No AIP-2
  document is owner-accepted yet, and program implementation remains blocked.

This dated clarification does not rewrite the historical `PASS` decision or
expand its documentation-only authorization.
