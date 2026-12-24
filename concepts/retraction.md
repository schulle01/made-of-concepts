# Retraction · Rücknahme

Withdraw an earlier assertion when its basis no longer holds.

[Full specification](../specifications/Retracting.md)

**Principle.** A corrected measurement invalidates a claim about a bridge. Withdraw that claim and flag every conclusion that relied on it. A conclusion two steps away still needs review.

**Variations.** Choose retention and replacement rules. This design retains the original statement and marks dependent conclusions for review. Automatic reinstatement needs a rule for checking every premise again.

**Composition.** The author supplies the exact dependencies at publication. The [record](record.md) owner checks the cited [evidence](evidence.md) and decides when correction is justified. It withdraws once per assertion and checks standing before using a claim. After a lost reply, read the recorded reason before issuing a replacement.

**Another use.** A price correction withdraws a cost estimate. A budget recommendation based on that estimate remains visible for review and leaves the current recommendations.

**References.** [Commenting](../upstream/sync-engine/Commenting.md) lets an author remove a reply. This design preserves a reason and exposes downstream conclusions that need reconsideration. See [Reuse decisions](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
