# Recoverable deletion

[Recipes](README.md) · [All concepts](../INDEX.md)

A person removes an item and can undo the request for a limited time.

[Deletion](../concepts/deletion.md) defines the material in scope. [Deadline](../concepts/deadline.md) limits undo. [Authorization](../concepts/authorization.md) protects removal and restoration.

## Who decides?

The item owner controls pending removal, undo and final deletion. A cleanup timer can signal that work is due.

## What happens?

1. On an authorized request, remove the item from ordinary use and record a new removal identity with an undo deadline.
2. On undo, match the pending removal and check authority and time. Restore the item and cancel that particular removal.
3. At cleanup, the owner checks the removal identity, current authority, pending state and cutoff in the same decision that ends undo and commits the purge. Remove the required copies and track outstanding work against that decision.

## What can go wrong?

A person removes, restores and removes the same item again. Cleanup for the first request must leave the second undo period intact. A restored backup must also respect completed deletions.

## Product choices

Choose the undo period, access during that period and which copies count. For immediate irreversible removal, omit the undo flow. [Archiving](../concepts/archiving.md) serves a different purpose when the item must stay available long term.
