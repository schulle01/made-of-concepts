# Projecting

## Purpose

Answer a dated question from ordered facts without counting repeated events twice or presenting a broken sequence as complete.

## Principle

A clerk starts a Friday case count at zero. Position 1 adds two open cases. Position 3 closes one. The view shows two and flags position 2 as missing. Position 2 adds one case, so the count through 3 is two. A repeat of 3 leaves it unchanged.

## Types

```types
external Trail
  One authoritative sequence with positions starting at 1.
external View
  One question about a trail at a fixed date.
external Event
  One immutable source fact.
opaque Measure
  A named, immutable rule taking an event and returning a signed number, including zero for irrelevant facts. Equal rules have the same identity and always yield the same contribution for the same event.
```

## State

```state
a set of Projections with
  a unique view View
  a trail Trail
  a measure Measure
  a date Date
  a last Number
  a total Number

a set of Facts with
  a trail Trail
  a position Number
  an event Event
  an effective Date
  unique trail and position
  unique trail and event

Rule: Facts are permanent copies. The source supplies each event's position and effective date. Positions are positive whole numbers.
Rule: Last is the length of the uninterrupted prefix of facts for the trail. Total sums the measure over that prefix for facts effective on or before date.
Rule: Rebuilding uses the same prefix rule from zero. Registration and refresh are atomic with respect to fact delivery. A refusal changes nothing.
```

## Actions

```actions
build(view: View, trail: Trail, measure: Measure, date: Date) : returns (projection: Projection)
  where view already has these exact settings
  then
    use the existing projection unchanged
    returns projection
  where view already has different settings
  then
    refuses VIEW_CONFLICT "Use a fresh view for a different question."
  where view is new
  then
    create projection with the supplied settings, last and total computed from the current facts
    returns projection

receive(trail: Trail, position: Number, event: Event, effective: Date) : returns (fact: Fact)
  where position is not a positive whole number
  then
    refuses INVALID_POSITION "Use a positive whole trail position."
  where position is valid and an exact matching fact exists
  then
    use the existing fact without counting it again
    returns fact
  where position is valid and no exact match exists and trail already has at least one of this position and this event
  then
    refuses FACT_CONFLICT "The position or event has different details."
  where position is valid and neither position nor event occurs in trail
  then
    add fact with the supplied details and recompute last and total for every projection of trail
    returns fact
```

## Queries

```queries
_view(view: View, through: Number) : optional (trail: Trail, measure: Measure, date: Date, last: Number, total: Number, missing?: Number)
  Return the current projection. No row for an unknown view.
  Take the highest received position for the trail, or zero for an empty trail. Use the greater of that number and through as the bound.
  If last is below that bound, return last plus 1 as the first missing position. Otherwise omit missing.

_basis(view: View) : many (position: Number, event: Event, effective: Date)
  Return the prefix through last in ascending position order, including facts outside the effective date. No rows for an unknown view or empty prefix.
```
