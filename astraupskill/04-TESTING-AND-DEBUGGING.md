# Testing and debugging

The runtime lab loads actual TypeScript with a project-local VM loader and explicit doubles. It records call order. A failure before update indicates permission, scope, or transition behavior; a side effect after a no-op indicates missing result guarding; audit after sync failure indicates error-boundary drift. Native Drizzle, PostgreSQL, HTTP routing, and authentication middleware remain unexecuted.

The six cases cover foreign-tenant absence, a real illegal transition, an empty update result, full success, permission refusal and sync/audit failures. The service, status policy and error classes run from production files. Permission decisions, document construction and repository/database operations are explicit adapters. The permission adapter checks the actual context and ticket:update argument; it is not the real authorization implementation.

Use the ordered call list to locate the first deviation. If transaction appears after a permission rejection, the service order changed. If sync appears after an empty update, result guarding changed. If an unexpected tenant reaches the job or event, inspect argument propagation. The test also checks the exact shared transaction object, which a status-only assertion would miss. Run the command in VERIFICATION and compare your predicted ledger with the observed assertions.
