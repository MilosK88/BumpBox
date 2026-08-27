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
