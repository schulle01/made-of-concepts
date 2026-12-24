# Transaction · Transaktion

Make related changes succeed or fail together.

[Full specification](../specifications/Transacting.md)

**Principle.** A booking needs a free room and a matching reservation. Another booking takes the room before the first request commits. The first request leaves neither a claim nor a reservation.

**Variations.** Choose the boundary, participating reads and consistency rules. This contract checks every observed position and commits all replacements together. An external charge needs its own outcome check.

**Composition.** The booking owner supplies all reads, proposed values and the rule for the resulting state. The transaction owner compares positions and checks the rule at commit. A retry uses the same request and returns its recorded outcome. [Reconcile](reconciliation.md) an uncertain external charge separately.

**Another use.** A library transfers a book between branches. The old branch loses its copy and the new branch gains it together. A stale inventory count prevents both changes.

**References.** [Reserving](../upstream/sync-engine/Reserving.md) protects one exclusive unit. A transaction also keeps the related writes together. See [Time-limited holds](../recipes/time-limited-holds.md) and the [reuse decision](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
