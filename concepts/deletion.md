# Deletion · Löschung

Remove specified material and track what remains to be cleared.

**State.** Scope, affected copies, authority, progress and permitted evidence of completion.

**Actions and principle.** Confirm scope, stop further use, remove the material and record any outstanding copies. Complete only when the required removals are confirmed.

**Rule and variations.** Pending removal remains visible. Products define the affected copies and which minimal evidence may remain.

**Reversible removal.** Use [Trashing](../upstream/sync-engine/Trashing.md) for this variant. Trash an item, restore it, then trash it again. Purging the second removal makes restoration impossible. Read “active” in the specification as `KEPT`, both before the first removal and after a restore.

**Application choices.** For delayed cleanup, give each removal its own identity so the first cleanup cannot purge the second removal. Track the deadline and outstanding copies separately. A purge flag alone cannot prove erasure. Skip the undo phase for immediate removal.

**Recipe.** [Recoverable deletion](../recipes/recoverable-deletion.md)

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
