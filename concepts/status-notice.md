# Status Notice · Statushinweis

Draw attention to a condition that changes how information should be read.

**State.** Affected item, observed condition, basis, visibility and resolution.

**Actions and principle.** Detect a condition, attach a dated notice and update or clear it once the evidence changes.

**Rule and variations.** The message must stay within the evidence. Products choose severity, audience and acknowledgement.

**Acknowledgement required.** Use [Alerting](../upstream/sync-engine/Alerting.md) for this variant. The same recipient and cause identify one alert. A repeat for the same subject returns it. Reusing the cause for a different subject fails. Only the recipient can acknowledge the open alert. Closing sets `open` to false. A replay of that cause does not reopen it.

**Application choices.** A stale-data banner can disappear when a fresh check succeeds. Acknowledging a warning records that someone saw it. The data may still be stale.

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
