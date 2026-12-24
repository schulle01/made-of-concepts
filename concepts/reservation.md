# Reservation · Reservierung

Hold finite capacity for one operation until its use is settled.

**State.** Resource, capacity, operation identity, held amount and consumption status.

**Actions and principle.** Check availability, reserve once and return the existing hold on a repeated request. Settle confirmed use or release confirmed unused capacity.

**Rule and variations.** A hold cannot be allocated twice. Products choose waiting rules, expiry and how to settle uncertain use.

**Source comparison.** [Reserving](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/reserving/spec.md). The exclusive unit and the distinction between release and consumption carry over. A pool also needs a quantity rule. A provider timeout may leave consumption unresolved.

**Compare models.** [Alcino Cunha’s Reservation](https://github.com/alcinocunha/SoftwareConcepts/blob/87d3e6df6eb0af2509da15f2d9b194a6fe6f4489/Concepts/Reservation.md) models making a unit available, withdrawing it, reserving, cancelling and using it. Decide whether a consumed unit can become available again and what identifies its next use.

**TypeScript example.** [MIT Sync Engine · in-memory implementation at `86145eb4`](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/reserving/reserving.memory.ts). Keeps an exclusive claim per resource in memory. It does not settle a remote charge.

**Recipe.** [Time-limited holds](../recipes/time-limited-holds.md)

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
