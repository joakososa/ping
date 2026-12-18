# AGENTS.md — ping

ping: the stage-1 proof system and **template repo** for Joaquin's personal systems (Libreta, Ingest-Content,
Finanzas…): a Cloudflare Worker with a D1 database, a private API behind Cloudflare Access, an installable PWA, an
audit log, and an MCP connector for Claude. Throwaway data only.

## Roles

- `Joaquin`: the human who owns the project. Brings the requirements and constraints, and agrees on specs,
  architecture and ADRs with `Claude` in the chat.
- `Claude`: the coding agent working in this repo. Owns the tests and the code, writes the spec → test trace and
  keeps `docs/PLAN.md` up to date.
- `Reviewer`: whoever reviews and merges PRs. By default it is `Joaquin`; it can be delegated (e.g. to another
  agent for some kinds of PR).

## 1. How we work (non-negotiable)

**Docs (SDD)**
`docs/` is the source of truth. Each file is created only when it is first needed.
- `docs/specs/`: what the system does, as numbered requirements with the format `<PREFIX>-NN` (e.g. `NOTE-07`: an
  update based on an old version is refused and the current version is shown). One file, or several with an index.
  Each spec file has its own prefix, and numbers are never reused. **Specs are functional only:** they say what the
  system does, never how it is built. Implementation details and the decisions behind them go in ADRs (and
  interfaces in contracts); a spec may link them.
- `docs/architecture.md`: how the system is built, including the stack.
- `docs/contracts/`: interface contracts of modules or components: the HTTP API as OpenAPI, the database as ODCS
  (schema and its rules, no SLAs). The code must comply with them, and contract tests check that it does.
- `docs/PLAN.md`: the build order and the current status. For every row not yet done, a `Depends on` column says
  what it cannot start without (`—` when nothing), and a "Parallel work" note under the table names which open
  rows can run at the same time and what they must not share (files, a contract, Joaquin's PC, a step only he
  can do). Defining it is required; working in parallel is not.
- `docs/tests/`: the spec → test trace, one file per spec file. The PR's "Tests / verificación" table is taken
  from here.
- `docs/decisions/ADR-NNNN-<title>.md`: every important decision is an ADR written by `Claude` from what was agreed
  in the chat. Once approved, an ADR is never deleted or edited; only its status changes (e.g. "Superseded by
  ADR-NNNN-<title>.md"). The index is `docs/decisions/README.md`, one line per ADR saying what it decides.

How to install, run, test and lint the project goes in `README.md`, not here.

**Ownership and approval**
- Specs, architecture, contracts and ADRs are agreed in the chat **before** their files are written. `Claude` never
  creates or changes them without an explicit OK from `Joaquin`.
- `Claude` owns the tests and the code. It writes `docs/tests/` and updates `docs/PLAN.md` without prior
  approval; both are reviewed in the PR.

**Requirements**
`Joaquin` brings raw requirements and constraints. `Claude` refines them into numbered requirements and proposes
them in the chat, with their IDs, before creating or changing any spec file.

**Specs → tests → code**
1. Behavior, design and architecture are agreed in the chat, including the refined requirements and their IDs.
2. `Claude` writes the agreed changes to `docs/specs/`, `docs/architecture.md`, `docs/contracts/` and the ADRs,
   exactly as agreed.
3. `Claude` writes the **tests first**, one or more per requirement, with the requirement ID in the test name.
   They must fail for the right reason.
4. Then the code, until the tests pass.
5. `Claude` records the tests in `docs/tests/<spec_file>.md`: for each requirement, the tests that cover it (file,
   test name, what it proves). It also updates the status in `docs/PLAN.md`.

Commits in a PR follow that order (tests commit, then implementation commit) when practical.

**Verification**
- Automated verification is always the first choice: most of `Claude`'s work is verified in CI. Go beyond
  example-based tests when it helps (property-based, golden/snapshot, mutation, contract testing, etc.).
- Example-based tests are written as **Given-When-Then**, not Arrange-Act-Assert (tests written before ADR-0014
  are not rewritten for this).
- **Contract testing:** when a module or component has a contract in `docs/contracts/`, tests check that the code
  complies with it.
- Manual verification is allowed only when a requirement cannot reasonably be automated. In that case, record in
  `docs/tests/` how it is checked (steps and expected result) and why it is not automated.
- For requirements without a traditional test, the PR can include other evidence that the requirement is met
  (command output, logs, screenshots, generated files).

**Other rules**
- **Never push to `main`. Never.** Every change goes on a branch and reaches `main` only through a PR that
  `Reviewer` reviews and merges. Merging to `main` deploys (Workers Builds, ADR-0008).
- **Small, reviewable PRs:** one concern per PR. Split anything that cannot be reviewed in one sitting. A spec or
  docs update can go in its own PR without its implementation, as long as `docs/PLAN.md` shows the right status.
  Stacked PRs are fine: each PR says which one it builds on.
- **Green before the PR:** CI runs on every push to any branch. `Claude` pushes the branch, waits until CI is
  green, and only then opens the PR. No draft PRs.
- **Languages:** talk to `Joaquin` in Spanish (rioplatense). Docs, code, comments and commit messages are in
  English. PR descriptions are in Spanish. Only the UI text is in Spanish (ADR-0010).
- **Citing a requirement or an ADR:** the first time an ID appears in a text (PR, commit, doc, message), add its
  short description, e.g. "`NOTE-07` (an update based on an old version is refused)" or "ADR-0005 (Optimistic
  concurrency with an integer `version`)". Later mentions: the ID alone.
- The PR's "Tests / verificación" table comes from `docs/tests/`.
- **PR description** (in Spanish):
```
## Qué agrega
<the functionality, in a few lines; link the spec / ADRs it implements>

## Tests / verificación
| Archivo | Test | Qué prueba |
| --- | --- | --- |
| test/x.test.ts | NOTE-07 refuses a stale version… | <what it proves, in plain words> |

## Evidencia (opcional)
<for requirements without an automated test: what is shown and which requirement it covers>

## En qué enfocarse
<where review attention matters most: risky logic, security, decisions taken while coding>

## Fuera de alcance
<what is deliberately left for the next PR>
```

## 2. Repo-specific rules

- **Template:** systems are created from this repo (ADR-0002); README "Creating a new system from this template".
  Keep `src/core/` generic: it is copied into every system.
- **No delete endpoints or tools** (soft delete only, ADR-0006). **No tool that runs free-form SQL.**
- `workers_dev` and `preview_urls` stay `false` (ADR-0008). After changing `wrangler.jsonc`: `npm run types`.
- **Never put secrets or personal data in this repo** (it is public). Emails and AUD tags are Worker secrets.
- **Repo visibility** (decided 2026-11-26, extended 2026-12-09): `ping`, `libreta` and `ingest-content` are
  public; `mesa`, `finanzas` and `respaldos` are private. Test data is always invented, never copied from real
  data. Public repos have GitHub secret scanning and push protection on. Every repo, public or private, runs the
  gitleaks history scan in CI (ADR-0012). **Before making a private repo public, review its whole git history**
  for secrets and personal data: anything ever committed stays in the history, and a public → private switch does
  not undo copies already made.
- Cross-system plan and context: Joaquin's context repo `migrations-docs` (`AGENTS.md`, `docs/plan/`).
