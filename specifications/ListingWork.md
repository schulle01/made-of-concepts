# ListingWork

## Purpose

Keep unsettled work visible and selectable without treating attention, selection or a reminder acknowledgement as completion.

## Principle

A repair desk lists a bicycle awaiting a part and another ready for inspection. The mechanic selects the second and records progress. A colleague using the earlier view cannot overwrite that update. Both bicycles stay visible until the desk confirms pickup of the second.

## Types

```types
external Item
  One outstanding matter, with a fresh identity for new work.
Disposition is OPEN or SETTLED or WITHDRAWN
  Awaiting action, completed or removed by the owner.
```

## State

```state
a seq of Entries with
  a unique item Item
  a priority Number
  a revision Number
  a progress String
  an eligible Flag
  a disposition Disposition

Rule: Priority is fixed. Revisions start at 1 and increase by one on every accepted update. Entries remain after closure.
Rule: Only OPEN entries can be eligible. A final disposition cannot change. Actions check and change state atomically. Refusals change nothing.
```

## Actions

```actions
add(item: Item, priority: Number, eligible: Flag) : returns (entry: Entry)
  where item already has an entry with this priority, regardless of eligibility
  then
    bind entry to that entry
    returns entry
  where item already has an entry with a different priority
  then
    refuses PRIORITY_CONFLICT "This item already has a fixed priority."
  where item is new
  then
    append entry with item, priority, eligible, revision 1, empty progress and disposition OPEN
    returns entry

update(item: Item, expected: Number, progress: String, eligible: Flag, disposition: Disposition) : returns (revision: Number)
  where item is unknown
  then
    refuses UNKNOWN_ITEM "Add the item first."
  where item is known and expected differs from its current revision
  then
    refuses STALE_VIEW "Read the current entry before updating."
  where expected matches and the entry is closed
  then
    refuses CLOSED "This item has a final disposition."
  where expected matches and the entry is open and eligible is true and disposition is either SETTLED or WITHDRAWN
  then
    refuses INVALID_ELIGIBILITY "A closed item cannot be eligible."
  where expected matches and the entry is open and either disposition is OPEN or eligible is false
  then
    replace progress, eligible and disposition together and increment revision
    bind revision to the new revision
    returns revision
```

## Queries

```queries
_open() : many (item: Item, priority: Number, revision: Number, progress: String, eligible: Flag)
  Returns all OPEN entries by descending priority, breaking ties by insertion order. No rows when none are open.

_select(item: Item) : optional (revision: Number, progress: String)
  Returns the current revision and progress for an eligible open item without changing it. No row for an unknown, ineligible or closed item.

_get(item: Item) : optional (revision: Number, progress: String, disposition: Disposition, eligible: Flag)
  Returns the current facts even after closure. No row for an unknown item.
```
