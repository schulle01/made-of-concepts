# SavingRecords

## Purpose

Give a domain owner a stable way to load and save whole records so competing edits cannot silently replace each other.

## Principle

Two editors load revision 1 of a timetable for the same owner. One saves revision 2. The other submits against 1 and gets a conflict. The owner reloads revision 2. An authorized retry of the successful request returns revision 2 without a further save.

## Types

```types
external Owner
  The domain responsible for a record.
external Key
  A stable record identity within the owner's domain.
external Content
  One immutable whole record.
external Request
  A distinct save request, stable across retries.
```

## State

```state
a set of Saves with
  a unique request Request
  an owner Owner
  a key Key
  a content Content
  a position Number
  unique owner and key and position

Rule: A record belongs to one owner and key pair. Positions start at 1 per pair and increase by one. The latest save supplies the current content.
Rule: A request's expected position is its saved position minus 1. Position 0 means no saved record.
Rule: The caller supplies authority for this pair at the instant of saving. The owner controls access to reads. Saves are permanent. Checks and changes are atomic. A refusal changes nothing.
```

## Actions

```actions
save(owner: Owner, key: Key, request: Request, expected: Number, content: Content, authorized: Flag) : returns (revision: Save)
  where authorized is false
  then
    refuses FORBIDDEN "This owner has not authorized the save."
  where authorized is true and request identifies a save matching owner, key, expected and content
  then
    use the original save unchanged as revision
    returns revision
  where authorized is true and request identifies a save with different details
  then
    refuses REQUEST_CONFLICT "This request already identifies another save."
  where authorized is true and request is new and expected differs from the current position for owner and key
  then
    refuses STALE_RECORD "Reload the record before proposing a new save."
  where authorized is true and request is new and expected equals the current position for owner and key
  then
    append revision for owner, key, request and content at position expected plus 1
    returns revision
```

## Queries

```queries
_load(owner: Owner, key: Key) : optional (revision: Save, position: Number, content: Content)
  Return the latest revision and content for this pair. No row before its first save.

_receipt(owner: Owner, request: Request) : optional (key: Key, revision: Save, position: Number, content: Content)
  Return the original save for this owner and request. No row for an unknown request or another owner's request.
```
