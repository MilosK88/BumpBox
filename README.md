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
AIP-2 documentation is authorized; AIP-2 content has not begun, AIP-3 is not
authorized, and program implementation remains unauthorized. The toolchain
remains proposed.

## License status

The repository is publicly visible for architecture review. Apache License 2.0
has been selected through accepted
[ADR-0023](docs/decisions/ADR-0023-public-license.md), but license realization
has not started. No `LICENSE` or `NOTICE` file exists, the repository must not
yet be described as license-realized, and default copyright restrictions apply
until the exact approved license text is added in a separate authorized sprint.

The project is intended to become open source in a later owner-authorized phase.
That future intent does not currently grant permission to use, copy, modify, or
redistribute repository content. OQ-LICENSE-001 records the accepted choice and
pending realization in the
[open-question register](docs/decisions/open-questions.md#oq-license-001-public-license).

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
- [Decision governance and ADR index](docs/decisions/README.md)
- [ADR-0022: Current public branding](docs/decisions/ADR-0022-public-branding.md)
- [Decision register](docs/decisions/decision-register.md)
- [Open owner questions](docs/decisions/open-questions.md)
- [Clean-room provenance](docs/research/clean-room-provenance.md)
- [Security policy](SECURITY.md)
