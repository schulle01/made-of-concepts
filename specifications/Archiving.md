# Archiving

## Purpose

Keep inactive items retrievable under their original identities while preventing a delayed reopening from undoing a later archive.

## Principle

A librarian archives project P and its remaining tasks at change 1. The archive lists P. She reopens P at change 2 and archives it again at change 3. A colleague trying to reopen change 1 gets a refusal. P stays archived.

## Types

```types
external Item
  One stable identity supplied by its content owner.
external Work
  A reference to the owner's fixed list of affected work for this transition, possibly empty.
Status is ACTIVE or ARCHIVED
  Whether the item belongs in active work.
```

## State

```state
a set of Changes with
  an item Item
  a position Number
  a status Status
  a work Work
  a time DateTime
  unique item and position

Rule: An item starts ACTIVE at position 0. Its immutable changes alternate ARCHIVED and ACTIVE from position 1 without gaps.
Rule: The owner supplies the current retention fact, affected work and transition time at the decision. Retention and content belong to the owner.
Rule: Each change checks the latest position and appends atomically. A refusal changes nothing.
```

## Actions

```actions
move(item: Item, expected: Number, status: Status, retained: Flag, work: Work, at: DateTime) : returns (change: Change)
  where expected differs from the current position of item
  then
    refuses STALE_POSITION "Read the latest change before moving this item."
  where expected is current and retained is false
  then
    refuses NOT_RETAINED "The owner no longer retains this item."
  where expected is current and retained is true and status equals the current status of item
  then
    refuses SAME_STATUS "This item already has that status."
  where expected is current and retained is true and status differs from the current status of item
  then
    append change for item at position expected plus 1 with status, work and time at
    returns change
```

## Queries

```queries
_status(item: Item) : one (status: Status, position: Number)
  Return the latest status and position, or ACTIVE and 0 without changes. This says nothing about retention.

_archive() : many (item: Item, position: Number, time: DateTime, work: Work)
  Return the latest change per item where its status is ARCHIVED, newest time first with ties by ascending item identity. No rows if none.

_history(item: Item) : many (position: Number, status: Status, time: DateTime, work: Work)
  Return all changes for item in ascending position order. No rows before the first move.
```
