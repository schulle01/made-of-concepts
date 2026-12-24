# ConfirmingFreshness

## Purpose

Show the last complete confirmation for a subject and scope so a recent attempt cannot make older information appear fresh.

## Principle

A monitor checks all prices at 9. The next check fails at 10. At 11 the monitor confirms the same list again. With a two-hour interval, the list is fresh until 13. A late report of the failure leaves the 11 confirmation intact.

## Types

```types
external Subject
  The information being checked.
external Scope
  The exact coverage required for a confirmation.
external Attempt
  One completed check, distinct from a later check of unchanged material.
Outcome is COMPLETE or PARTIAL or FAILED
  Whether the check confirmed the whole scope, part of it or nothing.
Freshness is UNCONFIRMED or FRESH or STALE
  Whether a complete confirmation exists and remains within the expected interval.
```

## State

```state
a set of Checks with
  a unique attempt Attempt
  a subject Subject
  a scope Scope
  a time DateTime
  an outcome Outcome

Rule: The checker supplies the completion time and coverage for that subject and scope. Only COMPLETE confirms it.
Rule: Checks remain immutable. For each subject and scope order by time then attempt identity, both ascending. Late reports retain their original time.
Rule: Registration is atomic. A refusal changes nothing.
```

## Actions

```actions
report(attempt: Attempt, subject: Subject, scope: Scope, at: DateTime, outcome: Outcome) : returns (check: Check)
  where attempt already identifies a check with the same details
  then
    use the recorded check unchanged
    returns check
  where attempt already identifies a check with other details
  then
    refuses ATTEMPT_CONFLICT "This attempt already has a different report."
  where attempt is new
  then
    create check with attempt, subject, scope, time at and outcome
    returns check
```

## Queries

```queries
_attempt(attempt: Attempt) : optional (subject: Subject, scope: Scope, time: DateTime, outcome: Outcome)
  Return the reported check. No row for an unknown attempt.

_status(subject: Subject, scope: Scope, now: DateTime, intervalMinutes: Number) : one (freshness: Freshness, latest?: Attempt, confirmedAt?: DateTime)
  Consider checks of this subject and scope at or before now. Return latest as the last attempt in check order, omitting it when none exist.
  Without a COMPLETE check return UNCONFIRMED and omit confirmedAt. Otherwise use the last COMPLETE time as confirmedAt.
  Return FRESH if elapsed minutes are strictly below intervalMinutes and STALE otherwise. A zero or negative interval allows no fresh period.

_history(subject: Subject, scope: Scope) : many (attempt: Attempt, time: DateTime, outcome: Outcome)
  Return checks for this subject and scope in check order. No rows before the first report.
```
