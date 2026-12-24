# Restoring

## Purpose

Keep recovered data isolated until the exact candidate has been checked against later authoritative changes so a restored copy cannot revive a withdrawn right.

## Principle

An operator recovers a directory from Monday. Tuesday's withdrawal is missing. She applies it in isolation and verifies the result against revision 2. Another withdrawal advances the authority to revision 3. Release is refused. She applies both withdrawals, verifies against 3 and releases that candidate.

## Types

```types
external Point
  A recovery point selected for restoration.
external Target
  One isolated recovery destination.
external Candidate
  An immutable recovered state, distinct after any correction.
external Revision
  The authority's current history boundary, changed whenever relevant corrections change.
```

## State

```state
a set of Recoveries with
  a unique target Target
  a point Point
  an optional released Check

a set of Checks with
  a recovery Recovery
  a candidate Candidate
  a revision Revision
  unique recovery and candidate and revision

Rule: A target stays isolated until its recovery names a released check. A release is permanent and identifies only that check's candidate.
Rule: A check attests that the candidate derives from the recovery point, incorporates all corrections through revision and passed verification. The verifier supplies that fact.
Rule: At release the authority supplies the current revision and permission for the exact target and check. Release checks these inputs and changes visibility atomically. A refusal changes nothing.
```

## Actions

```actions
restore(target: Target, point: Point) : returns (recovery: Recovery)
  where target already has a recovery for point
  then
    use the existing recovery without reopening it
    returns recovery
  where target already has a recovery from another point
  then
    refuses TARGET_CONFLICT "This target already belongs to another recovery."
  where target is new
  then
    create an isolated recovery for target and point without a release
    returns recovery

verify(target: Target, candidate: Candidate, revision: Revision, passed: Flag) : returns (check: Check)
  where target is unknown
  then
    refuses UNKNOWN_TARGET "Prepare an isolated recovery first."
  where target is known and passed is false
  then
    refuses UNVERIFIED "Complete reconciliation and verification first."
  where target is known and passed is true and the same check exists
  then
    use that check unchanged
    returns check
  where target is known and passed is true and the check is new and target is released
  then
    refuses RELEASED "This recovery has already been released."
  where target is known and passed is true and the check is new and target is isolated
  then
    create check for this recovery, candidate and revision
    returns check

release(target: Target, check: Check, current: Revision, authorized: Flag) : returns (candidate: Candidate)
  where check does not belong to target, including an unknown target or check
  then
    refuses NO_CHECK "Supply a verified candidate for this target."
  where check belongs to target and is already released
  then
    use its candidate unchanged
    returns candidate
  where check belongs to target and another check is released
  then
    refuses ALREADY_RELEASED "Another candidate has already been released."
  where check belongs to an isolated target and authorized is false
  then
    refuses FORBIDDEN "Release requires current permission."
  where check belongs to an isolated target and authorized is true and its revision differs from current
  then
    refuses STALE_CHECK "Reconcile and verify against the current history."
  where check belongs to an isolated target and authorized is true and its revision equals current
  then
    set released to check and use its candidate
    returns candidate
```

## Queries

```queries
_target(target: Target) : optional (point: Point, released?: Check, candidate?: Candidate)
  Return the recovery point and, only after release, the released check and candidate. No row for an unknown target.

_check(check: Check) : optional (target: Target, candidate: Candidate, revision: Revision)
  Return the verified candidate and revision for this target. No row for an unknown check.
```
