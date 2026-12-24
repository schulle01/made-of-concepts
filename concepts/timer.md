# Timer · Zeitgeber

Notify a responsible component when a given time is reached.

[Full specification](../specifications/Signalling.md)

**Principle.** A worker arms a timer for noon. The clock check arrives at 12:05 and exposes one pending signal. Until the worker acknowledges it, the same signal remains available. A cancellation that wins before the check prevents the signal.

**Variations.** Choose clock precision and delivery policy. Here cancellation ends at firing. Suppressing a signal already in flight requires a separate check by the recipient.

**Composition.** The clock supplies the instant. The dispatcher sends pending signals to their targets. The recipient checks the current [deadline](deadline.md) and obligation at execution, and records the effect once per occurrence. After a lost reply, inspect that record before repeating delivery. A late signal alone grants no authority.

**Another use.** A greenhouse controller receives a delayed reminder to water a bed. It checks soil moisture again before opening the valve.

**References.** [Expiring](../upstream/sync-engine/Expiring.md) answers whether a cutoff passed. A [deadline check](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/expiring/spec.md) needs no wake-up. This design retains a signal for the target until acknowledgement. See [Reuse decisions](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
