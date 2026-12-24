# Deletion · Löschung

Remove specified material and track what remains to be cleared.

[Full specification](../upstream/sync-engine/Trashing.md)

**Principle.** A person removes an item, restores it, then removes it again. Purging that second removal makes restoration impossible. The source calls a kept or restored item active. Its state value is `KEPT`.

**Variations.** Choose the undo period, which copies count and the evidence to retain. Immediate removal can skip undo. The specification covers the reversible phase.

**Composition.** The owner confirms authority and scope, stops ordinary use and assigns each removal its own identity and [deadline](deadline.md). The owner checks the exact pending removal, authority and elapsed deadline atomically with purge. The original `purge(item, at)` alone cannot distinguish a later removal of the same item. Track outstanding copies separately. Only confirmed removal of every required copy establishes completion.

**Another use.** A photo is removed from an album. The undo window closes, but a pending thumbnail removal remains visible until confirmed.

**References.** Adopted for reversible removal. See the [original specification and license](../upstream/README.md).

**Recipe.** [Recoverable deletion](../recipes/recoverable-deletion.md)

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
