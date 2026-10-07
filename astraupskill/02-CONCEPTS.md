# Concepts

## 1. Tenant scope is part of identity

A ticket id alone does not identify a ticket the caller may touch. `findTicketById(ticketId,
tenantId, tx)` (`src/repositories/ticketRepository.ts:28-42`) makes `(id, tenant_id)` the identity,
so another tenant's ticket is indistinguishable from a missing one (404). The update repeats the
predicate (line 97), so even a service that skipped the read could not mutate another tenant's row.

Where does `tenantId` come from? From the membership row loaded in
`src/lib/auth/session.ts:27`, not from the raw header directly. But note what that check proves: that
the user id and tenant id in the headers form a real membership. It does **not** prove the caller is
that user. See 06, finding 1.

## 2. Four separate contracts

The status path enforces four things in a fixed order, each with its own error:

| Contract | Where | Error |
| --- | --- | --- |
| Authorization (role) | `src/services/ticketService.ts:111` | 403 `FORBIDDEN` |
| Row scope (tenant) | `ticketService.ts:114-118` | 404 `NOT_FOUND` |
| Workflow legality | `ticketService.ts:120-125` | 409 `CONFLICT` |
| Write result | `ticketService.ts:130-132` | 404 `NOT_FOUND` |

`handleRouteError` (`src/lib/http/responses.ts:16-56`) maps them by `statusCode` from the shared
`AppError` base (`src/lib/http/errors.ts:7-16`).

## 3. Outbox, not index

Enqueueing a `search_sync_events` row (`ticketService.ts:136-146`) records work for another
process; it does not update `search_documents`. A successful status change therefore means the
source row and the outbox row committed together — search will show the change only after the
incremental job runs. `searchService.ts:36-45` is honest about that: it returns `pendingEventCount`
and `isStale` with every result set.

The transactional outbox is the point of the design: because the event insert uses the same `tx`
as the ticket update, a rolled-back update cannot leave a dangling event, and a committed update
cannot lose its event.

## 4. What a transaction handle proves in a test

In the lab, `db.transaction` is `async fn => { calls.push('transaction'); return fn(tx); }`
(`tests/runtime-ticket-boundary-lab.test.mjs:20`). That cannot roll back, lock, or isolate. What it
*can* prove is wiring: every stub asserts `client === tx` (lines 12, 15, 18), so a future edit that
drops `tx` from one call and falls back to the repository's default `db` fails the lab.

## 5. Check-then-write

The read at line 114 and the update at line 128 are separate statements under the default
isolation level. Two agents changing the same OPEN ticket at once — one to IN_PROGRESS, one to
CLOSED — both pass the check (both are legal from OPEN). If CLOSED commits first and IN_PROGRESS
second, the row has effectively gone CLOSED -> IN_PROGRESS, which the table forbids, and the second
audit row records `previousStatus: "OPEN"` (line 159), which is no longer true. Adding
`eq(tickets.status, existing.status)` to the update's `WHERE` (and treating an empty result as 409)
closes the gap; today an empty result is reported as 404.

## 6. Version from the updated row

The outbox payload's `sourceVersion` is `updated.updatedAt.getTime()`
(`src/lib/search/document-builder.ts:40`), taken from the row the update returned, not from the
pre-read. That is what lets a consumer order events for one entity. The incremental runner does not
currently compare versions; it relies on event id order instead (`src/repositories/searchSyncEventRepository.ts:44`).

## Exercise

**Goal:** separate "source committed" from "searchable".
**Check:** after a successful status change, name the three rows the transaction wrote besides the
ticket (outbox event, tenant state, audit log — plus a job row if none was queued), and the endpoint
an OWNER must call before `/api/search` reflects the change (`POST /api/indexing-jobs/run-pending`).
