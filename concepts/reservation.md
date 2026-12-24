# Reservation · Reservierung

Hold finite capacity for one operation until its use is settled.

[Full specification](../upstream/sync-engine/Reserving.md)

**Principle.** The first claim on a seat blocks a second. Only the holder can cancel an active claim. Cancellation sets `RELEASED` and frees the seat. Fulfilment consumes that seat permanently. A later departure has a different unit.

**Variations.** Choose waiting rules and expiry. This variant covers one exclusive unit. A pool needs a quantity rule. Reserving three of ten seats leaves seven. Keep uncertain use reserved until [reconciliation](reconciliation.md).

**Composition.** The booking owner checks capacity and records the claim and request outcome together. Return the recorded outcome for a repeated request. Reusing the request for another seat is a conflict. The underlying reserve action refuses a second claim on a blocked unit. Automatic expiry needs a separate release rule.

**Another use.** One telescope slot can belong to only one observer. Cancellation frees it. After the observation, the next slot has its own identity.

**References.** Adopted for a single consumable unit. See the [original specification and license](../upstream/README.md).

**Compare models.** [Alcino Cunha’s Reservation](https://github.com/alcinocunha/SoftwareConcepts/blob/87d3e6df6eb0af2509da15f2d9b194a6fe6f4489/Concepts/Reservation.md) models making a unit available, withdrawing it, reserving, cancelling and using it. Decide whether a consumed unit can become available again and what identifies its next use.

**TypeScript example.** [MIT Sync Engine · in-memory implementation at `86145eb4`](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/reserving/reserving.memory.ts). Keeps an exclusive claim per resource in memory. It does not settle a remote charge.

**Recipe.** [Time-limited holds](../recipes/time-limited-holds.md)

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
