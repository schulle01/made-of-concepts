# Reservation · Reservierung

Hold finite capacity for one operation until its use is settled.

**State.** Resource, capacity, operation identity, held amount and consumption status.

**Actions and principle.** Check availability and reserve once. Settle confirmed use or release confirmed unused capacity. In our retryable variant, a repeat of the same request returns the recorded outcome.

**Rule and variations.** A hold cannot be allocated twice. Products choose waiting rules, expiry and how to settle uncertain use.

**Exclusive unit.** Use [Reserving](../upstream/sync-engine/Reserving.md) for this variant. For a seat on one departure, the first claim blocks a second. Cancellation requires the active claim and its holder. Read “cancelled” in the specification as `RELEASED`. The unit is available again. Fulfilment consumes that unit permanently. A later departure has a different unit.

**Application choices.** A booking request can be retried after a lost reply. Look up the attempt before calling reserve again. The underlying operation refuses a second claim on a blocked unit. Reusing the same attempt for another seat is a conflict. For a pool of ten seats, a hold for three leaves seven available. Automatic expiry needs its own release rule. Keep uncertain consumption reserved until [reconciliation](reconciliation.md).

**Compare models.** [Alcino Cunha’s Reservation](https://github.com/alcinocunha/SoftwareConcepts/blob/87d3e6df6eb0af2509da15f2d9b194a6fe6f4489/Concepts/Reservation.md) models making a unit available, withdrawing it, reserving, cancelling and using it. Decide whether a consumed unit can become available again and what identifies its next use.

**TypeScript example.** [MIT Sync Engine · in-memory implementation at `86145eb4`](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/reserving/reserving.memory.ts). Keeps an exclusive claim per resource in memory. It does not settle a remote charge.

**Recipe.** [Time-limited holds](../recipes/time-limited-holds.md)

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
