# Detail View · Detailansicht

Inspect one item while retaining its surrounding context.

[Full specification](../specifications/Inspecting.md)

**Principle.** A reader opens a row from a filtered list. The row disappears before its details load. The panel reports the missing item. Closing it restores the original list context.

**Variations.** Choose which details and actions to expose. This variant fixes the requested fields on opening. A live panel that follows a changing selection needs a new inspection for each target.

**Composition.** [Selection](selection.md) supplies the item's identity at opening. The record owner supplies a current, authorized lookup at display time. Detail View checks the identity before projecting fields. After a lost open or close reply, inspect the active panel. [Navigation](navigation.md) restores focus and handles a missing row.

**Another use.** A dispatcher opens a delivery from a filtered map. If the delivery vanishes, closing its empty panel returns to the same map area.

**References.** [Selecting](../upstream/sync-engine/Selecting.md) identifies a current item. Inspection also preserves a return context and suppresses details for a missing or mismatched lookup. See [reuse decisions](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
