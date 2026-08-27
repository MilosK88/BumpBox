# Security Policy

## Supported status

BumpEnclave is a prototype and is not supported for production or mainnet use.
No security audit has been completed. Do not use real funds, production wallets,
real customer data, or production credentials with this repository.

## Prohibited material

Never place any of the following in source, documentation, examples, fixtures,
issues, pull requests, build logs, or commits:

- seed phrases, private keys, keypair JSON, wallet exports, or signing material;
- access tokens, passwords, API keys, private RPC endpoints, or environment
  secrets;
- real customer records, private LuKul material, or production identifiers; or
- mainnet deployment credentials or real asset details.

Use disposable localnet material only when a later phase explicitly authorizes
its generation. Keypairs and wallet files MUST NOT be committed.

## Reporting a concern

For a non-sensitive documentation or prototype defect, open a GitHub issue with
the minimum information needed to reproduce it. Do not include secrets, private
data, exploit payloads, or sensitive operational details in a public issue.

For a potentially sensitive vulnerability, use GitHub's private vulnerability
reporting flow only if the repository visibly offers that option. If no private
flow is available, publish no technical details; a minimal public request for a
private channel may state only that a security contact is needed.

The long-term public security contact or reporting mechanism is an unresolved
owner decision tracked as
[OQ-SECURITY-001](docs/decisions/open-questions.md#oq-security-001-public-security-reporting-mechanism).

## Explicit exclusions

Production operation, mainnet deployment, real-value settlement, and handling
of customer data are unsupported. Nothing in this repository is an assurance of
fitness for those uses.
