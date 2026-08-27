---
id: ADR-0022
title: Adopt BumpBox as the current project and repository name
decision_status: accepted
realization_status: implemented
delivery_horizon: mvp
assurance_status: prototype_only
date: 2026-08-27
deciders:
  - project-owner
---

# ADR-0022: Adopt BumpBox as the Current Project and Repository Name

## Decision summary

The project owner accepts BumpBox as the current project and repository name
for the prototype and architecture phase. This decision replaces historical
working names without accepting the proposed product positioning, protocol,
target cohort, Package Vault branding, or any implementation work.

## Context

ServiceProof was the original architecture codename and is historical source
context only. BumpEnclave was the first repository working name and is now a
historical working name. “Enclave” created avoidable ambiguity with trusted
execution environments and confidential execution, neither of which the
prototype provides.

The project owner selected BumpBox as the current name after the local folder
and GitHub repository were renamed. The documentation needs one accepted source
for the current identity while preserving the distinction between branding and
technical namespaces.

## Decision question

What current project and repository name should the prototype and architecture
documentation use?

## Scope

This decision governs the current project name, repository name, local working
directory reference, and documentation terminology for the prototype and
architecture phase.

## Out of scope

This decision does not provide legal or trademark clearance, reserve a package
name, domain, or social handle, select a permanent production trademark, accept
product positioning or protocol decisions, authorize implementation, or
finalize the Package Vault component codename.

## Architectural drivers

- The current identity must be simple and consistent across the repository.
- The name must avoid suggesting confidential or TEE-backed execution.
- Public branding must remain independent from protocol serialization and
  account schemas.
- Renaming must remain feasible before public adoption and production use.

## Binding constraints

- The repository remains a prototype-only architecture and documentation
  project.
- The name must not imply privacy, confidentiality, insured custody, regulated
  escrow, legal clearance, or production assurance.
- Cryptographic and persisted technical namespaces must remain independently
  governed.
- Package Vault remains a provisional component codename.

## Assumptions

- Public adoption and production brand investment have not begun.
- Legal, trademark, package-registry, domain, social-handle, and market-
  confusion diligence remains incomplete.
- No protocol serialization or persisted account schema currently depends on a
  public brand.

## Credible options

1. Continue the historical BumpEnclave working name as the current name.
2. Adopt BumpBox as the current project and repository name.
3. Keep the project unnamed until production naming diligence is complete.

## Evaluation criteria

This record evaluates semantic clarity, brevity, memorability, repository
consistency, independence from implementation detail, and reversibility before
public adoption.

## Option analysis

| Option | Benefits | Costs and risks | Assessment |
| --- | --- | --- | --- |
| Continue the historical BumpEnclave working name | No additional documentation migration | Continues avoidable TEE and confidential-execution ambiguity | Rejected as the current name |
| Adopt BumpBox | Short, memorable, neutral container metaphor with a Solana-relevant reference | Legal and market clearance remains incomplete; “Box” may imply storage or custody | Accepted for the current phase |
| Remain unnamed | Avoids committing to a current label | Makes repository and documentation references cumbersome and inconsistent | Rejected for the current phase |

## Decision

- Project name: BumpBox.
- GitHub repository: `MilosK88/BumpBox`.
- Local directory: `C:\dev\Projects\BumpBox`.
- BumpBox is the accepted name for the current prototype and architecture
  phase.
- Package Vault remains a provisional component codename.
- No legal trademark clearance is claimed.

The project owner made this decision explicitly on 2026-08-27.

## Rationale

- “Bump” references the Solana PDA bump-seed concept as branding.
- “Box” is a short, neutral container metaphor.
- The name avoids the former enclave implication.
- The name is concise and memorable.
- Branding remains independent from protocol serialization and account schemas.

The “Bump” reference does not mean every BumpBox component or account uses a
PDA. The “Box” metaphor does not promise insured, secret, private, confidential,
or legally regulated storage.

## Normative consequences

- Current documentation MUST use BumpBox.
- Historical names MUST be explicitly labelled.
- Cryptographic domains, PDA seeds, program IDs, account discriminators, and
  persisted schemas MUST NOT depend on the public brand unless a separate ADR
  is accepted.
- Package names and domains MUST be selected separately.
- Production launch remains blocked on appropriate naming and legal diligence.

## Positive consequences

- The project has a simpler current name.
- Documentation no longer creates avoidable TEE confusion.
- The local folder, GitHub repository, and documentation have one current
  identity.
- Public references are shorter and easier to say.

## Negative consequences and accepted trade-offs

- Legal and market name clearance remains incomplete.
- “Box” may still imply custody or storage unless limitations remain clear.
- Another rename remains possible before production.
- Repository URLs and documentation changed.

## Security and privacy impact

The name supplies no security, privacy, anonymity, confidentiality, custody, or
legal assurance. BumpBox remains a prototype-only, security-unreviewed,
legally unreviewed, and production-blocked project.

## Operational impact

Current documentation and repository references use BumpBox. Existing clones,
bookmarks, package candidates, and external references may require later
updates, but this decision changes no Git history, protocol behavior, or
deployment setting.

## Compatibility and migration

The current GitHub URL is `https://github.com/MilosK88/BumpBox`. Previous
repository URLs may redirect, but current documentation uses the new URL. No
cryptographic namespace, program identifier, serialized account, or persisted
schema is migrated by this branding decision.

## Reversibility and exit strategy

Renaming remains feasible before public adoption. Cryptographic and on-chain
namespaces must remain brand-neutral to preserve that reversibility. Git history
is not rewritten. If another name is later accepted, a superseding ADR must
record the migration while preserving this decision history.

## Verification and fitness functions

- Repository scans identify BumpBox as the only current project and repository
  name.
- Every occurrence of a prior name is explicitly historical.
- Current path and repository references resolve to the BumpBox locations.
- No technical namespace, persisted schema, implementation authorization, or
  legal-clearance claim is introduced by the rename.

## Residual risks

- Legal, trademark, package-registry, domain, social-handle, and market-
  confusion diligence remains open under OQ-NAME-003.
- “Box” may be misunderstood as a custody or storage assurance.
- Package Vault may require separate public branding before a pilot.

## Deferred decisions

- [OQ-NAME-003: BumpBox legal and market name clearance](open-questions.md#oq-name-003-bumpbox-legal-and-market-name-clearance)
- Final public branding for Package Vault.
- Package-registry names, domains, and social handles.
- Production positioning and launch approval.

## Review triggers

- legal naming review;
- a material third-party conflict;
- package or domain reservation;
- a public pilot;
- production planning; or
- replacement of Package Vault branding.

## References

- [Repository README](../../README.md)
- [ADR-0000 decision history](ADR-0000-project-identity-and-positioning.md)
- [Decision register](decision-register.md)
- [Open owner questions](open-questions.md)
- [Clean-room provenance](../research/clean-room-provenance.md)
