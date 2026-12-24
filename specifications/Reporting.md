# Reporting

## Purpose

Summarize a defined population at a cutoff without counting repeated results twice or hiding unresolved cases in a success total.

## Principle

A dispatcher lists three parcels for the morning round. Two copies of one receipt count as one success. A damaged parcel counts as a failure. The report stays incomplete until the dispatcher records the last parcel as open. The reader sees one case in each group and can inspect the two exceptions.

## Types

```types
external Round
  One reporting run with a fixed population and period.
opaque CaseList
  A finite ordered sequence of Case values compared position by position.
external Case
  A distinct member of that population.
external Source
  An immutable reference to the result or observation supporting one disposition.
Status is SUCCESS or FAILED or OPEN
  The confirmed outcome or lack of a final outcome at the cutoff.
```

## State

```state
a set of Reports with
  a unique round Round
  a start DateTime
  a cutoff DateTime
  a population seq of Case
a set of Results with
  a report Report
  a member Case
  a status Status
  a source Source
  unique report and member

Rule: Each report covers the interval after start through cutoff. Its population is ordered and has no duplicates.
Rule: A result belongs to a listed member and represents that member at cutoff. Reports and results are permanent.
Rule: Actions check and change state atomically. Refusals change nothing.
```

## Actions

```actions
define(round: Round, start: DateTime, cutoff: DateTime, population: CaseList) : returns (report: Report)
  where round already has a report with the same interval and population sequence
  then
    bind report to that report
    returns report
  where round already has a report with a different interval or population sequence
  then
    refuses SCOPE_CONFLICT "This round already has a different scope."
  where round is new and either start is at or after cutoff or population repeats a member
  then
    refuses INVALID_SCOPE "Supply an increasing interval and distinct members."
  where round is new and start precedes cutoff and population has distinct members
  then
    create report with round, start, cutoff and population
    returns report

collect(report: Report, member: Case, status: Status, source: Source) : returns (result: Result)
  where report is unknown or member is outside its population
  then
    refuses OUTSIDE_SCOPE "This report does not include that case."
  where member belongs to report and its result matches status and source
  then
    bind result to that result
    returns result
  where member belongs to report and its result differs in status or source
  then
    refuses RESULT_CONFLICT "This case already has a different result."
  where member belongs to report and has no result in it
  then
    create result for report and member with status and source
    returns result
```

## Queries

```queries
_totals(round: Round) : optional (report: Report, start: DateTime, cutoff: DateTime, successful: Number, failed: Number, open: Number, missing: Number)
  Returns the interval and counts of members with each recorded status and without a result. All counts are zero for an empty population. No row for an unknown round.

_cases(report: Report) : many (member: Case, status?: Status, source?: Source)
  Returns each member in population order, with status and source only when recorded. No rows for an unknown report or an empty population.
```
