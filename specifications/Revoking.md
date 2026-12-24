# Revoking

## Purpose

Stop unfinished uses of a withdrawn authority without treating completed work as reversible or allowing a replacement authority to revive an old request.

## Principle

An export is queued under permission A. Its owner withdraws A before the export is accepted. A new permission B allows another request, but the original export remains blocked. An earlier completed export remains recorded.

## Types

```types
external Grant
  One issued authority, including its scope.
external Use
  One proposed effect under a grant.
Stage is WAITING or COMMITTED or BLOCKED
  COMMITTED marks an irrevocable decision, not an external delivery receipt.
```

## State

```state
a set of Withdrawals with
  a unique grant Grant
  an endedAt DateTime

a set of Commitments with
  a unique attempt Use
  a grant Grant
  a stage Stage

Rule: Each action checks and changes its own state atomically.
Rule: A withdrawal takes effect on recording. Its time records that event. A withdrawn grant has no waiting uses. Committed and blocked uses never change. A refusal changes nothing.
```

## Actions

```actions
queue(attempt: Use, grant: Grant) : returns (stage: Stage)
  where attempt is recorded for grant
  then
    read its current stage unchanged
    returns stage
  where attempt belongs to a different grant
  then
    refuses REBINDING "Start a new attempt under the new authority."
  where attempt is new and grant has a withdrawal
  then
    refuses ENDED "This authority has ended."
  where attempt is new and grant has no withdrawal
  then
    atomically register the use for grant with stage WAITING
    returns stage

revoke(grant: Grant, at: DateTime) : returns (withdrawal: Withdrawal)
  where grant already has a withdrawal
  then
    preserve the original withdrawal and time
    returns withdrawal
  where grant has no withdrawal
  then
    in one step record withdrawal at the supplied time and set all waiting uses of this grant to BLOCKED
    returns withdrawal

commit(attempt: Use) : returns (stage: Stage)
  where attempt is unknown
  then
    refuses MISSING_USE "Queue this use first."
  where attempt is blocked
  then
    refuses BLOCKED_USE "This grant ended before commitment."
  where attempt is committed
  then
    refuses ALREADY_COMMITTED "This use has already been accepted."
  where attempt is waiting
  then
    atomically change the waiting use to COMMITTED
    returns stage
```

## Queries

```queries
_use(attempt: Use) : optional (grant: Grant, stage: Stage)
  Return the bound authority and current decision. No row if the attempt was never queued.

_ended(grant: Grant) : optional (endedAt: DateTime)
  Return the time of withdrawal. No row if no withdrawal is known, including for an unissued grant.
```
