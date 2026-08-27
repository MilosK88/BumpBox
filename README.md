# BumpBox

**BumpBox is the accepted current project and repository name for the prototype
and architecture phase.** The decision is recorded in
[ADR-0022](docs/decisions/ADR-0022-public-branding.md). Legal, trademark,
package-registry, domain, social-handle, and market-confusion diligence remains
incomplete.

BumpBox is the current name for a proposed privacy-minimizing service-delivery
claim orchestration and settlement-policy layer for Solana prototypes. Package
Vault remains the provisional component codename for its proposed independent
Solana reference settlement kernel. The project is deliberately positioned
around delivery claims and policy rather than as a new generic escrow protocol;
generic escrow, milestone settlement, and optimistic work settlement already
have prior art.

## Current phase

The repository currently contains architecture and decision documentation only.
It has no program, application, package manifest, deployable artifact, or
installation procedure.

## License status

The repository is publicly visible for architecture review. No public software
license has yet been selected or granted. Default copyright restrictions apply
until an owner-approved license is added.

The project is intended to become open source in a later owner-authorized phase.
That future intent does not currently grant permission to use, copy, modify, or
redistribute repository content. The license decision remains open in
[OQ-LICENSE-001](docs/decisions/open-questions.md#oq-license-001-public-license).

## Prototype warning and boundaries

This is an educational localnet/devnet prototype. It MUST NOT be used with real
money, mainnet, production wallets, production systems, or real customer data.
It makes no claim to be legal escrow, and no security audit has been completed.

BumpBox is not a trusted execution environment, a secure hardware enclave,
or a confidential on-chain execution system. Wallet addresses, token amounts,
transaction timing, and chain relationships remain public and may be linkable.
The design minimizes unnecessary disclosure; it does not make participants or
transactions anonymous.

LuKul is independent of this repository. Current LuKul users are not the MVP
adoption cohort because fewer than 10% are expected to accept wallet friction.
Agents MUST NOT access LuKul source code, databases, production systems,
origins, secrets, customer records, private identifiers, or private service data
in this repository or during the MVP. Any future LuKul bridge requires a
separate owner-authorized integration phase, a sanitized asynchronous interface,
a separate security review, and an explicit boundary that keeps LuKul
independently usable. The bridge may expose only a read-only status-consumer
surface on the LuKul side. No current LuKul access is authorized.

No novelty claim is made. Prior-art findings must be reviewed before any public
differentiation language is approved.

## Documentation

- [Documentation map](docs/README.md)
- [Proposed product documentation](docs/product/README.md)
- [Proposed product contract](docs/product/product-contract.md)
- [Architecture documentation standard](docs/architecture/README.md)
- [Decision governance and ADR index](docs/decisions/README.md)
- [ADR-0022: Current public branding](docs/decisions/ADR-0022-public-branding.md)
- [Decision register](docs/decisions/decision-register.md)
- [Open owner questions](docs/decisions/open-questions.md)
- [Clean-room provenance](docs/research/clean-room-provenance.md)
- [Security policy](SECURITY.md)
