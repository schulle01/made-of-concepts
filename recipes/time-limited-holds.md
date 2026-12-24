# Time-limited holds

[Recipes](README.md) · [All concepts](../INDEX.md)

Two people request the last available unit. An unconfirmed hold should eventually expire.

[Reservation](../concepts/reservation.md) protects capacity. [Deadline](../concepts/deadline.md) determines when the hold lapses. A [Transaction](../concepts/transaction.md) keeps the check and claim together.

Use [Reserving](../upstream/sync-engine/Reserving.md) for an exclusive slot and [Expiring](../upstream/sync-engine/Expiring.md) for the cutoff on each hold. The owner adds request replay and expiry handling. The original cancel action requires the holder. In this recipe, expiry is a separate release by the owner, limited to the same unconfirmed hold at or after its cutoff. Check a retry against the original request details before returning its outcome. Reusing an identity for different details is a conflict.

## Who decides?

The booking component owns requests, confirmations and cancellations. It keeps availability and expiry rules behind that interface.

## What happens?

1. A request identifies one unit and one attempt. Repeating the same request returns its recorded outcome without claiming another unit.
2. For a new attempt, the owner checks the current claim. If it is unconfirmed and the cutoff has been reached, the owner releases it unless consumption remains uncertain. It then grants one new hold if the unit is free. Competing claims cannot both succeed.
3. A confirmation must name the active hold and arrive before the cutoff. The confirmed booking survives later cleanup of the old deadline.

## What can go wrong?

A delayed confirmation for a previous holder cannot confirm or release a replacement hold. A lost response after a possible external charge calls for [reconciliation](../concepts/reconciliation.md) before capacity is released.

## Product choices

Choose the unit, clock, cutoff, cancellation policy and treatment of uncertain external effects. For overlapping intervals, compare the intervals as well as the room. [Worked example](../examples/study-rooms.md).
