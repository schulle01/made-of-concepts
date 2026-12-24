# Persistence · Persistenz

Keep state available beyond the lifetime of the process that wrote it.

[Full specification](../specifications/Persisting.md)

**Principle.** A writer confirms a draft. Saving the next draft fails. After restart the first draft is readable and the failed write still has its own outcome.

**Variations.** Choose retention and which failures the durability promise covers. This contract survives writer restart and keeps the write history. A promise to survive storage loss requires independent copies.

**Composition.** The storage owner supplies the durability guarantee at acceptance and commits the value and receipt together. It records an explicit failure only when it can retain the failure receipt. After a lost reply check the write identity. A readable value alone cannot confirm a later write. Use [backup](backup.md) for recovery from lost storage.

**Another use.** A survey device confirms a reading before it shuts down. Its failed second save leaves the first reading available on restart.

**References.** [Storing](../upstream/conceptbox/Storing.md) completes individual uploads. Here the durability promise covers every confirmed write across writer restarts. See the [reuse decision](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
