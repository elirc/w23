# Worked change

There is no production before/after fix warranted. The teaching change is an executable boundary lab. A tenant miss traces permission -> find -> 404. An illegal transition traces permission -> find -> conflict. A repository no-op traces permission -> find -> update null -> 404 with no sync or audit. A sync failure traces through update and sync, then preserves the sentinel before audit. The real service is loaded; no predicate is copied into the test.

The original learning gap was a lack of a lightweight executable trace at this service boundary. The added test captures collaborators while leaving [production code](../src/services/ticketService.ts) unchanged. A successful run now demonstrates permission -> transaction -> scoped find -> update -> sync -> touch -> job -> audit. A failed run stops at a chosen point and preserves its error.

The lab itself improved during review: the draft replaced the lifecycle policy and mistakenly called OPEN to CLOSED illegal. The accepted version imports the real policy and uses OPEN to RESOLVED for refusal. This is a worked testing lesson: an incorrect double can make a green test teach the wrong domain rule. Review fixture contracts against their source before treating passing assertions as evidence.
