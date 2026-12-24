# Import · Import

Bring externally supplied information into a local working set.

[Full specification](../specifications/Importing.md)

**Principle.** A feed promises three rows. Two arrive and one has a bad date. The importer stages the valid row, shows the rejection and the missing row, and marks the batch partial. A retry of that delivery stages nothing twice.

**Variations.** Choose the expected structure and whether to admit valid subsets. This variant stages valid rows from a trusted batch. An all-or-nothing import would withhold them on any gap.

**Composition.** The feed owner verifies origin, structure and coverage for the exact generation before staging. The importer retains the delivery for the entire retry window. On duplicate registration, compare the recorded batch to the original. Investigate identity conflicts. The [publisher](publication.md) decides whether to replace the current view.

**Another use.** A payroll feed omits one department. The valid timesheets await review while the prior payroll remains available.

**References.** Sync Engine [Registering](../upstream/sync-engine/Registering.md) detects repeated occurrences. Registration alone says nothing about completeness or finished processing. See [Scheduled imports](../recipes/scheduled-imports.md) and the [reuse decision](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
