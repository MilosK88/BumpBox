---
id: ADR-0023
title: Select the public repository license
decision_status: accepted
realization_status: implemented
delivery_horizon: mvp
assurance_status: legally_unreviewed
date: 2026-08-27
date_decided: 2026-08-27
approval_evidence: ../product/owner-decision-record-2026-08-27.md
deciders:
  - project-owner
---

# ADR-0023: Select the Public Repository License

## Decision summary

Apache License 2.0 is selected and realized for BumpBox through the root
[`LICENSE`](../../LICENSE). The decision and realization remain legally
unreviewed and are not legal advice. `LICENSE` and `NOTICE` were absent during
AIP-1B.3D; the later realization created `LICENSE` without creating `NOTICE`.

## Context

BumpBox is publicly visible and the repository now contains the realized
Apache License 2.0 text. The repository currently contains documentation and is
intended to contain future program, client, SDK, generated-client, and adapter
artifacts only after their separate gates. License realization does not satisfy
those implementation gates or license third-party material or BumpBox branding.

A license choice should precede outside contributions and substantial reusable
code so contributors and consumers can understand permissions and conditions.
The official evidence below supports a bounded comparison; it does not resolve
jurisdiction-specific interpretation, dependency compatibility, trademark,
regulatory, entity, tax, export, or commercial-contract questions.

## Decision question

```text
Which public software license, if any, should govern BumpBox source,
documentation, future program code, generated clients, SDKs, and
adapter contracts?
```

## Scope

This decision covers:

- repository source;
- documentation;
- future program code;
- future client and SDK code;
- future adapter contracts; and
- contribution and reuse expectations.

## Out of scope

This decision excludes:

- private LuKul materials, which must never enter this repository;
- third-party dependencies and their independent licenses;
- trademarks and naming rights;
- domains and social handles;
- hosted services;
- future commercial agreements; and
- jurisdiction-specific regulatory questions.

It does not select a contribution agreement, copyright assignment, entity
structure, package-publication policy, or production distribution plan.

## Architectural drivers

- Future protocol, SDK, generated-client, and integration infrastructure is
  intended for public reuse after authorization.
- Reuse and contribution expectations should be explicit before outside work
  creates reliance or consent complexity.
- Patent, attribution, notice, generated-code, dependency, and trademark
  boundaries should be visible.
- License realization must remain separate from architecture and implementation
  authorization.
- The current legally unreviewed and production-blocked posture must remain
  explicit.

## Binding constraints

- The project owner accepted the license decision and separately authorized the
  bounded sprint that realized it.
- The exact accepted license text and current repository guidance govern the
  realized repository license scope.
- A BumpBox license cannot relicense private LuKul material or third-party work.
- A software license does not grant trademark rights, legal clearance, security
  assurance, or production authorization.
- Dependency obligations and generated-artifact provenance require separate
  verification.

## Assumptions

- The owner selected terms for public reuse, and the repository license file now
  realizes those terms for repository-authored content unless otherwise stated.
- No outside contribution has been accepted under a public repository license.
- No package, SDK, generated client, program, or adapter has been published from
  this repository.
- A single repository-wide policy is preferable initially, subject to later
  review of artifact-specific needs.

## Credible options

1. Apache License 2.0.
2. MIT License.
3. No public license for now.

`DEFER` remains a valid owner response and has the same current realization
effect as option 3: no public license is added.

## Evaluation criteria

- clarity of reuse permissions and conditions;
- treatment of contributor patent rights in the published text;
- attribution and notice burden;
- suitability for protocol, SDK, generated-client, and integration artifacts;
- contribution expectations;
- dependency and ecosystem compatibility work;
- trademark separation;
- ease of later realization; and
- cost of changing policy after third-party reliance or contributions.

## Option analysis

### Option 1 — Apache License 2.0

The official license text contains express copyright and contributor patent
grants, conditions for redistribution and modified-file notices, retention of
applicable notices, a conditional treatment of an existing `NOTICE` file, and
an express separation from trademark permission. It also includes warranty and
liability limitations.

Benefits for BumpBox include explicit patent-license language and a detailed
policy suitable for prospective protocol, SDK, generated-client, and
integration infrastructure. Costs include more text, more compliance detail,
and the need to evaluate notices, generated artifacts, dependencies, and
distribution practices carefully. The license text does not itself prove
compatibility with any future dependency or settle how a court would apply it.

### Option 2 — MIT License

The OSI-published MIT text grants broad software permissions, requires
preservation of the copyright and permission notice in copies or substantial
portions, and includes a warranty and liability disclaimer. It is brief and
familiar, which can make the policy easier for small contributors and consumers
to read and apply.

The MIT text does not contain a separate patent-license section comparable to
Apache License 2.0's section 3. That textual difference supports the current
preference for Apache-2.0; it is not a jurisdiction-specific conclusion about
implied rights or patent risk. Dependency compatibility and generated-code
terms would still need review.

### Option 3 — No public license for now

GitHub's official guidance states that, without a license, default copyright
law applies and broad reproduction, distribution, and derivative-work
permissions are not granted merely by publishing a repository. GitHub's terms
still permit platform-specific viewing and forking described by GitHub, which
is not equivalent to a general open-source license.

This option preserves the current restrictions but makes normal open-source
reuse and contribution difficult to invite confidently. Adding a license later
can become more complicated after outside contributions because contributor
consent, provenance, and reliance may need review.

## Decision

**Accepted decision:** Apache License 2.0.

The decision is based on BumpBox's intended mix of protocol, SDK,
generated-client, and integration infrastructure; the desirability of explicit
patent-license language; intended future public reuse; and the benefit of
selecting terms before external contributions or substantial reusable code.

This is an accepted architectural and legal-operations decision, not legal
advice. `decision_status` is `accepted`, `realization_status` is `implemented`,
the root `LICENSE` is realized, and no `NOTICE` file is created in this sprint.

## Decision realization — 2026-08-27

**Owner response:** `GATE-LICENSE-001: APACHE_2_0`.

**Acceptance date:** 2026-08-27.

**Authority:** Explicit project-owner decision.

Apache License 2.0 is selected for future repository licensing of source,
documentation, future program code, generated clients, SDKs, and generic
adapter contracts, subject to dependency and generated-artifact review.
Trademark rights, product naming, hosted services, private materials, and
third-party dependencies remain separate.

At acceptance time no `LICENSE` or `NOTICE` file existed and realization had
not started. The later bounded AIP-1B.4A sprint realized `LICENSE`; dependency
compatibility remains unverified, generated-artifact licensing remains to be
reviewed, and `NOTICE` obligations remain subject to reassessment. The decision
remains legally unreviewed and is not legal advice. The complete response is
preserved in the
[owner decision record](../product/owner-decision-record-2026-08-27.md).

## License realization — 2026-08-27

**Realization date:** 2026-08-27.

**License artifact:** [../../LICENSE](../../LICENSE).

**Authoritative source:**
https://www.apache.org/licenses/LICENSE-2.0.txt

**License SHA-256:**
`cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30`.

**NOTICE status:** Not created for the current repository state.

The official license text was reproduced exactly apart from LF normalization
and ensuring exactly one final newline. No custom wording, project preamble,
copyright line, trademark statement, or notice section was inserted into
`LICENSE`.

The current repository contains project-authored documentation and no
incorporated third-party source or existing upstream `NOTICE` file known to
require preservation in a root `NOTICE` artifact. This conclusion is limited to
the present repository state and must be reassessed when dependencies,
generated artifacts, copied assets, or external contributions are introduced.
Trademark and naming rights, hosted services, and third-party materials remain
separate. Project-specific legal review remains absent.

## Normative consequences

The authorized realization sprint establishes that:

- the repository MUST include the exact approved license text;
- future distribution and contribution guidance MUST identify applicable
  permissions, conditions, attribution, and notice handling;
- third-party dependency and generated-artifact terms MUST be verified rather
  than assumed from the repository license;
- documentation, program, client, SDK, and adapter scope MUST be stated
  consistently;
- trademark and naming rights MUST remain separate; and
- any required `NOTICE` treatment MUST follow the accepted policy and verified
  inputs.

These consequences authorize no program implementation or contribution process.

## Positive consequences

- Future reuse and contribution expectations would become explicit.
- The recommended text provides an express contributor patent-license grant.
- One initial policy can cover documentation and future code while retaining
  artifact provenance.
- Trademark permission remains expressly separate from software licensing.

## Negative consequences and accepted trade-offs

The owner accepted Apache-2.0 with these trade-offs, and realization is now
implemented:

- compliance is more detailed than under MIT;
- redistribution and notice handling require deliberate guidance;
- dependency-license compatibility still requires separate evidence;
- generated artifacts may carry upstream or generator-specific obligations;
- legal review may identify a need for different or additional terms; and
- later relicensing may require consent from relevant copyright holders.

If MIT or no license is selected, the patent-text or reuse/contribution
limitations described in the option analysis remain material.

## Security and privacy impact

A license does not establish security, audit, privacy, confidentiality,
correctness, production readiness, or fitness for custody. It does not weaken
the prohibition on secrets, key material, customer data, private identifiers,
or LuKul material. Public contribution workflows will need later security and
privacy controls independent of the license text.

## Operational impact

License realization added the root legal artifact and aligned current README and
decision status. Repository headers or notices where appropriate, contribution
guidance, dependency review, package metadata, generated-artifact handling,
release checklists, and external distribution remain subject to later bounded
work. No such operational change occurred in AIP-1B.3D.

## Compatibility and migration

Future dependencies, copied standards text, generated clients, templates, and
SDK outputs must be inventoried under their own terms. A repository license
cannot override incompatible third-party obligations. Moving from no license to
an accepted license is relatively simple before third-party contributions; a
later license change may require contributor consent and downstream migration
guidance.

## Reversibility and exit strategy

The decision is moderately reversible while the repository contains only
owner-authored documentation and no external contribution or published package.
Reversibility decreases after contributions, releases, or downstream reliance.
If evidence changes after realization, amend or supersede this accepted ADR and
review contributor and downstream reliance rather than silently changing the
license terms.

## Verification and fitness functions

The bounded realization verified the exact approved `LICENSE`, updated current
repository guidance, omitted `NOTICE` under the present-state rationale, and
preserved private and third-party licensing boundaries. Later authorized work
must verify dependency licenses, contribution guidance, and generated-artifact
headers where applicable, and must reassess `NOTICE` whenever repository content
changes materially.

## Residual risks

- **Project owner:** The distribution and contribution model may change before
  code publication.
- **Legal reviewer:** The bounded source comparison is not jurisdiction-specific
  advice and may omit project-specific legal considerations.
- **Dependency owner:** Future dependency or generator terms may be
  incompatible with the selected distribution plan.
- **Repository owner:** Outside contributions can increase consent, provenance,
  notice, and future relicensing complexity.
- **Brand owner:** Neither Apache-2.0 nor MIT supplies trademark or naming
  clearance.

## Remaining licensing work

- [OQ-LICENSE-001](open-questions.md#oq-license-001-public-license), resolved and
  realized for the current repository state.
- [GATE-LICENSE-001](../product/owner-decision-gates.md#gate-license-001),
  resolved through the owner response.
- Exact copyright-holder statement.
- Contribution agreement or developer certificate policy, if any.
- Artifact-specific headers and package metadata.
- Dependency compatibility and notice inventory.

## Review triggers

- first external contribution;
- first published package;
- first deployed program release;
- a material incompatible dependency;
- entity formation;
- commercial distribution; or
- legal advice requiring a change.

## References

| Source title | Publisher | URL | Access date | Supported conclusion | Limitation |
| --- | --- | --- | --- | --- | --- |
| Apache License, Version 2.0 | Apache Software Foundation | https://www.apache.org/licenses/LICENSE-2.0 | 2026-08-27 | The official text contains copyright and patent grants, redistribution and notice conditions, trademark separation, disclaimers, and liability limits. | The text does not provide BumpBox-specific legal advice or establish compatibility with future dependencies. |
| Apache License, Version 2.0 | Open Source Initiative | https://opensource.org/license/apache-2.0 | 2026-08-27 | OSI identifies Apache-2.0 as an approved license and publishes the stewarded text. | Approval does not decide whether Apache-2.0 is the correct license for BumpBox or satisfy project-specific diligence. |
| The MIT License | Open Source Initiative | https://opensource.org/license/mit | 2026-08-27 | The published text grants broad software permissions, requires retention of its notice, and contains warranty and liability disclaimers; it has no separate express patent-license section. | Textual comparison is not a legal conclusion about implied rights, jurisdictional treatment, or project-specific risk. |
| Licensing a repository | GitHub | https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository | 2026-08-27 | GitHub explains that public visibility without a license leaves default copyright restrictions in place, apart from platform rights such as viewing and forking under GitHub's terms. | GitHub states that its material is guidance rather than legal advice and does not decide BumpBox's license. |
