# Restoration · Wiederherstellung

Recover usable state from an earlier copy without reviving invalid changes.

[Full specification](../specifications/Restoring.md)

**Principle.** A recovered directory still grants access to a former member. The operator removes that grant in isolation. If another withdrawal arrives before release, the operator must reconcile and verify the newer state first.

**Variations.** Choose reconciliation sources, readiness checks and release authority. This design releases one verified candidate per target. Replacing it needs a separate handover rule.

**Composition.** The operator selects a [backup](backup.md) and isolates the copy. The authority supplies the latest revision of all later corrections, including deletions. The verifier binds its result to that revision and candidate. The owner checks both at release and exposes only the released candidate. After a lost reply read the target's release before acting again.

**Another use.** A library recovers its loan ledger. A later return must be applied before the restored ledger can list the book as on loan.

**References.** [Trashing](../upstream/sync-engine/Trashing.md) reverses a removal. Recovery from a copy also needs reconciliation with changes made since capture. See the [reuse decision](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
