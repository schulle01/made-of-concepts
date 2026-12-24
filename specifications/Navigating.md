# Navigating

## Purpose

Let someone move and return without losing orientation or focusing a control that is no longer reachable.

## Principle

Kim advances focus to the second row in a list and opens that product. A focus move selects the next detail control. The product disappears from the list. On return, Kim sees the list with focus on its first remaining control. A repeated back request cannot move any further.

## Types

```types
external Session
  One independent navigation history.
external Place
  A destination with stable identity.
external Control
  A focusable element within one place.
opaque Map
  A snapshot of reachable places with one home, directed links between places and an ordered list of distinct controls per place.
opaque Move
  Exactly one of following a link to a named destination, advancing focus or returning.
```

## State

```state
a set of Journeys with
  a unique session Session
  a place Place
  an optional focus Control
  an optional origin Place
  an optional anchor Control
  a position Number

Rule: Stored places and controls identify the last move and its optional return point. An anchor requires an origin.
Rule: Resolve any point against the supplied map by using home if its place vanished. Keep its control if reachable there, otherwise use the first control or none for an empty list.
Rule: Following requires a link from the resolved current place to the named destination. Advancing requires a control immediately after the resolved focus in that place. Returning requires an origin.
Rule: Checks and changes are atomic. Refusal changes nothing.
```

## Actions

```actions
start(session: Session, map: Map) : returns (journey: Journey)
  where session already has a journey
  then
    refuses ALREADY_STARTED "Read the current point."
  where session has no journey
  then
    create a journey at home with its first control if any, no return point and position zero
    returns journey

move(journey: Journey, expected: Number, map: Map, request: Move) : returns (position: Number)
  where journey is unknown
  then
    refuses UNKNOWN_JOURNEY "Start navigation first."
  where journey is known and expected differs from its position
  then
    refuses STALE_MOVE "Read the current position."
  where journey is known and expected matches and the requested move is unavailable
  then
    refuses UNREACHABLE "This move is unavailable from the current point."
  where journey is known and expected matches and the requested move is available
  then
    on following, save the resolved point as origin and anchor and enter the destination with its first control if any
    on advancing, use the resolved place and its next control and keep the return point
    on returning, use the resolved return point and clear origin and anchor
    advance the position by one
    returns position
```

## Queries

```queries
_current(session: Session, map: Map) : optional (journey: Journey, position: Number, place: Place, focus?: Control, origin?: Place, anchor?: Control)
  Return the current point and any return point resolved against map, with the position. Omit absent controls. No row for an unknown session.
```
