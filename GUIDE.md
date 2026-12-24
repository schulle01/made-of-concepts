# How to use the Concept Library

[Made of Concepts](README.md) · [Index](INDEX.md) · [Sources](SOURCES.md)

## 1. Describe the outcome

Write one sentence about what a person should be able to do. Include the situation where a wrong result would matter.

> Two readers request the last study room at the same time. Only one can receive a confirmed booking.

## 2. Find an existing behavior

Search the [index](INDEX.md) and [recipes](recipes/README.md) by purpose and by related words. If an entry is missing or the fit is poor, **check the current versions of the [external collections](SOURCES.md) now**. An earlier search may predate a useful addition. Try terms such as booking, holding and claiming. Search combinations as well as single concepts.

Compare the purpose, remembered state, allowed actions and response to a conflict. Ask what would happen on a second request, cancellation or late reply. A short walkthrough is enough for design.

## 3. Reuse the smallest useful part

| What you find | What to do |
| --- | --- |
| The source already describes the required behavior. | Link it directly. Keep the product-specific choices in the application design. |
| One rule differs. | Cite the source and explain what changes and why. |
| Several behaviors work together. | Name the trigger, participating concepts, responsible component and outcome. |
| A gap remains after searching. | Describe the missing behavior locally. Add it to the library when it is useful beyond that product. |

A reference to a design does not require code reuse. A design can be used without adopting the author’s language, framework or service. Review any implementation and its terms separately before using it. No sample implementation or advance simulation is needed to describe a concept.

## 4. Record the application decision

> When a reader requests a room, the booking component applies [Reservation](concepts/reservation.md) to one room and one fixed time slot. It confirms the first claim and refuses a competing claim. Cancelling releases the slot.

The [MIT Reserving design](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/reserving/spec.md) already covers exclusive claims. This application chooses what counts as a unit. If bookings use arbitrary overlapping intervals, equality of slot identifiers is insufficient. The booking component must then check overlap.

For a hold that expires, combine [Deadline](concepts/deadline.md) with [Reservation](concepts/reservation.md). On a competing request, the booking component checks the current hold and its deadline together. If the hold has lapsed and remains unconfirmed, it releases it before deciding on the new claim. A delayed cleanup must leave a replacement booking intact.

## 5. Follow the decision through change

See the [study room example](examples/study-rooms.md) for a component diagram and a late confirmation. When a requirement changes, revisit the owner and the relevant rule. Record an unresolved policy choice explicitly. During implementation, use that choice to review the observable outcome.

[Contributing](CONTRIBUTING.md) · [Agent guide](AGENTS.md)
