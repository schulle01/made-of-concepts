# Read Model · Lesemodell

Present a view tailored to a question without changing the underlying facts.

**State.** Source references, projection rules, effective time and visible fields.

**Actions and principle.** Read the relevant facts, derive a view for a chosen date and rebuild it when the basis changes.

**Rule and variations.** A derived view cannot silently become the authoritative record. Products choose how current it must be and how to flag gaps.

**Rebuilding a view.** A trail gives events a position. Save the last applied position per trail with the view. If the next position is missing, expose the gap before claiming the view is current. Replaying a known position must not add its effect twice. See [Auditing](../upstream/sync-engine/Auditing.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
