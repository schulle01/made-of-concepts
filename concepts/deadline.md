# Deadline · Frist

Determine when a time-bound obligation becomes due.

**State.** Trigger, duration or cutoff, applicable clock and cancellation conditions.

**Actions and principle.** Start the period when an event occurs. At the cutoff, check whether the obligation still exists before acting.

**Rule and variations.** A signal for a cancelled period cannot trigger action in a later period. Products choose calendars, extensions and consequences.

**Source comparison.** [Expiring](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/expiring/spec.md). Use this for the time comparison. An invitation can expire without a timer firing. Which action follows expiry is a separate choice.

**TypeScript example.** [MIT Sync Engine · in-memory implementation at `86145eb4`](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/expiring/expiring.memory.ts). Compares a supplied instant with a stored cutoff. It does not arrange a wake-up.

**Recipe.** [Time-limited holds](../recipes/time-limited-holds.md)

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
