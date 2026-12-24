# Versioning · Versionierung

Distinguish states of the same object so work based on one state cannot silently replace another.

[Full specification](../specifications/Versioning.md)

**Principle.** Two editors start at revision 3. One saves revision 4. The other submits against 3 and is refused. Restoring the text of 3 creates revision 5. A delayed edit based on 3 is still stale.

**Variations.** Choose which edits count, whether to name versions and how to present conflicts. This design retains the full history. Pruning history needs a rule for references to missing revisions.

**Composition.** The editor supplies the revision it actually read. The revision owner compares and appends in one step. After a lost reply, inspect history. A stale refusal alone cannot tell who saved a change. A [delayed job](job-binding.md) can retain the original revision as its basis.

**Another use.** A catalogue manager restores Monday's prices on Friday. Friday's price list has its own identity even when every amount matches Monday's.

**References.** [Auditing](../upstream/sync-engine/Auditing.md) records events. This local design also refuses stale writes. See [Delayed work](../recipes/delayed-work.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
