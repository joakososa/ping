# Plan

Build order and status. Updated by Claude in every PR.

| # | PR | Status | Depends on |
| --- | --- | --- | --- |
| 1 | `docs/fundamentos`: working rules, ADRs 0001–0010, specs, API contract, DB schema | Done (2026-11-26) |  |
| 2 | `feat/acceso`: tooling + CI + Access gate spec (`ACC-*`) + `/api/me` | Done (2026-11-26, through #6) |  |
| 3 | `feat/notas`: migration, audit log, notes API and audit spec (`NOTE-*`, `AUD-*`) | Done (2026-11-26, #6) |  |
| 4 | `feat/pwa`: installable PWA, PWA spec (`PWA-*`) | Done (2026-11-26, through #6) |  |
| 5 | `feat/browser-tests`: Playwright tests for the PWA spec in CI (ADR-0011) | Done (2026-11-26) |  |
| 5b | Secret scan with gitleaks in CI (ADR-0012) | Done (2026-11-29, #9) |  |
| 5c | README: setup order and non-production deploy command | Done (2026-11-29, #10) |  |
| 6 | Setup in Cloudflare (Joaquin, steps in README) + first deploy + checklist | Done (2026-11-29); PWA-08 (session expiry) still to see | The 1-month Access session expiring (~2026-12-29), for PWA-08 |
| 7a | MCP connector: ADR-0013 + spec (`MCP-*`) | Done (2026-11-29, #11) |  |
| 7b | MCP connector: tests + code | Done (2026-11-29, #12); works from claude.ai web, Android and Claude Code |  |
| 7c | Stop tracking `test-results/.last-run.json` | Done (2026-11-29, #13) |  |
| 8 | Mark repo as GitHub template | Done (2026-11-30, by Joaquin in the repo settings) |  |
| 9 | README: plan rows done, Workers Builds options, creating a system from the template | Done (2026-12-09, #14–#16) |  |
| 10a | SDD template (ADR-0014): `AGENTS.md`, this plan, `docs/architecture.md`, ADR renames and index | Done (2026-12-13, #17) |  |
| 10b | Contracts: OpenAPI for the API and ODCS for the database, with contract tests (replace `docs/api.md` and `docs/db-schema.md`) | Done (2026-12-14, #18) |  |
| 10c | Specs rewritten as functional requirements; implementation details moved to ADRs and contracts (ADR-0015) | Done (2026-12-14, #19) |  |

**Parallel work:** no open rows; only the PWA-08 check (session expiry shows "Entrar de nuevo") in row 6 is
pending, and it waits on the date, not on other work. New rows fill `Depends on` (`—` when nothing) and update
this note.
