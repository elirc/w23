# Orientation

w23 is a multi-tenant ticket and directory-user app with a Postgres-backed search index
(`package.json:2`, name `tenant-search-indexer`). It uses Next.js 16 (`package.json:24`), Drizzle
over postgres-js (`src/db/client.ts:8-21`), Zod, and React Query. Source tables (`tickets`,
`directory_users`) are written by services; a denormalized `search_documents` read model is kept up
to date through an outbox table (`search_sync_events`), coalesced indexing jobs, and per-tenant
generations for safe rebuilds (`src/db/schema.ts:124-210`).

## What this lesson is

The review behind this pack examined `updateTicketStatus`
(`src/services/ticketService.ts:106-168`) and found that its main path already has what a reviewer
wants: a permission check before the transaction, a tenant-scoped lookup and update, a transition
check before the write, a guard on an empty update result, and all side effects on the same
transaction handle. **No production code was changed.** The improvement is a dependency-free
fault-injection lab, `tests/runtime-ticket-boundary-lab.test.mjs`, that executes the real service,
the real transition table (`src/lib/search/ticket-status.ts`) and the real error classes
(`src/lib/http/errors.ts`) with explicit doubles for everything else.

One lesson came from the lab's own review: the first draft used a hand-written lifecycle rule that
called OPEN -> CLOSED illegal. The real table allows it (`ticket-status.ts:10`) and refuses
OPEN -> RESOLVED. The accepted lab imports the real table. A wrong double produces a green test that
teaches the wrong rule.

## Reading order

1. [01-CODEBASE-MAP](01-CODEBASE-MAP.md) — the status-change path and the indexing pipeline, with lines.
2. [02-CONCEPTS](02-CONCEPTS.md) — tenant scope as identity, outbox vs index, transaction handles.
3. [03-WORKED-CHANGE](03-WORKED-CHANGE.md) — why the decision was "add a lab, change nothing".
4. [04-TESTING-AND-DEBUGGING](04-TESTING-AND-DEBUGGING.md) — the six lab cases and the four Vitest files.
5. [05-PRACTICE](05-PRACTICE.md) then [06-SOLUTIONS-AND-REVIEW](06-SOLUTIONS-AND-REVIEW.md).
6. [07-TRACE-LAB](07-TRACE-LAB.md) — fill-in tables.
7. [VERIFICATION](VERIFICATION.md) — what ran, when, and what did not.

## Scope boundary

"The status path is correct" is a statement about control flow in one service. 06 lists problems
elsewhere that this lab does not cover, the most serious being that the demo authentication trusts a
caller-supplied user id header (`src/lib/auth/session.ts:13-34`), that the incremental indexer's
batch upsert will fail if one entity has two pending events (`src/services/indexingJobRunner.ts:75-91`
with `src/repositories/searchDocumentRepository.ts:32-51`), and that two concurrent status changes
can still compose into a transition the table forbids.
