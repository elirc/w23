# Codebase map

## 1. Ticket status change, hop by hop

| # | Hop | File:line | What happens |
| --- | --- | --- | --- |
| 1 | UI | `src/app/tickets/page.tsx:90-104` | A status `<select>` calls `updateStatus.mutate(...)`. |
| 2 | Hook | `src/hooks/useTickets.ts:44` | `useUpdateTicketStatus()` sends `PATCH /api/tickets/{id}/status` through `apiFetch`, which adds the demo identity headers (`src/lib/http/client.ts:7-19`). |
| 3 | Wrapper | `src/lib/http/with-route-context.ts:11-22` | Builds the request context first, then runs the handler; any throw becomes `handleRouteError` (`src/lib/http/responses.ts:16-56`). |
| 4 | Session | `src/lib/auth/session.ts:17-35` | Reads `x-demo-user-id` and `x-demo-tenant-id`; 401 if either is missing or the pair has no membership row (`src/repositories/membershipRepository.ts:12-31`). |
| 5 | Handler | `src/app/api/tickets/[ticketId]/status/route.ts:18-24` | Awaits `params`, parses `{ nextStatus }` with a `.strict()` schema (`src/lib/validation/ticketSchemas.ts:17-21`). |
| 6 | Permission | `src/services/ticketService.ts:111` | `ticket:update` needs AGENT or higher (`src/lib/permissions/roles.ts:28`); PLATFORM_ADMIN bypasses (lines 42-44). |
| 7 | Transaction | `ticketService.ts:113` | `db.transaction(async (tx) => ...)`. |
| 8 | Scoped read | `ticketService.ts:114-118` -> `src/repositories/ticketRepository.ts:28-42` | `WHERE id = ? AND tenant_id = ?`; another tenant's ticket returns `null` -> 404. |
| 9 | Transition | `ticketService.ts:120-125` -> `src/lib/search/ticket-status.ts:9-19` | Not in the allowed list -> 409 `ConflictError` with `{ currentStatus, nextStatus }`. |
| 10 | Update | `ticketService.ts:128-132` -> `ticketRepository.ts:80-103` | `UPDATE ... SET status, updated_at WHERE id AND tenant_id RETURNING *`; empty -> 404 "Ticket not found after update." |
| 11 | Document | `ticketService.ts:134` -> `src/lib/search/document-builder.ts:20-42` | `sourceVersion` = `updatedAt.getTime()` of the updated row. |
| 12 | Outbox | `ticketService.ts:136-146` | `search_sync_events` UPSERT row with the document as payload. |
| 13 | Lag marker | `ticketService.ts:148` | `tenant_search_states.last_source_change_at = now()`. |
| 14 | Job | `ticketService.ts:149` -> `src/repositories/indexingJobRepository.ts:26-59` | Reuse a QUEUED/RUNNING INCREMENTAL job for the tenant or insert one. |
| 15 | Audit | `ticketService.ts:151-164` | `ticket.status_updated` with previous and next status. |
| 16 | Response | route line 23 | `{ ok: true, data: updated }`. |

Every collaborator from step 8 to 15 receives `tx` as its last argument; every repository function
defaults that argument to the shared `db` (`ticketRepository.ts:28`, `executor: DbExecutor = db`),
so forgetting it would compile and silently run outside the transaction.

## 2. The transition table

`src/lib/search/ticket-status.ts:9-14`:

| From | Allowed to |
| --- | --- |
| OPEN | IN_PROGRESS, CLOSED |
| IN_PROGRESS | RESOLVED, OPEN |
| RESOLVED | CLOSED, IN_PROGRESS |
| CLOSED | (none) |

A same-status request (OPEN -> OPEN) is not in any list, so it is a 409, not a no-op.

## 3. The indexing pipeline the outbox feeds

- `POST /api/indexing-jobs/run-pending` (OWNER only, `roles.ts:34`) calls `runPendingIndexingJobs`
  (`src/services/indexingJobRunner.ts:32-65`), which lists up to `limit` QUEUED jobs (default 5,
  max 20, `src/lib/validation/indexingSchemas.ts:16-19`) and runs each.
- **Incremental** (`indexingJobRunner.ts:67-96`): read the tenant's cursor, fetch up to 200
  unprocessed events, turn each payload into a document for the active generation, upsert, mark the
  events processed, move the cursor.
- **Rebuild** (`indexingJobRunner.ts:98-130`): requested by ADMIN+ (`src/services/indexingService.ts:20-63`),
  which reserves `activeGeneration + 1`; the runner writes a full snapshot into that generation, then
  in one transaction flips `activeGeneration` and deletes the old generation's documents.
- **Search** (`src/services/searchService.ts:18-47`): full-text query over the active generation
  only (`src/repositories/searchDocumentRepository.ts:54-120`), returned with an `indexState` block
  (`isStale` when events are pending or the last source change is newer than the last index run).

## Exercise

**Goal:** confirm that tenant scope is enforced twice on the status path.
**Check:** quote the two `eq(tickets.tenantId, tenantId)` predicates — one in `findTicketById`
(`ticketRepository.ts:36`) and one in `updateTicketStatusRecord` (line 97) — and say which value
feeds them (`context.session.tenantId`, from the verified membership row).
