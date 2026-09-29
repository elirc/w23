# Codebase map

`src/services/ticketService.ts` requires ticket:update, opens a transaction, finds by id and tenant, checks the status graph, updates, builds a search document, enqueues sync, touches tenant time, queues a job, and audits. The route is thin. The lab supplies explicit repository and side-effect doubles while executing the production function. Missing scope, illegal transition, and no-op stop before later writes. The source path needs no production fix in this reviewed scope.

Track three identities separately: ticket id t1, tenant-a and user-1. The service passes the ticket and tenant to both repository lookup and update, with the same transaction handle. The real repository applies both predicates; the lab's adapter models a foreign row as absent and asserts those arguments. It does not execute SQL.

After an update, the search event carries the updated ticket's tenant and id plus the document builder's source version. The lag marker, queued indexing job and audit follow in order. The job receives the actor id; the audit records previous and next status. The success case checks these values and shared executor identity. Read [the repository](../src/repositories/ticketRepository.ts) alongside the service to distinguish modeled storage filtering from executed orchestration.
