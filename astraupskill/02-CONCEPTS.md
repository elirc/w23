# Concepts

Tenant scope is part of CRUD identity; ticket id alone is insufficient. Authorization, row scope, transition legality, and side-effect ordering are separate contracts. The transaction groups writes, while search remains eventually consistent through an event. A VM double cannot prove database rollback or isolation. The lab is therefore a teaching check for service control flow, not a claim that the storage engine was tested.

A transaction handle passed to every collaborator expresses an intended commit boundary. A fake callback that simply invokes its function cannot reproduce rollback, locks or isolation. Its value is proving that a service did not accidentally omit the executor and use a repository's global default client.

The search event also differs from a completed search-index update. Enqueueing records work for another process; it does not mean the indexed document is already visible. A successful service result therefore means the source workflow completed at its own boundary, not that every read model is synchronized. A failed sync enqueue should stop later effects and reject. A failed audit occurs later, after other collaborators were attempted. Database-backed tests must establish whether either failure rolls back the whole workflow. These distinctions are central to reviewing CRUD that has background side effects.
