# Deadline · Frist

Determine when a time-bound obligation becomes due.

**State.** Trigger, duration or cutoff, applicable clock and cancellation conditions.

**Actions and principle.** Start the period when an event occurs. At the cutoff, check whether the obligation still exists before acting.

**Rule and variations.** A signal for a cancelled period cannot trigger action in a later period. Products choose calendars, extensions and consequences.

**One cutoff per subject.** Use [Expiring](../upstream/sync-engine/Expiring.md) for this variant. A hold that expires at noon has lapsed at noon, even if no timer fired. Moving the deadline changes the answer. After cancellation there is no deadline.

**Application choices.** Use the hold identity as the subject. Check both the current deadline and the active hold before acting. A missing deadline and a future one both return false for “lapsed”. Only a scheduled cutoff can require a [timer](timer.md). A check on demand needs none.

**TypeScript example.** [MIT Sync Engine · in-memory implementation at `86145eb4`](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/expiring/expiring.memory.ts). Compares a supplied instant with a stored cutoff. It does not arrange a wake-up.

**Recipe.** [Time-limited holds](../recipes/time-limited-holds.md)

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
