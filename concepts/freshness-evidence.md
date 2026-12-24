# Freshness Evidence · Aktualitätsnachweis

Show when and how far information was last confirmed.

[Full specification](../specifications/ConfirmingFreshness.md)

**Principle.** A full check at 9 confirms a price list. A failed check at 10 leaves 9 as the last confirmation. A successful check at 11 renews it even when every price stays the same.

**Variations.** Choose the expected interval and what counts as full coverage. A check of one region needs its own scope. The reader supplies the interval at lookup. Changing it changes the freshness judgment while preserving past checks.

**Composition.** The source owner establishes scope, time and coverage for each attempt. The monitor records the result once and exposes the latest attempt separately from the last success. Look up the attempt after a lost reply. The catalogue owner decides whether to keep showing stale data.

**Another use.** A caretaker confirms every alarm on one floor. A later test of just the lobby leaves that floor's confirmation unchanged.

**References.** [Expiring](../upstream/sync-engine/Expiring.md) compares a deadline with the clock. Freshness also needs evidence of the last successful check. See [Scheduled imports](../recipes/scheduled-imports.md) and the [reuse decision](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
