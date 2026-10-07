# Practice

Answers in 06. Keep `src/services/ticketService.ts`, `src/lib/search/ticket-status.ts` and
`tests/runtime-ticket-boundary-lab.test.mjs` open.

## Level 1 — classify with the real table

**Goal:** use the source table, not intuition.
Classify: OPEN -> CLOSED, OPEN -> RESOLVED, CLOSED -> IN_PROGRESS, RESOLVED -> IN_PROGRESS,
IN_PROGRESS -> IN_PROGRESS.
**Check:** five answers, each citing the row of `ticket-status.ts:10-13` that decides it.

## Level 2 — predict ledgers

**Goal:** know where each case stops.
Predict the call ledger for: cross-tenant ticket, illegal transition, empty update, sync failure,
audit failure, VIEWER caller (real policy).
**Check:** compare with the lab's assertions at lines 37, 40, 43, 53-54; for the VIEWER, reason from
`src/lib/permissions/roles.ts:28` and `:48-52` (the lab stubs permission, so this one is on paper).

## Level 3 — annotate values

**Goal:** separate request-context values from row values.
On the success path, annotate each collaborator call with ticket id, tenant id, actor id and the
transaction object, and mark which come from `context.session` and which from the `updated` row.
**Check:** the outbox, lag marker, job and audit use `updated.tenantId` (lines 138, 148, 149, 153);
the job and audit actor is `context.session.userId` (149, 154).

## Level 4 — the concurrency gap

**Goal:** show that a legal pair can compose into an illegal transition.
Two agents change the same OPEN ticket at the same time, to IN_PROGRESS and to CLOSED.
**Check:** a timeline in which both pass line 120 and the row ends IN_PROGRESS after having been
CLOSED; then write the one-line `WHERE` change that prevents it (02, section 5).

## Level 5 — rollback test design

**Goal:** design what the lab cannot do.
Plan a Postgres-backed test in which `enqueueSearchSyncEvent` fails after the ticket update.
**Check:** your plan seeds two tenants and a ticket, injects the failure, then queries `tickets`,
`search_sync_events`, `tenant_search_states`, `indexing_jobs` and `audit_logs` to show nothing
changed — and states which of those claims the VM lab supports (none).

## Level 6 — review the indexer

**Goal:** apply the same scrutiny to code the lab does not cover.
Read `src/services/indexingJobRunner.ts:67-96` and `src/repositories/searchDocumentRepository.ts:26-52`.
A ticket changes status twice before the incremental job runs.
**Check:** say what the single `INSERT ... ON CONFLICT DO UPDATE` receives, what PostgreSQL does
with it, and what happens to the job and to every later run.

## Level 7 — authentication

**Goal:** separate "membership verified" from "caller authenticated".
Read `src/lib/auth/session.ts:13-35` and `src/lib/http/client.ts:7-10`.
**Check:** describe a request that acts as the seeded OWNER without knowing any password, and name
the line that would have to change for real authentication.

Grade two points each for policy accuracy, scope arguments, success order, failure stopping point,
and evidence limits.
