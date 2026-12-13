# Architecture

How `ping` is built. The decisions behind each part are the ADRs linked here (index:
[`decisions/README.md`](decisions/README.md)); what the system does is in [`specs/`](specs/).

## Components

```
browser / Android PWA ──▶ Cloudflare Access (only Joaquin) ──▶ Worker "ping" ──▶ D1 "ping"
Claude (connector)    ──▶ Access Managed OAuth            ──┤   ├─ web/    static PWA (no Worker code runs)
                                                            │   ├─ /api/*  JSON API, re-checks the Access JWT
                                                            │   └─ /mcp    MCP connector, same JWT check
```

| Part | Where it runs | Code | Decisions |
| --- | --- | --- | --- |
| Gate | Cloudflare Access, one self-hosted application per system hostname, one allowed email | — | ADR-0004 |
| JWT re-check | Worker, on every `/api/*` and `/mcp` request; fails closed if configuration is missing | `src/core/access.ts` | ADR-0004 |
| HTTP API | Worker (Hono), JSON, `Cache-Control: no-store` | `src/app.ts`, `src/notes.ts` | ADR-0003, ADR-0005, ADR-0007 |
| MCP connector | Worker, stateless Streamable HTTP at `POST /mcp`, tools over the same data layer as the API | `src/mcp.ts` | ADR-0013 |
| Audit log | Same D1 batch as each write; actor `pwa` or `mcp` | `src/core/audit.ts` | ADR-0006 |
| Database | D1 (SQLite), migrations applied on every deploy | `migrations/` | ADR-0003, ADR-0006 |
| PWA | Static assets served by Cloudflare without running the Worker; plain HTML/CSS/JS, service worker caches the shell, never `/api/*` | `web/` | ADR-0003, ADR-0009 |

## Stack
Cloudflare Workers (Free plan) + D1, TypeScript (strict), Hono, `jose` for JWT verification, the official MCP
TypeScript SDK; PWA in plain HTML/CSS/JS with no build step (ADR-0003). Code, API, database and docs in English;
UI text in Spanish (ADR-0010).

## Repo template
`ping` is the template every system is created from; `src/core/` is copied into each system, not shared as a
package (ADR-0002). Each system has its own repo, Worker, D1 database and Access application.

## Build, test and deploy
- **CI** (GitHub Actions, every push to any branch, no secrets): typecheck and Vitest inside the Workers runtime
  with a real local D1 (ADR-0003); PWA browser tests with Playwright against a test-only Worker that plays Access
  (ADR-0011); gitleaks over the whole history (ADR-0012).
- **Deploy:** Workers Builds deploys `main` on merge (migrations, then the Worker). No Cloudflare token in GitHub;
  `workers_dev` and `preview_urls` off, so the custom domain behind Access is the only entry (ADR-0008).

## Docs
Working method: [`AGENTS.md`](../AGENTS.md) (ADR-0014). Contracts: [`contracts/openapi.yaml`](contracts/openapi.yaml)
(HTTP API and MCP endpoint) and [`contracts/database.odcs.yaml`](contracts/database.odcs.yaml) (D1 schema), each
checked by a contract test (`test/contract-*.test.ts`).
