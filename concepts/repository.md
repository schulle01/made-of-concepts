# Repository · Repository

Give a domain owner a stable way to load and save its records.

[Full specification](../specifications/SavingRecords.md)

**Principle.** Two editors load the same record. One saves a correction. The other receives a conflict and can reload the new revision. An authorized retry of the first save returns its receipt without overwriting later work.

**Variations.** Choose the record boundary, supported operations and conflict policy. This repository saves whole records. A field-level merge needs rules for concurrent edits.

**Composition.** The domain owner verifies current [authority](authorization.md) for the exact owner and key at each save, including retries. The repository enforces that decision and the expected revision within the pair. The same key under a different owner identifies another record. After a lost reply, check the receipt under current read permissions. The domain owner decides how to resolve a conflict.

**Another use.** Two schedulers edit the same timetable. A later update based on the old timetable must be reconsidered against the saved one.

**References.** [Storing](../upstream/conceptbox/Storing.md) manages file uploads. A repository also scopes keys by owner and detects a stale basis for a whole record. See the [reuse decision](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
