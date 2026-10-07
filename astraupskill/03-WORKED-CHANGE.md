# Worked change

## The decision: no production change

The review checklist for `updateTicketStatus` (`src/services/ticketService.ts:106-168`):

| Question | Answer in code |
| --- | --- |
| Is permission checked before any database work? | yes, line 111, before `db.transaction` at 113 |
| Is the lookup tenant-scoped? | yes, `findTicketById(ticketId, context.session.tenantId, tx)` at 114 |
| Is the transition validated before the write? | yes, 120-125 before 128 |
| Is an empty update guarded before side effects? | yes, 130-132 before 134 |
| Do all side effects share the transaction? | yes, `tx` passed at 128, 145, 148, 149, 163 |
| Is the audit built from real values? | yes, `previousStatus: existing.status`, `nextStatus: updated.status` (159-160) |

Nothing on that list warranted a fix, so the source is unchanged and there is no snapshot directory
for this lesson. The deliverable is the lab: `tests/runtime-ticket-boundary-lab.test.mjs` plus the
shared loader `tests/helpers/load-typescript.mjs`.

## What the lab adds

A runnable trace of the service's control flow without Postgres, Drizzle or Next.js:

- Success: permission -> transaction -> find -> update -> sync -> touch -> job -> audit
  (asserted at line 46).
- Stopping points: permission refusal (line 49), foreign tenant (37), illegal transition (40),
  empty update (43), sync failure and audit failure (51-56).

## The correction made during review

The first draft of the lab stubbed the lifecycle policy and treated OPEN -> CLOSED as illegal. The
real table says `OPEN: ["IN_PROGRESS", "CLOSED"]` (`src/lib/search/ticket-status.ts:10`). The accepted
version does not stub `@/lib/search/ticket-status` at all — it is absent from the stub list at
lines 19-33, so the loader resolves it to the real file — and uses OPEN -> RESOLVED as the illegal
case (line 40).

The general rule: a stub is a claim about the real module. Before trusting a green test, compare
each stub's behaviour with the source it replaces.

## What a production change would look like, if one were wanted

Closing the check-then-write gap (02, section 5) would be the next change:

```ts
// ticketRepository.updateTicketStatusRecord, with an expected-status predicate
.where(and(eq(tickets.id, ticketId), eq(tickets.tenantId, tenantId), eq(tickets.status, expectedStatus)))
```

with the service passing `existing.status` and mapping an empty result to 409 instead of 404. The
lab's "empty update" case (line 42-44) would then need a sibling case for the 409.

## Exercise

**Goal:** confirm the real policy, not a stub, is in play.
**Check:** list the module specifiers stubbed at `tests/runtime-ticket-boundary-lab.test.mjs:19-33`
and show that `@/lib/search/ticket-status` and `@/lib/http/errors` are not among them.
