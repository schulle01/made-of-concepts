# Status Notice · Statushinweis

Draw attention to a condition that changes how information should be read.

[Full specification](../upstream/sync-engine/Alerting.md)

**Principle.** A stale-data warning reaches one recipient. Repeating the cause for the same recipient and subject returns the same warning. A different subject conflicts. Only the recipient may acknowledge it. This sets `open` to false. Repeating that cause cannot reopen it.

**Variations.** Choose the severity, audience and acknowledgement policy. A banner that clears on fresh evidence follows a different rule from an addressed alert.

**Composition.** The source owner dates and scopes the condition using [freshness evidence](freshness-evidence.md). Acknowledgement establishes that someone saw the notice. The underlying condition can still hold. Give a new occurrence its own cause.

**Another use.** A delayed shipment triggers an alert for a dispatcher. Acknowledging the delay closes the alert while the shipment remains late.

**References.** Adopted for addressed alerts. See the [original specification and license](../upstream/README.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
