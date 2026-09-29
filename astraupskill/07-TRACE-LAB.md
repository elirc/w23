# Trace lab

| Case | find | update | sync | audit | result |
| --- | --- | --- | --- | --- | --- |
| tenant mismatch | null | no | no | no | 404 |
| illegal transition | row | no | no | no | 409 |
| repository no-op | row | null | no | no | 404 |
| sync failure | row | updated | throws | no | sentinel |
The valid path adds touch and job between sync and audit. A future integration trace should include commit and rollback; this lab intentionally stops at service control flow.

The accepted success ledger is permission, transaction, find, update, sync, touch, job, audit. Add it as a fifth row and mark the returned object as the same updated record supplied by the repository. Add permission refusal as a sixth row: it stops before transaction entry, so no repository or side-effect adapter runs.

For the fault matrix, compare sync failure with audit failure. Both preserve identity, but they occur at different points in the intended commit unit. Count attempted operations without claiming durable effects. Then inspect the actual status table and choose OPEN to RESOLVED for the illegal branch; OPEN to CLOSED is valid. These exercises connect the trace to source rules rather than a convenient fake policy.
