# BumpBox

**BumpBox is the accepted current project and repository name for the prototype
and architecture phase.** The decision is recorded in
[ADR-0022](docs/decisions/ADR-0022-public-branding.md). Legal, trademark,
package-registry, domain, social-handle, and market-confusion diligence remains
incomplete.

BumpBox is an accepted privacy-minimizing service-delivery claim and settlement-
policy layer for recurring prepaid-service prototypes. Package Vault remains
the provisional component codename for the selected independently authored
Solana reference settlement kernel strategy. The project is positioned
around delivery claims and policy rather than as a new generic escrow protocol;
generic escrow, milestone settlement, and optimistic work settlement already
have prior art.

## Current phase

The repository currently contains architecture and decision documentation only.
It has no program, application, package manifest, deployable artifact, or
installation procedure.

The product contract, MVP/non-goals, and terminology are accepted inputs for
AIP-2 architecture. The two-layer audience is accepted for architecture use but
is not market-validated. LuKul isolation is a binding architecture boundary.
AIP-2 proposed architecture documentation is in progress on bounded
documentation branches. Proposed quality documentation is now being drafted
in the [quality-attribute scenario specification](docs/architecture/quality-attribute-scenarios.md).
The seven architecture specifications, ADR-0006, and ADR-0007 remain proposed
pending AIP-2C owner review; quality verification has not been executed.
AIP-3 is not authorized, program implementation remains unauthorized, and the
toolchain remains proposed.

## License status

The repository is licensed under the Apache License, Version 2.0. The realized
license text is in [LICENSE](LICENSE), following accepted
[ADR-0023](docs/decisions/ADR-0023-public-license.md). Unless otherwise stated,
repository-authored content is covered by that license. Third-party material
remains governed by its own license.

Apache-2.0 does not grant rights to the BumpBox names, marks, or branding.
Project-specific legal advice has not been obtained. Licensing changes none of
the prototype, production, real-funds, or mainnet restrictions below.

## Prototype warning and boundaries

This is an educational localnet/devnet prototype. It MUST NOT be used with real
money, mainnet, production wallets, production systems, or real customer data.
It makes no claim to be legal escrow, and no security audit has been completed.

BumpBox is not a trusted execution environment, a secure hardware enclave,
or a confidential on-chain execution system. Wallet addresses, token amounts,
transaction timing, and chain relationships remain public and may be linkable.
The design minimizes unnecessary disclosure; it does not make participants or
transactions anonymous.

LuKul is independent of this repository. Current LuKul users are not the primary
MVP cohort; the estimate that fewer than 10% would accept wallet friction is
founder-supplied evidence, not market validation.
Agents MUST NOT access LuKul source code, databases, production systems,
origins, secrets, customer records, private identifiers, or private service data
in this repository or during the MVP. Any future LuKul bridge requires a
separate owner-authorized integration phase, a sanitized asynchronous interface,
a separate security review, and an explicit boundary that keeps LuKul
independently usable. The bridge may expose only a read-only status-consumer
surface on the LuKul side. No current LuKul access is authorized.

No novelty claim is made. The accepted positioning remains bounded by the
reviewed prior-art findings and does not claim unsupported invention.

## Documentation

- [Documentation map](docs/README.md)
- [Product documentation](docs/product/README.md)
- [Accepted product contract for AIP-2](docs/product/product-contract.md)
- [Accepted owner decision record](docs/product/owner-decision-record-2026-08-27.md)
- [Passed AIP-2 entry gate](docs/architecture/aip-2-entry-gate.md)
- [Architecture documentation standard](docs/architecture/README.md)
- [Proposed trust model](docs/architecture/trust-model.md)
- [Proposed complete authority matrix](docs/architecture/authority-matrix.md)
- [Proposed quality-attribute scenarios and fitness functions](docs/architecture/quality-attribute-scenarios.md)
- [Proposed ADR-0007: Role separation](docs/decisions/ADR-0007-role-separation.md)
- [Decision governance and ADR index](docs/decisions/README.md)
- [ADR-0022: Current public branding](docs/decisions/ADR-0022-public-branding.md)
- [Decision register](docs/decisions/decision-register.md)
- [Open owner questions](docs/decisions/open-questions.md)
- [Clean-room provenance](docs/research/clean-room-provenance.md)
- [Security policy](SECURITY.md)
