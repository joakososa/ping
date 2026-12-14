# Tests: contracts (`docs/contracts/`)

Contract tests (ADR-0014): the code must comply with the contracts. They are not tied to spec requirements; the
spec tests are in the other files of this folder.

| Contract | File | Test | What it proves |
| --- | --- | --- | --- |
| `openapi.yaml` | `test/contract-api.test.ts` | GET /api/me: 200, 401, 403 and 500 match the contract | Each answer of `/api/me` has a documented status, the `no-store` header and a body that matches its schema |
| `openapi.yaml` | `test/contract-api.test.ts` | GET /api/notes: 200, 401, 403 and 500 match the contract | Same for the notes listing |
| `openapi.yaml` | `test/contract-api.test.ts` | POST /api/notes: 201, 200, 400, 409, 401, 403 and 500 match the contract | Same for creating: new, repeated, conflicting, invalid and refused |
| `openapi.yaml` | `test/contract-api.test.ts` | PATCH /api/notes/{id}: 200, 400, 404, 409, 401, 403 and 500 match the contract | Same for updating: current, stale and missing version, unknown note, refused |
| `openapi.yaml` | `test/contract-api.test.ts` | an unknown /api route: 404 and 401 match the contract | Unknown routes answer as documented |
| `openapi.yaml` | `test/contract-api.test.ts` | /mcp: POST 200, 401, 403, 500 and GET/DELETE 405 match the contract | The connector's HTTP answers match the contract |
| `openapi.yaml` | `test/contract-api.test.ts` | every documented answer is exercised by a scenario above | The contract documents nothing that the tests do not check |
| `database.odcs.yaml` | `test/contract-db.test.ts` | the contract is valid ODCS v3.2.0 | The file validates against the official ODCS JSON Schema (`test/schemas/`) |
| `database.odcs.yaml` | `test/contract-db.test.ts` | the migrations create exactly the tables of the contract | No table is missing from either side |
| `database.odcs.yaml` | `test/contract-db.test.ts` | `<table>`: columns, types, required, primary key and defaults match the contract | For each table, the real columns equal the contract's, in order, with the same type, nullability, key and default |
| `database.odcs.yaml` | `test/contract-db.test.ts` | `<table>`: indexes match the contract | The created indexes and their columns equal the contract's |
| `database.odcs.yaml` | `test/contract-db.test.ts` | audit_log.actor accepts only the contract's values | The CHECK constraint allows exactly the contract's `enum` |

Checked by hand once (2026-12-13), to see that the tests fail for the right reason: adding a required field to
`Note`, documenting a status nobody returns, changing the default of `notes.version` and swapping the columns of
an index each made the matching test fail.
