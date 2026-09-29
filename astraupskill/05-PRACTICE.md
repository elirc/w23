# Practice

Level one: predict calls for cross-tenant, illegal transition, repository no-op, and sync failure. Level two: draw the valid sequence and transaction boundary. Level three: explain why the search event must use the updated source version. Level four: design a real rollback test for sync enqueue failure with tenant fixtures and cleanup. State which claims the VM lab supports. Do not add production code merely to create an exercise when review found the service correct.

Use the actual transition table to classify OPEN to CLOSED, OPEN to RESOLVED and CLOSED to IN_PROGRESS before running a test. Explain why a stubbed rule can incorrectly label a legal path as a conflict. Next, annotate each successful collaborator with ticket id, tenant id, actor id and transaction object. Identify which values belong to the updated row and which come from request context.

For a fault exercise, inject failure into audit rather than sync. Predict all calls that were already attempted, then state which durable fact the VM cannot prove. Grade two points each for policy accuracy, scope arguments, success order, failure stopping point and evidence limits. Separate an empty update result from a harmless unchanged-status request: the lab models the former, while the real lifecycle policy determines whether the latter is legal.
