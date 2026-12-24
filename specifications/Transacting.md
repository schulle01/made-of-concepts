# Transacting

## Purpose

Commit related changes as a group so a conflict on one participant cannot leave other changes visible.

## Principle

A clerk prepares a room claim and a matching booking while the room is free. Another clerk commits both first. The first clerk's expected room position is now stale. The transaction rolls back without adding a booking. Repeating it returns the same rollback.

## Types

```types
external Boundary
  The closed collection of records governed by one transaction owner.
external Key
  A record identity within that boundary.
external Value
  An immutable record value.
external Request
  One proposal, stable across retries.
opaque Plan
  Two immutable finite maps. The first maps observed keys to expected positions. The second maps a nonempty subset of those keys to replacement values. Equality compares both maps by key and value.
opaque Condition
  An immutable named test returning true or false on the proposed map of keys to values. Equality uses test identity. The same test on the same map always gives the same answer.
Outcome is COMMITTED or STALE or INVALID
  Whether the group committed, had stale reads or failed a consistency test.
```

## State

```state
a set of Records with
  a boundary Boundary
  a key Key
  a value Value
  a position Number
  unique boundary and key

a set of Results with
  a unique request Request
  a boundary Boundary
  a plan Plan
  a condition Condition
  an outcome Outcome

Rule: Every key starts absent at position 0. Each committed replacement advances that key by one, including a replacement with equal value.
Rule: A plan is current if every expected position matches its key in the boundary. Its proposed state replaces the specified values and keeps every other key unchanged.
Rule: The owner supplies the whole plan and consistency test. The test depends only on the proposed key and value map. Checks, result recording and all committed writes form one atomic decision.
Rule: Results are permanent. STALE and INVALID leave every record unchanged. A refusal changes nothing.
```

## Actions

```actions
commit(request: Request, boundary: Boundary, plan: Plan, condition: Condition) : returns (result: Result, outcome: Outcome)
  where request already identifies a result matching boundary, plan and condition
  then
    use the existing result and its outcome without applying the plan again
    returns result, outcome
  where request already identifies a result with other details
  then
    refuses REQUEST_CONFLICT "This request already identifies a different proposal."
  where request is new and plan is stale
  then
    record result for request, boundary, plan and condition with outcome STALE
    returns result, outcome
  where request is new and plan is current and the proposed state fails condition
  then
    record result for request, boundary, plan and condition with outcome INVALID
    returns result, outcome
  where request is new and plan is current and the proposed state satisfies condition
  then
    apply every replacement in boundary and advance each replaced key's position by one
    record result for request, boundary, plan and condition with outcome COMMITTED
    returns result, outcome
```

## Queries

```queries
_record(boundary: Boundary, key: Key) : optional (value: Value, position: Number)
  Return the current value and position. No row for an absent key or unknown boundary.

_result(request: Request) : optional (boundary: Boundary, plan: Plan, condition: Condition, outcome: Outcome)
  Return the proposal and final outcome. No row for an unknown request.

_records(boundary: Boundary) : many (key: Key, value: Value, position: Number)
  Return all records for the boundary in ascending key identity order. No rows for an empty or unknown boundary.
```
