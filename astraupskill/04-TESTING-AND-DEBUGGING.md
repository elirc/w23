# Testing and debugging

## The runtime lab

`tests/runtime-ticket-boundary-lab.test.mjs` loads `src/services/ticketService.ts` through
`tests/helpers/load-typescript.mjs`. Stubbed specifiers (lines 19-33): `@/db/client`,
`@/db/schema`, `@/lib/permissions/roles`, `@/lib/search/document-builder`,
`@/lib/validation/ticketSchemas`, and the five repositories. Real modules: the service,
`@/lib/search/ticket-status`, and `@/lib/http/errors`.

The fixture (lines 7-35) builds a ledger:

- `findTicketById` returns the ticket only when its tenant equals the requested tenant (line 13),
  modelling the SQL predicate without SQL.
- Every side-effect stub goes through `effect(name, client)` (line 18), which asserts `client === tx`,
  records the name, and throws `options.failure` when `options.failAt === name`.
- The permission stub asserts it received the exact context object and `'ticket:update'` (line 21).
- Side-effect stubs assert tenant `tenant-a`, entity `t1`, actor `user-1`, `sourceVersion` 2,
  `["TICKET"]` job types, and audit `previousStatus`/`nextStatus` (lines 25-32).

| Case | Lines | Expected ledger | Outcome |
| --- | --- | --- | --- |
| foreign tenant | 36-38 | permission, transaction, find | 404 (`statusCode` from the real `NotFoundError`) |
| OPEN -> RESOLVED | 39-41 | permission, transaction, find | 409 |
| empty update | 42-44 | permission, transaction, find, update | 404 |
| success | 45-47 | permission, transaction, find, update, sync, touch, job, audit | returns the repository's `updated` object |
| permission refused | 48-50 | permission | the stub's own error, by identity |
| sync / audit failure | 51-56 | stops at sync, or runs through audit | the injected error, by identity |

The permission stub is not `requirePermission`; it throws whatever the case supplies. The real
role matrix (`src/lib/permissions/roles.ts:24-35`) is exercised only by a Vitest file below.

## The Vitest files

`npm test` runs `vitest run` (`package.json:10`):

- `tests/ticket-service.auth.test.ts:42-66` — VIEWER calling `createTicket` gets 403 `FORBIDDEN`
  and `db.transaction` is never called. This one runs the real `requirePermission`.
- `tests/ticket-status.transition.test.ts:46-66` — CLOSED -> OPEN is 409 and
  `updateTicketStatusRecord` is not called.
- `tests/ticket-schema.validation.test.ts:6-15` — a 17-character description fails the 20-character
  minimum (`src/lib/validation/ticketSchemas.ts:12`).
- `tests/search-service.tenant-isolation.test.ts:25-63` — `searchDocuments` passes the session's
  tenant and the state's `activeGeneration` to the repository.

The files that use `vi.mock` with shared mocks reference top-level `const` values inside the factory
(e.g. `tests/ticket-status.transition.test.ts:5-13`). Vitest hoists `vi.mock` calls; its documented
pattern for sharing variables with a factory is `vi.hoisted`. These files were not run for this
documentation pass, so whether they pass as written is unverified.

## Blind spots

- Nothing tests `indexingJobRunner.ts` — not the incremental batch, the rebuild flip, or job
  claiming. The most serious findings in 06 live there.
- Nothing tests `src/lib/auth/session.ts` or `with-route-context.ts`.
- Nothing runs against Postgres, so the tenant predicates, the upsert conflict target and the
  full-text query are reviewed, not tested.

## Debugging with the ledger

| First deviation from the success ledger | Likely cause |
| --- | --- |
| `transaction` appears after a permission refusal | permission check moved inside the transaction |
| `update` appears for a foreign tenant | tenant argument no longer passed to `findTicketById` |
| `sync` appears after an empty update | the `if (!updated)` guard was removed |
| an `assert.equal(client, tx)` fails | a call lost its `tx` and fell back to the default `db` |
| audit `previousStatus` mismatch | metadata built from the wrong object |

## Exercise

**Goal:** predict a ledger before running it.
**Check:** for `options = { status: 'CLOSED' }` with the default `nextStatus` IN_PROGRESS, write the
expected ledger and status code (permission, transaction, find; 409 — CLOSED allows nothing).
