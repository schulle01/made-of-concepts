# Citing

## Purpose

Let a reviewer trace a claim to the passage actually checked, even after the source changes or a check report arrives twice.

## Principle

A reviewer checks paragraph 4 of the March policy for a claim about refunds. The report arrives twice and occupies position 1 once. A report using the same event for paragraph 5 is refused. When the April policy appears, the reviewer can still read the March quotation.

## Types

```types
external Trail
  One ordered history of checks.
external Event
  One check within a trail, stable across repeated reports.
external Actor
  The person or service that checked the source.
external Claim
  One fixed statement under review.
external Source
  A stable source identity across versions.
external Version
  One immutable edition of the source.
```

## State

```state
a set of Citations with
  a trail Trail
  an event Event
  an actor Actor
  a claim Claim
  a source Source
  a version Version
  a location String
  a passage String
  an observedAt DateTime
  a position Number
  unique trail and event
  unique trail and position

Rule: The checker supplies the exact passage and location in the identified version at observation time. The citation preserves that report without judging the claim.
Rule: Citations are permanent. Positions run from 1 without gaps in acceptance order per trail. Matching and appending are atomic. A refusal changes nothing.
```

## Actions

```actions
cite(trail: Trail, event: Event, actor: Actor, claim: Claim, source: Source, version: Version, location: String, passage: String, observedAt: DateTime) : returns (citation: Citation, position: Number)
  where trail and event already identify a citation matching all inputs
  then
    use that citation and its original position
    returns citation, position
  where trail and event already identify a citation with different details
  then
    refuses EVENT_CONFLICT "This check already has different evidence."
  where the event is new to trail and at least one of location and passage is blank
  then
    refuses MISSING_PASSAGE "Provide both a location and a passage."
  where the event is new to trail and both location and passage are nonblank
  then
    append citation with the supplied details at the next position in trail
    returns citation, position
```

## Queries

```queries
_check(trail: Trail, event: Event) : optional (actor: Actor, claim: Claim, source: Source, version: Version, location: String, passage: String, observedAt: DateTime, position: Number)
  Return the recorded details and position. No row for an unknown pair.

_support(trail: Trail, claim: Claim) : many (event: Event, position: Number, source: Source, version: Version, location: String, passage: String)
  Return all citations for claim in trail in ascending position order. No rows without matching checks.
```
