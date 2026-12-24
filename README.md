# Made of Concepts

An open, technology-independent knowledge base for concept-driven software design.

**Discover. Compose. Build.**

How can two readers book the last study room without getting a double booking? What happens if a confirmation arrives after a hold expires? Start with a question about behavior. Follow it from a reusable concept to a concrete design decision.

[59 concepts](INDEX.md) · [5 recipes](recipes/README.md) · [Design guide](GUIDE.md) · [Agent guide](AGENTS.md) · [Source collections](SOURCES.md)

## What are you designing?

| Question | Start with | See it in context |
| --- | --- | --- |
| Who gets the last available place? | [Reservation](concepts/reservation.md) | [Time-limited holds](recipes/time-limited-holds.md) |
| Where does a delayed result belong after the user switches projects? | [Job Binding](concepts/job-binding.md) | [Delayed work](recipes/delayed-work.md) |
| Which approved revision can readers see? | [Publication](concepts/publication.md) | [Controlled publication](recipes/controlled-publication.md) |
| An item vanished from a feed. Has it actually been removed? | [Reconciliation](concepts/reconciliation.md) | [Scheduled imports](recipes/scheduled-imports.md) |
| Can a user undo removal before a deadline? | [Deletion](concepts/deletion.md) | [Recoverable deletion](recipes/recoverable-deletion.md) |

## From a request to an architecture

[Design a study room booking system](examples/study-rooms.md). Follow two competing requests through one public booking interface, two internal responsibilities and a shared decision about availability. See which choices change when time slots become arbitrary intervals.

A **concept** explains one behavior that can be useful in different products. A **recipe** shows how several behaviors work together. An **application design** names the components that own those decisions. Several concepts can live in the same component.

## Use it in your project

Search by outcome or German term in the [index](INDEX.md). Link matching entries from your design and describe just the local choices. When a behavior is missing, check the [current external collections](SOURCES.md) before writing another description. You can use the designs without installing a package.

This independent collection draws on Daniel Jackson’s [concept design](https://concepts.csail.mit.edu/). Source comparisons explain where an existing model fits or differs. Linked implementations illustrate specific choices.

[Contribute a comparison, concept or recipe](CONTRIBUTING.md)
