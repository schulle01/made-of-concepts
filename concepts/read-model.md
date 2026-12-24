# Read Model · Lesemodell

Present a view tailored to a question without changing the underlying facts.

[Full specification](../specifications/Projecting.md)

**Principle.** A clerk wants the number of open cases on Friday. The view receives positions 1 and 3. It shows the count through 1 and flags the missing position. When 2 arrives, the view includes all three. Replaying 3 leaves the count unchanged.

**Variations.** Choose visible fields, effective date and how much lag is acceptable. This variant sums changes from a zero starting count through one date. A different question needs a fresh projection rule.

**Composition.** The source owner supplies immutable events and the known end of each trail. The view owner applies each position once and reports gaps up to that end. After an uncertain delivery, repeat `receive` with the exact event. Its recorded position may still be beyond a gap. A conflicting event at that position is refused. Rebuild from the authoritative trail for a new date or rule.

**Another use.** A warehouse projects the stock change through month end. A late shipment entry fills a gap without changing the source ledger.

**References.** [Auditing](../upstream/sync-engine/Auditing.md) supplies ordered events. This extension tracks the applied prefix and makes omissions visible. See the [reuse decision](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
