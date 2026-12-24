# Scheduling

## Purpose

Keep a distinct due occurrence for each elapsed period so that downtime neither drops work nor creates duplicate obligations.

## Principle

A caretaker plans checks at noon on three consecutive days. The building is closed on the first two days. At noon on the third day the caretaker checks the schedule and finds three due periods, two late. A second check at the same instant adds none.

## Types

```types
external Work
  A fixed definition of the intended work.
external Plan
  One calendar for that work, with a new identity for a replacement.
external Period
  A distinct period identity within a calendar.
opaque Calendar
  A finite ordered list of periods with their due instants. Equality compares both period identities and instants.
```

## State

```state
a set of Schedules with
  a unique plan Plan
  a work Work
  a zone String
  a calendar Calendar
  an optional checkedThrough DateTime
a set of Occurrences with
  a schedule Schedule
  a period Period
  a dueAt DateTime
  a noticedAt DateTime
  unique schedule and period

Rule: Each plan has a fixed time zone and distinct periods in strictly increasing order of due instant.
Rule: A schedule has one occurrence for every period due at or before checkedThrough and none otherwise. Before the first check it has none.
Rule: Occurrences are permanent. Checks and changes are atomic. Refusals change nothing.
```

## Actions

```actions
planWork(plan: Plan, work: Work, zone: String, calendar: Calendar) : returns (schedule: Schedule)
  where plan has a schedule with identical work, zone and calendar
  then
    bind schedule to that schedule
    returns schedule
  where plan has a schedule with different work, zone or calendar
  then
    refuses PLAN_CONFLICT "This plan already has a different calendar or work definition."
  where plan is new and either zone is blank or calendar is empty, repeats a period or lacks strictly increasing due instants
  then
    refuses INVALID_CALENDAR "Supply a zone and distinct periods in increasing due order."
  where plan is new and zone is nonblank and calendar is nonempty with distinct periods and strictly increasing due instants
  then
    create schedule with plan, work, zone and calendar and no checkedThrough
    returns schedule

check(schedule: Schedule, now: DateTime) : returns (added: Number)
  where schedule is unknown
  then
    refuses UNKNOWN_SCHEDULE "Plan the work first."
  where schedule is known and checkedThrough exists and now is at or before it
  then
    bind added to zero
    returns added
  where schedule is known and either checkedThrough is absent or now is later than checkedThrough
  then
    create an occurrence for each unrecorded period due at or before now with its due instant as dueAt and now as noticedAt
    set checkedThrough to now and bind added to the number created
    returns added
```

## Queries

```queries
_next(plan: Plan) : optional (schedule: Schedule, work: Work, zone: String, checkedThrough?: DateTime, period?: Period, dueAt?: DateTime)
  Returns the schedule and first period without an occurrence with its due instant. Omits period and dueAt when exhausted and checkedThrough before any check. No row for an unknown plan.

_due(schedule: Schedule) : many (period: Period, dueAt: DateTime, noticedAt: DateTime, late: Flag)
  Returns all due occurrences in ascending due order. Late is true exactly when noticedAt exceeds dueAt. No rows for an unknown schedule or one without occurrences.
```
