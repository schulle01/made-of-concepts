# Backup · Datensicherung

Preserve a recoverable copy of a defined state before loss or corruption.

[Full specification](../specifications/BackingUp.md)

**Principle.** A midnight copy includes the invoices but misses their payment records. It stays visible as incomplete. A later copy verified against both sets at one instant qualifies for recovery until its retention cutoff.

**Variations.** Choose frequency, scope, retention and verification tests. Incremental copies need a rule for every part of the chain.

**Composition.** The source owner fixes the scope and capture point. The copy service preserves the bytes and verifies the entire copy against that point before reporting success. The backup owner records one result per copy. Check that result after a lost response. [Restoration](restoration.md) rechecks availability and later changes before release.

**Another use.** A museum saves its inventory and loan ledger together. A copy missing the loan ledger cannot recover the agreed collection.

**References.** [Storing](../upstream/conceptbox/Storing.md) confirms a file upload. Recovery also needs a consistent capture of the declared scope. See the [reuse decision](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
