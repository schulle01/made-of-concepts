# How to use Made of Concepts

[Made of Concepts](README.md) · [Index](INDEX.md) · [Sources](SOURCES.md)

## 1. Describe the outcome

Write one sentence about what a person should be able to do. Include the situation where a wrong result would matter.

> Two readers request the last study room at the same time. Only one can receive a confirmed booking.

## 2. Find an existing behavior

Start with [recipes](recipes/README.md). Open the closest match and follow the relevant concept links. For a single behavior or a gap, search the [index](INDEX.md) or filter [catalog.tsv](catalog.tsv) by name, German term, aliases or purpose. Try booking, holding and claiming.

If the behavior is still missing, check the [current external collections](SOURCES.md) as part of this design task. Agents should start this lookup automatically within their existing access. An earlier search may predate a useful addition.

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
