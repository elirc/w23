# Solutions and review

## Level 1

OPEN -> CLOSED allowed (line 10). OPEN -> RESOLVED refused (line 10). CLOSED -> IN_PROGRESS refused
(line 13, empty list). RESOLVED -> IN_PROGRESS allowed (line 12). IN_PROGRESS -> IN_PROGRESS refused
(line 11 lists RESOLVED and OPEN only) — a same-status request is a 409, not a no-op.

## Level 2

Cross-tenant: permission, transaction, find -> 404. Illegal: permission, transaction, find -> 409.
Empty update: + update -> 404. Sync failure: permission, transaction, find, update, sync -> the
injected error. Audit failure: ... sync, touch, job, audit -> the injected error. VIEWER with the
real policy: `ticket:update` needs AGENT (`roles.ts:28`); VIEWER is index 0 in `roleOrder`
(line 22), so `requirePermission` throws `ForbiddenError` before `db.transaction` — ledger
`permission` only, 403.

## Level 3

Request context: `context.session.tenantId` feeds find and update (114, 128); `context.session.userId`
is the job requester and audit actor (149, 154). Row values: `updated.tenantId`, `updated.id`,
`updated.status` feed the outbox, lag marker and audit. Every call gets the same `tx`.

## Level 4

A reads OPEN, B reads OPEN; both pass. B commits CLOSED; A commits IN_PROGRESS. The ticket is now
IN_PROGRESS after having been CLOSED, and A's audit says `previousStatus: OPEN`. Fix: add
`eq(tickets.status, existing.status)` to the update's `WHERE` in `ticketRepository.ts:93-99` and map
an empty result to 409.

## Level 5

A good plan uses a disposable database, seeds tenants A and B with a ticket in A, wraps
`enqueueSearchSyncEvent` to throw, calls `updateTicketStatus`, and asserts the ticket status,
event count, tenant state, job count and audit count are unchanged. The VM lab supports none of
these persistence claims.

## Level 6

Both events carry the same `(tenantId, "TICKET", entityId)` and get the same `generation`
(`indexingJobRunner.ts:75-88`), so the single multi-row insert proposes two rows for one conflict
key. PostgreSQL rejects such a statement ("ON CONFLICT DO UPDATE command cannot affect row a second
time"). The job is marked FAILED (`indexingJobRunner.ts:55-57`); the events are not marked processed,
so the next incremental job fetches the same batch and fails again. Fix: keep only the last event
per entity before upserting.

## Level 7

Send `x-demo-user-id: 11111111-1111-1111-1111-111111111111` and
`x-demo-tenant-id: aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa` — the IDs the browser client sends by
default (`src/lib/http/client.ts:8-9`) and the seed makes OWNER (`src/db/seed.ts:19-20`, `:39`).
`resolveSessionFromRequest` takes the user id straight from the header (`session.ts:18`); real auth
needs a server-verified credential (signed cookie, session row, or token) in its place.

## Senior-review findings

Found by reading; none executed.

1. **Header-trusted identity.** `src/lib/auth/session.ts:13-34` — the membership join stops forged
   *tenant* claims, but anyone can claim any *user* id. Acceptable only as a labelled demo.
2. **Incremental batch poisons itself** when one entity has two pending events (Level 6).
   `src/services/indexingJobRunner.ts:75-91`, `src/repositories/searchDocumentRepository.ts:32-51`.
3. **Payload dates come back as strings.** The outbox payload is stored as `jsonb`
   (`src/db/schema.ts:165`), so `sortUpdatedAt` (a `Date` when enqueued) is an ISO string when
   `runIncrementalJob` spreads it into an upsert for a `timestamp` column (`indexingJobRunner.ts:75-91`).
   Drizzle's date-mode timestamp column expects a `Date`; verify against a real database whether this
   upsert succeeds, and convert explicitly (`new Date(payload.sortUpdatedAt)`) either way.
4. **Job claiming is not atomic.** `listQueuedIndexingJobs` then `markIndexingJobRunning`
   (`indexingJobRunner.ts:35-40`; repository `:61-81`) has no `WHERE status = 'QUEUED'` on the update,
   so two concurrent runners execute the same job. The comment at `indexingJobRunner.ts:38` claims
   otherwise. Use `UPDATE ... WHERE status='QUEUED' RETURNING` or `FOR UPDATE SKIP LOCKED`.
5. **OWNER runs every tenant's jobs.** `listQueuedIndexingJobs` has no tenant filter
   (`src/repositories/indexingJobRepository.ts:61-68`), so `POST /api/indexing-jobs/run-pending` by
   an OWNER of tenant A processes tenant B's queue.
6. **Coalescing can strand events.** `ensureQueuedIncrementalJob` reuses a RUNNING job
   (`indexingJobRepository.ts:41`). An event enqueued after that job read its batch gets no new job
   and stays pending until a later mutation queues one.
7. **Rebuild window loses changes.** During a rebuild, incremental jobs write only to the active
   generation (`indexingJobRunner.ts:86`), and the rebuild snapshot is read before the flip
   (`:105-123`). A change made after the snapshot read lands in the old generation, which the flip
   deletes (`:125-129`); its event is already marked processed.
8. **Check-then-write on status** (Level 4).
9. **Search writes on read.** `getTenantSearchState` always runs `INSERT ... ON CONFLICT DO NOTHING`
   first (`src/repositories/tenantSearchStateRepository.ts:22-35`), so every search performs a write.

## Review rubric

Approving unchanged production code plus a runnable lab is a valid outcome when the lab: loads the
real service, real policy and real error classes; asserts tenant and actor arguments and shared
`tx`; checks success order and negative side effects; preserves error identity; and states plainly
that no database behaviour was tested. Require `statusCode` from the real error class, not a fake
property on a stub.
