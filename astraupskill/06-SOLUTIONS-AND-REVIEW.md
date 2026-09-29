# Solutions and review

Cross-tenant and illegal transitions stop before update. A null update becomes not found before search and audit. Sync failure preserves its identity and stops later side effects; rollback requires a real database test. Review for tenant predicates, permission order, transition graph, result checks, executor propagation, and limits. Approving unchanged production code while adding a runnable lab is a valid upskilling outcome.

OPEN to CLOSED is allowed; OPEN to RESOLVED and CLOSED to IN_PROGRESS are refused by the real policy. The success sequence includes transaction entry before the scoped find and ends with audit. Both find and update receive tenant-a and the same tx handle. Event, lag marker, job and audit also receive that handle.

An audit failure occurs after update, sync, touch and job attempts. The service rejects with the same error; the adapter does not undo any database state because it has no database. A real rollback test must query persisted source and side-effect rows after the failed transaction. For review scoring, require correct statusCode from the real error class rather than a custom fake status property. The accepted lab uses actual error classes so callers' error shape remains visible.
