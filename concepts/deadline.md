# Deadline · Frist

Determine when a time-bound obligation becomes due.

[Full specification](../upstream/sync-engine/Expiring.md)

**Principle.** A hold due at noon has lapsed at noon even if no timer has fired. Extending the cutoff changes the answer. Cancelling leaves no deadline.

**Variations.** Use one cutoff per subject. Choose the initiating event, calendar, extensions and consequences. Both a missing cutoff and a future cutoff give a negative answer to the lapse check.

**Composition.** The hold owner supplies the current instant and checks the active hold and its own deadline together. A [timer](timer.md) can wake the owner. A delayed signal for a cancelled hold cannot release its replacement. On-demand checks need no timer.

**Another use.** An invitation expires at midnight. A replacement invitation gets a fresh identity, so the previous cutoff cannot close it.

**References.** Adopted for one cutoff per subject. See the [original specification and license](../upstream/README.md).

**TypeScript example.** [MIT Sync Engine · in-memory implementation at `86145eb4`](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/expiring/expiring.memory.ts). Compares a supplied instant with a stored cutoff. It does not arrange a wake-up.

**Recipe.** [Time-limited holds](../recipes/time-limited-holds.md)

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
