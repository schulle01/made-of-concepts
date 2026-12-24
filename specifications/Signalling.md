# Signalling

## Purpose

Make a due wake-up available to its target even after a late clock check or a lost delivery, without creating a second signal for the same occurrence.

## Principle

A kitchen sets a timer for noon. At 12:03 a clock check makes a signal available. The cook misses the first delivery and sees the same signal on the next check. Acknowledgement clears it. A timer cancelled before the check never produces a signal.

## Types

```types
external Occurrence
  One intended wake-up, distinct from any replacement.
external Target
  The component responsible for handling the signal.
Status is ARMED or CANCELLED or PENDING or ACKNOWLEDGED
  Waiting, stopped before firing, awaiting receipt or acknowledged.
```

## State

```state
a seq of Timers with
  a unique occurrence Occurrence
  a target Target
  a dueAt DateTime
  a status Status
  an optional firedAt DateTime

Rule: Target and dueAt are fixed. FiredAt exists exactly for PENDING and ACKNOWLEDGED timers and is at or after dueAt.
Rule: A timer is its own signal identity. Cancellation and acknowledgement are final. Actions check and change state atomically. Refusals change nothing.
```

## Actions

```actions
arm(occurrence: Occurrence, target: Target, dueAt: DateTime) : returns (timer: Timer)
  where occurrence is new
  then
    append timer with occurrence, target, dueAt, status ARMED and no firedAt
    returns timer
  where occurrence identifies a timer with matching target and dueAt
  then
    bind timer to that timer
    returns timer
  where occurrence identifies a timer with different target or dueAt
  then
    refuses TIMER_CONFLICT "Use a fresh occurrence for a different wake-up."

cancel(timer: Timer) : returns (timer: Timer)
  where timer is unknown
  then
    refuses UNKNOWN_TIMER "There is no such timer."
  where timer is known and its status is either ARMED or CANCELLED
  then
    set status to CANCELLED
    returns timer
  where timer is known and its status is either PENDING or ACKNOWLEDGED
  then
    refuses ALREADY_FIRED "The signal has already been made available."

tick(now: DateTime) : returns (fired: Number)
  where true
  then
    set status to PENDING and firedAt to now for all ARMED timers due at or before now
    bind fired to the number changed, zero if none
    returns fired

acknowledge(timer: Timer, target: Target) : returns (timer: Timer)
  where timer is unknown or has a different target
  then
    refuses WRONG_TARGET "This timer does not belong to that target."
  where timer belongs to target and its status is either ARMED or CANCELLED
  then
    refuses NO_SIGNAL "This timer has not fired."
  where timer belongs to target and its status is either PENDING or ACKNOWLEDGED
  then
    set status to ACKNOWLEDGED
    returns timer
```

## Queries

```queries
_get(occurrence: Occurrence) : optional (timer: Timer, target: Target, dueAt: DateTime, status: Status, firedAt?: DateTime)
  Returns the timer and its state with firedAt only after firing. No row for an unknown occurrence.

_pending(target: Target) : many (timer: Timer, occurrence: Occurrence, dueAt: DateTime)
  Returns pending signals for target in ascending due time, breaking ties by arming order. No rows when none are pending.
```
