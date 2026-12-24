# Inspecting

## Purpose

Show details for the chosen item while preserving the original browsing context. A delayed lookup must never substitute a different item.

## Principle

A clerk opens order 8 from a filtered queue. The lookup reports that order 8 is unavailable. The clerk sees an unavailable message. A cached result for order 9 yields no display. Closing the panel gives the clerk the original queue and row.

## Types

```types
external Panel
  A browsing surface with space for one inspection.
external Item
  A stable record identity.
opaque Context
  The originating view, filters and return point.
opaque Fields
  An ordered list of distinct field names requested for display.
opaque Lookup
  An item identity and either an unavailable indication or a mapping from readable field names to values.
opaque Details
  An ordered sequence of field names with a value or a missing indication for each.
external Visit
  A fresh identity for each intentional opening.
```

## State

```state
a set of Inspections with
  a unique visit Visit
  a panel Panel
  an item Item
  a context Context
  a fields Fields

a set of Open Inspections with
  unique panel

Rule: A visit permanently identifies one opening. Closing ends open membership without changing its return context.
Rule: A lookup is usable only for its named item. The caller supplies current availability and readable fields at display time.
Rule: Checks and changes are atomic. Refusal changes nothing.
```

## Actions

```actions
open(visit: Visit, panel: Panel, item: Item, context: Context, fields: Fields) : returns (inspection: Inspection)
  where visit exists and all other inputs match its opening
  then
    use that inspection
    returns inspection
  where visit exists and any other input differs
  then
    refuses VISIT_CONFLICT "Use a new visit for a different opening."
  where visit is new and panel already has an open inspection
  then
    refuses PANEL_BUSY "Close the current inspection first."
  where visit is new and panel has no open inspection
  then
    create an open inspection with the supplied values
    returns inspection

close(inspection: Inspection) : returns (context: Context)
  where inspection is unknown
  then
    refuses UNKNOWN_INSPECTION "This inspection never opened."
  where inspection is open
  then
    end its open membership
    use its context
    returns context
  where inspection is known and closed
  then
    use its context
    returns context
```

## Queries

```queries
_active(panel: Panel) : optional (inspection: Inspection, item: Item, context: Context)
  Return the open inspection and its selected item and context. No row for an empty or unknown panel.

_display(inspection: Inspection, lookup: Lookup) : optional (item: Item, available: Flag, details?: Details)
  Return no row for a closed or unknown inspection or a lookup for another item.
  For a matching unavailable lookup return the item and false without details.
  Otherwise return the item, true and only its requested fields in their specified order.
```
