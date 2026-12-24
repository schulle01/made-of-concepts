# Bookmarking

## Purpose

Let someone return to a saved place without altering its target or gaining access to it.

## Principle

Sam saves an article at paragraph four. The publisher later limits access. Sam can still retrieve the shortcut, but the reader reports the restriction. Sam removes the shortcut and saves a fresh one. A delayed removal of the first leaves the new mark intact.

## Types

```types
external Owner
  The person or collection holding a shortcut.
external Item
  A stable target reference, never reassigned.
opaque Place
  A position within an item or its beginning.
external Request
  A fresh identity for one save, reused on delivery retries.
```

## State

```state
a set of Marks with
  a unique request Request
  an owner Owner
  an item Item
  a place Place

a set of Active Marks with
  unique owner and item

Rule: A mark permanently identifies one save. Removal ends its active membership and retains the receipt.
Rule: A mark grants no access. Each check and change is atomic. Refusal changes nothing.
```

## Actions

```actions
save(request: Request, owner: Owner, item: Item, place: Place) : returns (mark: Mark)
  where request matches a mark and all other inputs match it
  then
    use that mark
    returns mark
  where request matches a mark but any other input differs
  then
    refuses REUSED_REQUEST "Use a fresh save request."
  where request is new and an active mark exists for owner and item
  then
    refuses ALREADY_SAVED "This item already has a shortcut."
  where request is new and no active mark exists for owner and item
  then
    create an active mark with the supplied values
    returns mark

remove(owner: Owner, mark: Mark) : returns (mark: Mark)
  where mark is unknown or belongs to another owner
  then
    refuses UNKNOWN_MARK "This shortcut is unavailable to this owner."
  where mark belongs to owner and is active
  then
    end its active membership
    returns mark
  where mark belongs to owner and is inactive
  then
    returns mark
```

## Queries

```queries
_follow(owner: Owner, mark: Mark) : optional (item: Item, place: Place)
  Return the target and position for this owner's active mark. No row for an unknown, foreign or removed mark.

_saved(owner: Owner, item: Item) : optional (mark: Mark, place: Place)
  Return the active shortcut for this pair. No row if none exists.
```
