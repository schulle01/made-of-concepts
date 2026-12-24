# Archiving · Archivierung

Move inactive items out of active work while preserving their identity.

[Full specification](../specifications/Archiving.md)

**Principle.** A librarian archives a finished project. Its follow-up tasks leave the daily list and its old link still works. Reopening brings back the same project. An old request to reopen it cannot undo a second archive.

**Variations.** Decide who can reopen, which work pauses and how long content stays available. A policy that destroys content needs a separate removal rule.

**Composition.** The item owner supplies the affected work and checks [authority](authorization.md) and retention when changing status. It updates the worklist with the transition or applies each numbered change once in order. Check the history after a lost reply. The content owner controls retrieval and removal.

**Another use.** An orchestra archives a past season with its rehearsal list. Reopening the season preserves the links from concert programmes.

**References.** [Trashing](../upstream/sync-engine/Trashing.md) supports undo before purge ([original](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/trashing/spec.md)). An archive can remain searchable indefinitely. The [reuse decision](../REUSE.md) distinguishes this from [recoverable deletion](../recipes/recoverable-deletion.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
