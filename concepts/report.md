# Report · Bericht

Summarize what happened within a defined scope and period.

[Full specification](../specifications/Reporting.md)

**Principle.** A run ends with one confirmed delivery, one failure and one open case. A second copy of the delivery receipt leaves the totals at one each. Readers can inspect the failed and open cases individually.

**Variations.** Choose the audience, grouping and detail. This report freezes one period at a cutoff. A live dashboard needs a rule for replacing earlier outcomes.

**Composition.** The run owner supplies the exact population and each case's disposition at the cutoff. It resolves conflicting evidence through [Reconciliation](reconciliation.md) and counts an uncertain case as open. The report owner records each case once and checks for gaps before releasing totals.

**Another use.** A school reports attendance for a class session. Two scans of one pupil's card count once. Missing returns stay open until the teacher checks them.

**References.** [Tallying](../upstream/sync-engine/Tallying.md) increments on each call. A [running total](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/tallying/spec.md) needs a separate record of accepted cases to explain exceptions and avoid double counting. See [Reuse decisions](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
