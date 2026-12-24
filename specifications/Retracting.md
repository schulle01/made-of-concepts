# Retracting

## Purpose

Withdraw an assertion without losing its basis or leaving conclusions that depend on it in current use.

## Principle

An engineer states a load limit, then cites it in a vehicle restriction. A route recommendation relies on that restriction. The engineer withdraws the limit after finding a calibration error. The restriction and route recommendation both need review. A new measurement leaves the original withdrawal intact.

## Types

```types
external Statement
  One immutable assertion, with a fresh identity for a replacement.
opaque Premises
  A finite set of statement identities cited directly.
Standing is CURRENT or RETRACTED or REVIEW
  Whether a claim is usable, withdrawn directly or affected by a withdrawal.
```

## State

```state
a seq of Claims with
  a unique statement Statement
  a premises set of Statement
  an optional reason String

Rule: Every premise was current when cited. Dependencies point only to earlier claims, so following premises always terminates.
Rule: A claim with a reason is RETRACTED. Otherwise it is REVIEW if any direct or indirect premise has a reason, and CURRENT otherwise.
Rule: Claims, premises and reasons are permanent. Actions check and change state atomically. Refusals change nothing.
```

## Actions

```actions
assertClaim(statement: Statement, premises: Premises) : returns (claim: Claim)
  where statement already has a claim with exactly these premises
  then
    bind claim to that claim
    returns claim
  where statement already has a claim with different premises
  then
    refuses BASIS_CONFLICT "This statement already has a different basis."
  where statement is new and at least one premise is unknown or no longer current
  then
    refuses UNSUPPORTED "Every cited premise must be current."
  where statement is new and all premises are current, including an empty set
  then
    append claim with statement and premises and no reason
    returns claim

withdraw(statement: Statement, reason: String) : returns (claim: Claim)
  where statement is unknown
  then
    refuses UNKNOWN_STATEMENT "There is no such claim."
  where statement has a claim with this reason
  then
    bind claim to that claim
    returns claim
  where statement has a claim with a different reason
  then
    refuses ALREADY_WITHDRAWN "The original reason stands."
  where statement has a claim without a reason and reason is blank
  then
    refuses NO_REASON "Explain the withdrawal."
  where statement has a claim without a reason and reason is nonblank
  then
    bind claim to that claim and record reason on it
    returns claim
```

## Queries

```queries
_standing(statement: Statement) : optional (claim: Claim, standing: Standing, premises: Premises, reason?: String)
  Returns the claim, its current standing, direct premises and any direct withdrawal reason. No row for an unknown statement.

_causes(statement: Statement) : many (premise: Statement, reason: String)
  Returns each withdrawn direct or indirect premise once, with its reason, in order of claim creation. No rows for an unknown statement or one without a withdrawn premise.
```
