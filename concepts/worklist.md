# Worklist · Arbeitsliste

Keep outstanding items visible and selectable for action.

**State.** Items, eligibility, order, progress and current disposition.

**Actions and principle.** Add an unresolved item, select it for handling, check its current state and remove it from the open list once settled.

**Rule and variations.** Selecting an item alone cannot complete it. Products choose prioritization, assignment and conflict handling.

**Missing reminders.** If a pending review has no alert record, create one for the assigned reviewer using the review identity as the cause. Replaying a cause returns the existing alert, even after acknowledgement. Keep unfinished reviews visible independently of alert state. Check the review itself before closing the work item. A [withdrawn review](approval.md) leaves the pending queue. See [Alerting](../upstream/sync-engine/Alerting.md).

**Source comparison.** [Review Queue](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/recipe/review-queue/spec.md). Combine approval and a pending alert when a reviewer must retain a reminder until a decision. A general worklist may also contain unassigned items.

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
