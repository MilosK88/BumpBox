# Repository Agent Rules

These rules apply to the entire BumpEnclave repository. A more specific future
`AGENTS.md` may add constraints for its subtree but MUST NOT weaken these rules.

## Phase protocol

1. Begin every phase with read-only discovery of the workspace, repository
   state, applicable instructions, dependencies, and owner decision gates.
2. Work in one explicitly bounded phase at a time. Do not continue into a later
   phase without authorization.
3. Write only within the files, directories, and systems authorized for the
   active phase. Do not install or update tools unless the phase explicitly
   authorizes it.
4. Stop when a required owner decision would materially change architecture,
   security posture, public positioning, cost, or reversibility. Record the
   question instead of silently choosing an answer.

## Data and environment boundaries

- Agents MUST NOT access LuKul source code, databases, production systems,
  origins, secrets, customer records, private identifiers, or private service
  data in this repository or during the MVP.
- Any future LuKul bridge work requires a separate owner-authorized integration
  phase, a sanitized asynchronous interface, a separate security review, and an
  explicit boundary that keeps LuKul independently usable. This rule authorizes
  no current LuKul access.
- Do not copy source code, prose, diagrams, tests, schemas, or branding from a
  comparable implementation. Follow the clean-room provenance policy.
- Do not use mainnet, real funds, production wallets, real customer data, or
  production credentials. Development is restricted to educational localnet or
  explicitly approved devnet work.
- Do not generate, add, or commit keypairs, seed phrases, private keys, wallet
  files, or other secret material.

## Git and change safety

- Do not use destructive Git commands, including hard resets, forced checkouts,
  history rewrites, or forced pushes.
- Do not commit, push, create branches or tags, or modify remote settings unless
  the active phase explicitly authorizes that exact action.
- Preserve unrelated owner changes. Never discard or overwrite them to simplify
  a task.

## Architecture and quality governance

- Do not silently change an accepted architecture decision. Propose or
  supersede an ADR and obtain the required owner approval.
- Treat current normative specifications as the source of architectural truth;
  ADRs preserve decision history and do not replace current specifications.
- Do not weaken tests, acceptance criteria, security controls, privacy
  constraints, or stated requirements to make an implementation pass.
- Later implementation changes MUST include proportionate tests and update
  traceability evidence in the same bounded phase.
- Preserve the distinction between MVP, stretch, future,
  designed-not-implemented, legally unreviewed, security unreviewed, and
  production-blocked work.

## Required phase report

At the end of each phase, report:

- files created, changed, deleted, and staged;
- commands run and material results;
- tests and validation performed, including anything not run;
- architectural or security risks discovered;
- owner decisions and remaining gaps; and
- explicit confirmation of prohibited actions that did not occur when relevant.
