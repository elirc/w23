# Verification

## What was executed (historical record)

One command, recorded in [evidence/results.json](evidence/results.json):

```
node --experimental-vm-modules --test tests/runtime-ticket-boundary-lab.test.mjs
```

Recorded result: `"passed": true`, `"executedTests": 6`, `"exitCode": 0`, 7.9 s, run on
2026-09-22 in a staging copy of the project (the `cwd` field is a staging directory, not this
clone). The log the JSON names (`crud-b04-astra-runtime.log`) is not committed; only the JSON is.
Nothing was re-run while this documentation was refined.

## What the six cases execute

The real `updateTicketStatus` from `src/services/ticketService.ts`, the real transition table
(`src/lib/search/ticket-status.ts`) and the real error classes (`src/lib/http/errors.ts`). Explicit
adapters replace the database client, schema, permission check, schemas, document builder and five
repositories (`tests/runtime-ticket-boundary-lab.test.mjs:19-33`). The cases are tabulated in 04.

An earlier four-case draft substituted its own lifecycle rule and is not accepted evidence; the
accepted lab uses OPEN -> RESOLVED, which the real table rejects.

## Limits (from results.json, still accurate)

- No production source was changed.
- Native Drizzle/PostgreSQL, HTTP, the real authorization policy, the indexing worker and
  transaction rollback were not executed. The empty update result is simulated, not proof of
  concurrent-mutation safety.

## Not executed for this documentation pass

The four Vitest files (`npm test`), the seed, the app, and every finding in 06. Those findings come
from reading the code.

## How to reproduce

From the repo root on a Node version whose `node:module` exports `stripTypeScriptTypes`, run the
command above; it needs no installed packages.
**Check:** six passing tests. If a case fails on `assert.equal(client, tx)`, a service call has lost
its transaction argument.
