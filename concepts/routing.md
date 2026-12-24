# Routing · Routing

Direct a request through a path allowed for its purpose.

[Full specification](../specifications/Routing.md)

**Principle.** A confidential request can use two internal relays. The first is unavailable. The second may take over. If both fail, the router reports failure even when a public relay is free.

**Variations.** Choose priorities, cost limits and isolation boundaries. This design tries each permitted path at most once. Repeating a path needs a rule for distinguishing attempts.

**Composition.** The policy owner supplies the ordered paths allowed for this request and rechecks [authorization](authorization.md) before forwarding. The dispatcher forwards once per selection. It must [reconcile](reconciliation.md) an uncertain handoff before ruling out a path. The destination owns the effect and deduplicates by request across paths.

**Another use.** A courier carrying chilled samples can switch from one refrigerated van to another. An ordinary van remains outside the permitted list.

**References.** The reviewed designs leave open how a fallback preserves the original constraints. Here a failed route narrows the choices for the same destination. See [Reuse decisions](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
