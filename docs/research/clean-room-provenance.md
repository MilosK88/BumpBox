# Clean-Room Provenance

## Policy

BumpEnclave requirements are independently derived from BumpEnclave's product
model, stated constraints, and owner decisions. This repository must preserve a
clear chain from those requirements to original architecture, specifications,
implementation, and tests.

## License status

The repository is publicly visible for architecture review. No public software
license has yet been selected or granted. Default copyright restrictions apply
until an owner-approved license is added.

The project is intended to become open source in a later owner-authorized phase.
That future intent does not currently grant reuse or redistribution permission.

Comparable projects may be studied only through public material and only for:

- architecture patterns;
- interoperability expectations;
- security practices; and
- evidence-based differentiation.

No source code, prose, diagrams, tests, schemas, or branding may be copied from
a comparable project. Observing a pattern does not authorize reproducing its
expression or implementation.

Public standards may be adopted with attribution. Official Solana examples may
be used only as understood and attributed technical references; they are not a
source for copying an implementation into this repository.

Agents MUST NOT access LuKul source code, databases, production systems,
origins, secrets, customer records, private identifiers, or private service data
in this repository or during the MVP. Those materials may never enter this
repository or its research process. Any future LuKul bridge work requires a
separate owner-authorized integration phase, a sanitized asynchronous interface,
a separate security review, and an explicit boundary that keeps LuKul
independently usable. This policy authorizes no current LuKul access.

## Future research record

Each prior-art or interoperability research artifact MUST record:

| Field | Required content |
| --- | --- |
| Source | Title, public URL, publisher or maintainer, and access date |
| Observation | A concise factual observation in original wording |
| Adopted concept | The abstract concept adopted, attribution, and why it fits BumpEnclave |
| Rejected concept | What was rejected and the independent reason |
| Independent decision | The BumpEnclave-specific conclusion and governing ADR or open question |
| Provenance check | Confirmation that no protected expression or private material was copied |

Research MUST separate observed facts from inference and recommendation. Novelty
or differentiation language remains blocked until the relevant prior-art review
and owner decision are complete.

## AIP-1B.1 research record — 2026-08-27

- **Sprint:** AIP-1B.1 — Reference-Kernel Conformance and Prior-Art Gate.
- **Research date:** 2026-08-27.
- **Comparables examined:** Trustless Work, Covenant, AgenC, Nebulon, Solana
  Foundation Escrow, Solana Subscriptions and Allowances, and Worqen.
- **Evidence types examined:** Official product pages; repository metadata;
  immutable README, architecture, state-machine, security, audit-status,
  license, deployment, release, and published IDL/interface artifacts; and
  bounded finalized public Solana account lookups.
- **Implementation-source boundary:** No external Rust handler, account-
  validation implementation, test source, or application source was inspected.
- **Repository access:** No external repository was cloned and no repository
  archive was downloaded.
- **Copying boundary:** No external code, prose, diagram, schema, test, or
  branding was copied. Research conclusions and tables were independently
  written. Exact field/account/instruction names were reproduced only where
  necessary to compare a public interface.
- **Exact technical identifiers reproduced:** Public program and ProgramData
  addresses; transaction/deployment slots where relevant; version numbers;
  license identifiers; immutable commit and release identifiers; published
  binary hashes; and interface identifiers such as `create_job`,
  `finalize_payment`, `platform_authority`, `HourlyInvoice`, `JobEscrow`, and
  `SubscriptionAuthority`.
- **Private-material boundary:** No LuKul access occurred and no private source
  data, identifier, service record, customer information, or credential entered
  the research.
- **Clean-room reviewer statement:** The AIP-1B.1 artifacts distinguish source-
  supported fact, source claim, conflicting source claim, chain observation,
  inference, recommendation, and unknown. Similarity is used only to test scope
  and backend fit; it is not used as an implementation blueprint or novelty
  claim.
- **Unresolved evidence gaps:** Worqen's immutable current interface/source-to-
  mainnet mapping and authority custody; Covenant's license and dispute-liveness
  status; Trustless Work's current Solana deployment; Nebulon's public
  interface/license/deployment; and several comparables' surplus and resolver
  limits.

Independent implementation of an abstract concept is permitted only after all
of the following occur:

1. BumpEnclave requirements are independently documented in authoritative
   specifications.
2. The project owner changes the governing ADR to an accepting disposition.
3. A later bounded implementation prompt is derived from those BumpEnclave
   specifications.
4. Comparable implementation source is not used as a coding reference.

AIP-1B.1 satisfies none of the implementation-authorization conditions by
itself.
