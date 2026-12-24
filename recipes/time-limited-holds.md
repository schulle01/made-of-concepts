# Time-limited holds

[Recipes](README.md) · [All concepts](../INDEX.md)

Two people request the last available unit. An unconfirmed hold should eventually expire.

[Reservation](../concepts/reservation.md) protects capacity. [Deadline](../concepts/deadline.md) determines when the hold lapses. A [Transaction](../concepts/transaction.md) keeps the check and claim together.

## Who decides?

The booking component owns requests, confirmations and cancellations. It keeps availability and expiry rules behind that interface.

## What happens?

1. A request identifies one unit and one attempt. Repeating the same request returns its recorded outcome without claiming another unit.
2. The owner checks the current claim. If it is unconfirmed and its cutoff has passed, the owner releases it. It then grants one new hold if the unit is free. Competing claims cannot both succeed.
3. A confirmation must name the active hold and arrive before the cutoff. The confirmed booking survives later cleanup of the old deadline.

## What can go wrong?

A delayed confirmation for a previous holder cannot confirm or release a replacement hold. A lost response after a possible external charge calls for [reconciliation](../concepts/reconciliation.md) before capacity is released.

## Product choices

Choose the unit, clock, cutoff, cancellation policy and treatment of uncertain external effects. For overlapping intervals, compare the intervals as well as the room. [Worked example](../examples/study-rooms.md).
