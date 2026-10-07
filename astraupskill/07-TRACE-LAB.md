# Trace lab

## Lab 1 — the lab's cases

| Case | permission | transaction | find | update | sync | touch | job | audit | result |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| permission refused | throws | — | — | — | — | — | — | — | injected error |
| tenant mismatch | ok | yes | null | — | — | — | — | — | 404 |
| OPEN -> RESOLVED | ok | yes | row | — | — | — | — | — | 409 |
| empty update | ok | yes | row | null | — | — | — | — | 404 |
| sync failure | ok | yes | row | row | throws | — | — | — | injected error |
| audit failure | ok | yes | row | row | ok | ok | ok | throws | injected error |
| success | ok | yes | row | row | ok | ok | ok | ok | the `updated` object |

Sources: `tests/runtime-ticket-boundary-lab.test.mjs:36-56`. Sync and audit failures preserve
identity but stop at different points inside the intended commit unit; against Postgres both would
roll back everything the transaction wrote. The lab cannot show that.

## Lab 2 — argument worksheet (success case)

| Call | Line in `ticketService.ts` | tenant | entity | actor | client |
| --- | --- | --- | --- | --- | --- |
| findTicketById | 114 | context tenant | ticketId | — | tx |
| updateTicketStatusRecord | 128 | context tenant | ticketId | — | tx |
| enqueueSearchSyncEvent | 136-146 | updated.tenantId | updated.id | — | tx |
| touchTenantSourceChange | 148 | updated.tenantId | — | — | tx |
| ensureQueuedIncrementalJob | 149 | updated.tenantId | — | session user | tx |
| createAuditLog | 151-164 | updated.tenantId | updated.id | session user | tx |

## Lab 3 — from status change to search hit

| Step | File:line | What to record |
| --- | --- | --- |
| outbox row | `src/repositories/searchSyncEventRepository.ts:22-25` | event id, `processedAt` null |
| job | `src/repositories/indexingJobRepository.ts:26-59` | reused or new INCREMENTAL job |
| run | `src/services/indexingJobRunner.ts:32-65` | job marked RUNNING then COMPLETED/FAILED |
| batch | `indexingJobRunner.ts:69` | events after `lastProcessedEventId`, max 200 |
| upsert | `src/repositories/searchDocumentRepository.ts:26-52` | conflict on tenant, type, entity, generation |
| ack | `indexingJobRunner.ts:92-95` | events processed, cursor moved |
| search | `src/services/searchService.ts:18-47` | `pendingEventCount` back to 0, `isStale` false |

**Check:** mark which steps run inside a database transaction (none of the incremental steps —
`runIncrementalJob` uses the default `db` throughout) and say what a crash between the upsert and
the ack causes (the same events are re-upserted next run; harmless because the upsert is idempotent
per generation, unless the batch has duplicate entities — 06, finding 2).

## Lab 4 — rebuild cutover

| Step | File:line | State |
| --- | --- | --- |
| request | `src/services/indexingService.ts:23-33` | `rebuildingGeneration = active + 1`, else 409 if one is in flight |
| job | `indexingService.ts:35-44` | REBUILD job with `generation` |
| snapshot | `src/services/indexingJobRunner.ts:105-123` | documents written to the new generation |
| flip | `indexingJobRunner.ts:125-129` | one transaction: active = new, rebuilding = null, old generation deleted |

**Check:** explain why search never sees a half-built index (it filters on `activeGeneration`,
`searchDocumentRepository.ts:77`, which changes only at the flip) and what it can miss (06, finding 7).
