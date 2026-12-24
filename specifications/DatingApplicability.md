# DatingApplicability

## Purpose

Determine whether a rule applies on a reference date without treating a recent check or a missing date as evidence of coverage.

## Principle

A clerk records a student fare valid from June 1 through August 31. On August 31 a student qualifies. On September 1 the end date rules it out even if enrolment is unknown. A July request without enrolment evidence remains unresolved. Checking the fare again in September never extends it.

## Types

```types
external Subject
  A specific immutable version of a rule or statement.
Bound is KNOWN or UNLIMITED or UNKNOWN
  A supplied date, an explicitly open end or a gap in knowledge.
Conditions is MET or FAILED or UNKNOWN
  All conditions hold, at least one fails or the evidence is incomplete.
Decision is APPLICABLE or INAPPLICABLE or UNRESOLVED
  The result at the requested date.
Reason is BEFORE_START or AFTER_END or FAILED_CONDITION or MISSING_DATE or MISSING_BOUND or MISSING_CONDITION or SATISFIED
  The first decisive reason in the order given by the query.
```

## State

```state
a set of Rules with
  a unique subject Subject
  a lower Bound
  an optional start Date
  an upper Bound
  an optional end Date
  a conditions String

Rule: A date is present exactly for a KNOWN bound. Known dates are inclusive and start never follows end.
Rule: A rule is immutable. A correction requires a new subject. Registration checks and writes atomically. Refusals change nothing.
```

## Actions

```actions
define(subject: Subject, lower: Bound, start?: Date, upper: Bound, end?: Date, conditions: String) : returns (rule: Rule)
  where subject already has a rule matching all supplied facts including omitted dates
  then
    bind rule to that rule
    returns rule
  where subject already has a rule differing in any supplied fact or omission
  then
    refuses RULE_CONFLICT "A changed rule needs a new subject."
  where subject is new and either a date is present without a KNOWN bound, a KNOWN bound lacks its date, both dates exist and start follows end, or conditions is blank
  then
    refuses INVALID_RULE "Supply consistent bounds and state the conditions."
  where subject is new and dates match the bounds, start does not follow end when both exist, and conditions is nonblank
  then
    create rule with subject, lower, start, upper, end and conditions
    returns rule
```

## Queries

```queries
_rule(subject: Subject) : optional (lower: Bound, start?: Date, upper: Bound, end?: Date, conditions: String)
  Returns the stored bounds, dates when known and conditions. No row for an unknown subject.

_applies(subject: Subject, assessment: Conditions, at?: Date) : optional (decision: Decision, reason: Reason)
  Returns no row for an unknown subject. For a known subject use the first matching case below.
  A supplied date before a known start gives INAPPLICABLE and BEFORE_START.
  A supplied date after a known end gives INAPPLICABLE and AFTER_END.
  FAILED gives INAPPLICABLE and FAILED_CONDITION.
  An omitted date gives UNRESOLVED and MISSING_DATE.
  Either UNKNOWN bound gives UNRESOLVED and MISSING_BOUND.
  An UNKNOWN assessment gives UNRESOLVED and MISSING_CONDITION.
  Otherwise return APPLICABLE and SATISFIED.
```
