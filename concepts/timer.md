# Timer · Zeitgeber

Notify a responsible component when a given time is reached.

**State.** Due time, target, occurrence identity and armed or cancelled state.

**Actions and principle.** Arm a timer, compare the clock with the due time and notify the owner. The owner checks whether the work still applies.

**Rule and variations.** A late signal alone cannot authorize an effect. Products choose timing precision and delivery behavior.

**Source comparison.** [Expiring](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/expiring/spec.md). Checking a deadline answers whether an instant has passed. Waking a worker to act on it is a separate responsibility.

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
