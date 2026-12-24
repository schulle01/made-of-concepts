# Worklist · Arbeitsliste

Keep outstanding items visible and selectable for action.

[Full specification](../specifications/ListingWork.md)

**Principle.** A reviewer selects a pending item and acknowledges its reminder. The review stays on the list. A withdrawal removes it from the open list even if a reminder remains.

**Variations.** Choose priorities, eligibility and assignment rules. Selection here is a read of current progress. Exclusive handling needs a separate claim.

**Composition.** The review owner supplies the identity, eligibility and current disposition. When an assigned reviewer lacks a reminder, raise an [alert](../upstream/sync-engine/Alerting.md) using the review as cause. Replaying that cause returns the same alert even after acknowledgement. Check the [review](approval.md) itself before closing the item. The owner records the decision once and resolves uncertain replies from its record.

**Another use.** A repair desk lists unassigned bicycles alongside repairs awaiting parts. Opening a ticket changes nothing. A confirmed pickup removes it from the open list.

**References.** [Alerting](../upstream/sync-engine/Alerting.md) tracks acknowledgement. The [Review Queue](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/recipe/review-queue/spec.md) pairs approval with a pending alert. A worklist can include unassigned items and preserve work after acknowledgement. See [Reuse decisions](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
