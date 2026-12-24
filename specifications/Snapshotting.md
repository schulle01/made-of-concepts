# Snapshotting

## Purpose

Make a collection available for comparison with its observed scope and coverage so an omission from partial data cannot pass for absence.

## Principle

A surveyor supplies a partial list of district shops for Monday. An analyst finds no entry for the bakery and gets UNKNOWN. The surveyor supplies a complete list for Tuesday. The bakery is absent from that list. Monday's answer remains unknown.

## Types

```types
external Collection
  A continuing subject of observation.
external Scope
  The exact population examined.
external Member
  One identity in a population.
opaque Roster
  An immutable finite set of observed member identities for one scope and date. Equality compares membership, ignoring order.
external Edition
  One delivery of an observation, stable across retries.
Coverage is PARTIAL or COMPLETE
  Whether the observation covers the whole declared population.
Finding is PRESENT or ABSENT or UNKNOWN
  Membership within the stated scope on the observation date.
```

## State

```state
a set of Snapshots with
  a unique edition Edition
  a collection Collection
  a scope Scope
  a date Date
  a roster Roster
  a coverage Coverage

Rule: The collector supplies a roster and coverage for the same scope and date. A complete roster includes every observed member of the population.
Rule: A snapshot is permanently available with its original coverage. Registration checks edition and adds the snapshot atomically. A refusal changes nothing.
```

## Actions

```actions
share(edition: Edition, collection: Collection, scope: Scope, date: Date, roster: Roster, coverage: Coverage) : returns (snapshot: Snapshot)
  where edition already identifies a snapshot with all these details
  then
    use the existing snapshot unchanged
    returns snapshot
  where edition already identifies a snapshot with any different detail
  then
    refuses EDITION_CONFLICT "Use a fresh edition for a different observation."
  where edition is new
  then
    create snapshot with edition, collection, scope, date, roster and coverage together
    returns snapshot
```

## Queries

```queries
_snapshot(edition: Edition) : optional (collection: Collection, scope: Scope, date: Date, roster: Roster, coverage: Coverage)
  Return the supplied observation and coverage. No row for an unknown edition.

_membership(edition: Edition, member: Member) : optional (finding: Finding)
  No row for an unknown edition. Return PRESENT if the roster contains member.
  Otherwise return ABSENT for COMPLETE coverage and UNKNOWN for PARTIAL coverage, within the declared scope only.

_series(collection: Collection, scope: Scope) : many (edition: Edition, date: Date, coverage: Coverage)
  Return snapshots for this collection and scope by ascending date then ascending edition identity. No rows if none.
```
