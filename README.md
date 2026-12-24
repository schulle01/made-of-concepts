# Made of Concepts

**Stop reinventing software behavior.** Made of Concepts (MoC) is a library of reusable design concepts, recipes and examples for product teams, developers and AI agents.

![Selecting 12A might highlight it, save a preference or book it immediately. Reservation holds the seat for one customer. In this example the team chose to confirm on payment and release on cancellation.](assets/same-task.jpg)

A seat map can look identical in all three designs. The difference is **what you promise the customer**. If you only collect seating preferences, several people can request 12A. If you promise to keep 12A free for one person during checkout, start with [Reservation](concepts/reservation.md). Your team decides what confirms the booking and when the seat becomes available again.

Explore the library here on GitHub. No installation required.

[**Try an example**](examples/study-rooms.md) · [**5 recipes**](recipes/README.md) · [**59 concepts**](INDEX.md) · [**Agent guide**](AGENTS.md) · [**Research**](#where-the-ideas-come-from) · [**License**](#license)

## Why we built this

> “Let people book a study room. Give them five minutes to confirm.”

We start with the brief and a prototype. It can show a countdown and a **Confirm** button. It can still leave the hardest question unanswered. Lin holds a room at 09:00. At 09:05 the hold expires and Jo claims the room. At 09:06 Lin’s delayed confirmation arrives. **Whose booking survives?**

If the confirmation identifies only the room, it might change Jo’s booking. If it identifies Lin’s original hold, the booking component can reject the late reply and leave Jo’s hold intact. That one distinction changes the design of the request, the data the owner remembers and the answer a user gets.

Teams face versions of this problem in ticketing, equipment rental and appointment scheduling. We wanted to keep the reasoning that travels between products and make the choices that differ easy to spot. An AI agent working from a brief needs those distinctions just as much as a developer joining an unfamiliar project.

## How it works

| Start with | What you get | In the booking example |
| --- | --- | --- |
| A **concept** | One behavior, its purpose, the state it needs and the actions it allows | [Reservation](concepts/reservation.md) protects the last available room. [Deadline](concepts/deadline.md) determines when the hold lapses. |
| A **recipe** | How several behaviors cooperate when something happens | [Time-limited holds](recipes/time-limited-holds.md) explains when to release a hold and how to handle a late confirmation. |
| An **application design** | The owner of each decision, its public operations and its internal collaborators | [Study room booking](examples/study-rooms.md) shows the component diagram, competing requests and what changes if time slots overlap. |

![Reservation and Deadline work together to hold a room for five minutes.](assets/hold.svg)

The five-minute limit belongs to this product. Another product might allow fifteen minutes or require payment. Reusing the design starts with knowing which part can change.

## Try it on your next feature

| If your question is… | Start here |
| --- | --- |
| Two people want the last available place. Who gets it? | [Time-limited holds](recipes/time-limited-holds.md) |
| The user switched projects. Where does a late AI response belong? | [Delayed work](recipes/delayed-work.md) |
| A reviewer approved yesterday’s draft. Which version may go live? | [Controlled publication](recipes/controlled-publication.md) |
| A record disappeared from a feed. Was it deleted or was the feed incomplete? | [Scheduled imports](recipes/scheduled-imports.md) |
| A user undid a deletion. Can an old cleanup task still remove the item? | [Recoverable deletion](recipes/recoverable-deletion.md) |

**Working with a coding agent?** Give it access to this repository and try the following prompt.

```text
Use Made of Concepts (github.com/schulle01/made-of-concepts).
Start with AGENTS.md and the recipes. Design this feature without writing code.

A translation can finish after the author edits the original or opens
a different document. Which document may change, and under what conditions?

Name the responsible component, show one late result and identify
the product decision you still need from me.
```

A useful answer binds the translation to its original document and revision. It leaves a real choice for the product team. Should we discard an outdated translation or keep it separately for comparison? [Follow the reasoning](recipes/delayed-work.md).

If you already have a brief and prototype, the [design guide](GUIDE.md) shows how to turn a user interaction into a decision a team can implement and review.

## What we learned while designing applications

**A tidy diagram can hide more work.** In an early design we introduced extra components to shield the rest of the application from internal details. We counted the calls inside those boundaries too. We had added handoffs to do the same work. We now ask whether an existing component can own the public operation and keep its rules private.

**Concepts and components answer different questions.** A concept describes what should happen. A component owns a decision or effect in a particular application. One component can use several concepts. The same concept can appear in several components. We use hierarchical component decomposition with encapsulation. That means grouping related decisions under one owner and exposing only the operations callers need. In the booking design, a caller asks for a hold. The caller never coordinates the clock, availability rules and storage itself.

**Who proposes a change? Who can commit it?** An assistant can classify a request, ask a follow-up question and propose a change. Giving it those tasks still leaves a decision about who may write the record. Naming that owner helps someone investigating a failure distinguish a poor recommendation from an invalid update.

Every [concept in the index](INDEX.md) has a short page and a full specification. Seven use an existing MIT-SDG design directly. The other 52 have local specifications, including 17 that build on a related design. See the [59 reuse decisions](REUSE.md) and [17 original source files and licenses](upstream/README.md).

**Reuse can stop at the idea.** Two applications can reuse the same behavior, reuse a recipe, or share an implementation. Each choice stands on its own. For instance, [Reservation](concepts/reservation.md) compares two existing models and links to a TypeScript example. A team using another language can keep the rule and choose its own implementation.

We judge a proposed simplification by following the same scenario at the same level of detail. Count internal calls as well as public ones. Ask which components must change when a rule changes and where a maintainer would investigate a failure. We use this comparison to challenge a design. We have yet to measure how much development time it saves across projects.

## Where the ideas come from

Daniel Jackson’s book [*The Essence of Software: Why Concepts Matter for Great Design*](https://essenceofsoftware.com/) is our starting point. His [MIT CSAIL introduction to concept design](https://concepts.csail.mit.edu/method) shows how to move from a troublesome situation to a reusable description of behavior.

| Work | What we took from it |
| --- | --- |
| Santiago Perez De Rosso and colleagues, [*Declarative Assembly of Web Applications from Predefined Concepts*](https://groups.csail.mit.edu/sdg/pubs/2019/onward19.pdf) | Look for existing concepts before inventing another one. The [Déjà Vu catalog](https://deja-vu-platform.com/catalog) shows this approach in practice. |
| Eagon Meng and Daniel Jackson, [*What You See Is What It Does*](https://arxiv.org/abs/2508.14511) | Make the connections between behaviors explicit so a reader can trace what an action triggers. Their approach uses independent concepts and synchronizations. Our recipes can also be implemented with ordinary calls inside a component. |
| Eagon Meng and colleagues, [*Making Software Meaningful*](https://arxiv.org/abs/2606.11051) | Agree on observable events across the brief, UI and implementation. A publication request and a revision actually becoming visible are different events. |
| Alcino Cunha, [*Verified LLM-Driven Synthesis for Concept Design*](https://arxiv.org/abs/2607.15718) | Use contrasting scenarios to expose missing decisions. Several designs can satisfy the same rule. The paper studies formal verification. Our walkthroughs are design examples. |

MoC is an independent project. We bring these ideas together with component ownership, hierarchical decomposition and encapsulation, comparisons across collections and a short reading path for agents. You can implement the examples in the stack you already use.

## Acknowledgements

We thank Daniel Jackson and the MIT Software Design Group for the concept design method, and Santiago Perez De Rosso and the Déjà Vu team for showing how a catalog of concepts can support application design.

Our recipes draw on the [Sync Engine Catalog](https://github.com/mit-sdg/sync-engine/tree/main/packages/catalog) by Barish Namazov and Eagon Meng. Alcino Cunha’s [formal model](https://github.com/alcinocunha/SoftwareConcepts/blob/87d3e6df6eb0af2509da15f2d9b194a6fe6f4489/Concepts/Reservation.md) helped us examine when a reserved resource becomes available again in [Reservation](concepts/reservation.md). We thank the Software Concept Design Forum community for the [Favorite](https://forum.essenceofsoftware.com/t/favorite-media-in-which-a-user-saves-item-for-later-review/30) discussion that helped us distinguish a private [Bookmark](concepts/bookmark.md) from a public vote.

See [sources and licenses](SOURCES.md) for the collections, tools and examples we consulted.

## Find a missing concept or contribute

Start with the [index](INDEX.md) or [machine-readable catalog](catalog.tsv). If a behavior is missing, check the [current source collections](SOURCES.md). Use the [guide](GUIDE.md) to adopt a full design, extend a partial match or document a distinct variant. A source comparison records what we examined. Entries without one make no claim of novelty.

[Suggest a change](CONTRIBUTING.md) · [Concept template](TEMPLATE.md) · [Browse sources](SOURCES.md) · [Read the guide](GUIDE.md)

## License

The [third-party specifications](upstream/README.md) keep their original Apache-2.0 or MIT terms. The following CC license covers our own material.

Our concepts, recipes, guides, catalog, diagrams, illustrations and worked design examples are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You can share and adapt them, including commercially. When sharing, credit the creators, link to the source and license, keep supplied notices and indicate any changes.

**Example credit for an adapted concept**

> Adapted from [Reservation](https://github.com/schulle01/made-of-concepts/blob/main/concepts/reservation.md) by Made of Concepts contributors, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Examples changed for ticket sales.

Using a concept alone does not impose a license on your software. We will publish our own example code under the [MIT License](https://opensource.org/license/mit), with a license file alongside the code. Linked code, papers and other third-party materials retain their own terms.
