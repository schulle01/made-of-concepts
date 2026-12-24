# Who gets the last study room?

[Made of Concepts](../README.md) · [Time-limited holds](../recipes/time-limited-holds.md) · [Design guide](../GUIDE.md)

## The brief

Two readers can ask for the last room in the same time slot. Give the first successful claimant five minutes to confirm. When that hold expires, another reader can book. A late confirmation must leave the new booking intact.

## Design choices

A unit is one room in one fixed time slot. Each hold has its own identity and a holder. The booking component decides using its own clock. At the exact cutoff a hold has expired. This example has no payment step.

| Concept | Application meaning | Owner |
| --- | --- | --- |
| [Reservation](../concepts/reservation.md) | Exactly one active hold or confirmed booking per unit | Booking |
| [Deadline](../concepts/deadline.md) | Five minutes from the grant of the hold | Booking |
| [Authorization](../concepts/authorization.md) | Only the holder can confirm or cancel a hold | Booking |
| [Transaction](../concepts/transaction.md) | Check the current claim and apply the change together | Booking store |

## Component boundaries

```mermaid
flowchart LR
  Reader["Reader interface"] -->|Hold, confirm, cancel| Booking
  subgraph Service["Booking service"]
    Booking["Booking"]
    Rules["Availability rules"]
    Store["Booking store"]
    Booking -->|Check holder, slot and cutoff| Rules
    Booking -->|Read and commit against the same state| Store
  end
  Store -->|Persist claims| Database[("Database")]
```

Booking provides the public operations. Its private rules judge the loaded claim. The store commits only if the basis is still current. On a conflict, Booking evaluates the latest state before answering. A displayed vacancy is never a guarantee. A hold can expire on demand without a background cleanup service.

## Follow two requests

| Time | Input | Observable outcome |
| --- | --- | --- |
| 09:00 | Lin asks for room 4 for the noon slot. | Lin receives hold A, valid until 09:05. |
| 09:01 | Jo asks for the same slot. | The slot is held. Jo receives no claim. |
| 09:05 | Jo tries again with a new request. | A has expired. Jo receives hold B. |
| 09:06 | Lin's delayed confirmation names A. | Booking rejects A. B stays with Jo. |
| 09:07 | Jo confirms B. | The room is booked for Jo. |

## If the brief changes

For arbitrary start and end times, two distinct interval identifiers may overlap. The availability rules must compare intervals, and the store must protect the room against conflicting interval writes. The public operation still asks for a room and a period. If payment is introduced, clarify how a possible charge with an unknown outcome affects the hold before reassigning it.
