# Scheduling · Zeitplanung

Determine which work should occur when.

[Full specification](../specifications/Scheduling.md)

**Principle.** A daily import misses Monday and Tuesday during downtime. On Wednesday the scheduler marks each elapsed period due once. A second check finds no new work for those periods.

**Variations.** Choose recurrence, calendar, time zone and catch-up policy. This design takes a finite calendar of resolved instants and catches up every missed period. Combining several periods into one run needs a different rule.

**Composition.** The calendar owner resolves local times and supplies one distinct period per occurrence. A [timer](timer.md) prompts the scheduler to check the clock. The import owner starts at most one run per schedule and period. After a lost reply, compare the due list with its run records before retrying.

**Another use.** A maintenance team misses two weekly inspections. On reopening, each missed week has its own due entry even if one visit covers both.

**References.** [Déjà Vu Schedule](https://github.com/deja-vu-platform/deja-vu/blob/f10593a34606de750702037052baa41649e3620b/packages/catalog/schedule/README.md) finds a shared meeting time. Recurring work needs a rule for missed periods. See [Scheduled imports](../recipes/scheduled-imports.md). See [Reuse decisions](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
