# How to use Made of Concepts

[Made of Concepts](README.md) · [Index](INDEX.md) · [Sources](SOURCES.md)

## 1. Describe the outcome

Write one sentence about what a person should be able to do. Include the situation where a wrong result would matter.

> Two readers request the last study room at the same time. Only one can receive a confirmed booking.

## 2. Find an existing behavior

Start with [recipes](recipes/README.md). Open the closest match and follow the relevant concept links. For a single behavior or a gap, search the [index](INDEX.md) or filter [catalog.tsv](catalog.tsv) by name, German term, aliases or purpose. Try booking, claiming or an original design name such as Reserving. Read the short page first. Follow **Full specification** for the exact behavior of the named variant. The index also links directly to the definitions. Check **Composition** for decisions the application must make.

If the behavior is still missing, check the [current external collections](SOURCES.md) as part of this design task. Agents should start this lookup automatically within their existing access. An earlier search may predate a useful addition.

Compare the purpose, remembered state, allowed actions and response to a conflict. Follow a second request, cancellation or late reply through the model. Can the state represent the outcome and can a reader see it? [Approval](concepts/approval.md) adds a missing withdrawal state. A short walkthrough is enough for design.

## 3. Choose what to reuse

Prefer a complete design when it explains the purpose, state, actions and a difficult case well enough to predict what happens. Check the [reuse decisions](REUSE.md) for examples.

| Fit | What to do |
| --- | --- |
| The rules match. | Adopt the full specification for that case. Name what a unit, actor and operation mean in this product. |
| A rule is missing. | Use the matching part. State the extra rule and show the outcome it changes. |
| Both designs are useful but disagree. | Keep named variants. Give a scenario that tells the reader which one to choose. |
| No useful match. | Keep or write an independent design. Record the gap so others can revisit it. |

**For the library.** When redistribution is permitted, include a strong specification unchanged with its [source and license](upstream/README.md). Keep local decisions outside that file. If rights are missing or unclear, link to the source and describe your own requirements independently. For new or changed local behavior, use the [required concept template](TEMPLATE.md).

**For an application.** Use a recipe to show how behaviors cooperate. Identify who acts, when and under what conditions. A design needs no code or simulation. Choose any implementation separately and check its terms.

## 4. Record the application decision

> When a reader requests a room, the booking component applies [Reservation](concepts/reservation.md) to one room and one fixed time slot. It holds the slot for the first successful claimant and refuses competing claims. Cancelling an active hold releases the slot.

[Reserving](upstream/sync-engine/Reserving.md) covers exclusive claims. A second claim on an occupied unit fails, even for the same person. Our [booking recipe](recipes/time-limited-holds.md) first checks the request identity. When the original reply is lost, the same request gets its recorded outcome. This extra rule belongs to the booking component.

A confirmed booking consumes this particular slot in the adopted variant. For arbitrary overlapping intervals, checking slot identities alone would miss a conflict. The booking component must then check overlap.

For a hold that expires, combine [Deadline](concepts/deadline.md) with [Reservation](concepts/reservation.md). On a competing request, the booking component checks the current hold and its deadline together. If the hold has lapsed and remains unconfirmed, the owner releases that hold before deciding on the new claim. This is an extra authority for expiry, distinct from cancellation by the holder. A delayed cleanup must leave a replacement booking intact.

## 5. Follow the decision through change

See the [study room example](examples/study-rooms.md) for a component diagram and a late confirmation. When a requirement changes, revisit the owner and the relevant rule. Record an unresolved policy choice explicitly. During implementation, use that choice to review the observable outcome.

[Contributing](CONTRIBUTING.md) · [Agent guide](AGENTS.md)
