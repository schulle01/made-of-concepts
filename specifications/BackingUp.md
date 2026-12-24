# BackingUp

## Purpose

Identify verified recovery points for a defined scope and time so an incomplete copy cannot qualify for recovery.

## Principle

A bookkeeper requests a midnight copy of invoices and payments. The verifier finds only invoices. The copy stays listed as incomplete and the recovery list stays empty. A verified copy for the next midnight appears there until its retention cutoff.

## Types

```types
external Scope
  The exact collection of material to protect.
external Copy
  One immutable capture attempt, including its bytes if any.
Quality is PENDING or INCOMPLETE or VERIFIED
  Whether the whole scope was verified at one capture point.
```

## State

```state
a set of Captures with
  a unique copy Copy
  a scope Scope
  a point DateTime
  a cutoff DateTime
  a quality Quality

Rule: A capture describes one scope at one point. Its cutoff is strictly later. Only VERIFIED copies qualify before the cutoff.
Rule: The verifier reports whether the stored copy is complete, consistent at point and recoverable for scope. The copy holder maintains availability through the cutoff.
Rule: Capture details and final results persist beyond retention. Checks and changes are atomic. A refusal changes nothing.
```

## Actions

```actions
capture(copy: Copy, scope: Scope, point: DateTime, cutoff: DateTime) : returns (capture: Capture)
  where copy already names exactly this scope, point and cutoff
  then
    use its existing capture unchanged
    returns capture
  where copy already names different details
  then
    refuses COPY_CONFLICT "This copy belongs to a different capture."
  where copy is new and cutoff is at or before point
  then
    refuses INVALID_RETENTION "Retention must extend beyond the capture point."
  where copy is new and cutoff is after point
  then
    create capture with copy, scope, point, cutoff and quality PENDING
    returns capture

verify(copy: Copy, complete: Flag) : returns (quality: Quality)
  where copy is unknown
  then
    refuses UNKNOWN_COPY "There is no capture for this copy."
  where copy is known and quality is PENDING
  then
    set quality to VERIFIED if complete is true and INCOMPLETE otherwise
    returns quality
  where copy has a final quality matching complete
  then
    use the recorded quality unchanged
    returns quality
  where copy has a final quality contradicting complete
  then
    refuses RESULT_CONFLICT "This copy already has a different verification result."
```

## Queries

```queries
_capture(copy: Copy) : optional (scope: Scope, point: DateTime, cutoff: DateTime, quality: Quality)
  Return the capture details and verification state. No row for an unknown copy.

_recovery(scope: Scope, now: DateTime) : many (copy: Copy, point: DateTime, cutoff: DateTime)
  Return VERIFIED copies for scope with point at or before now and cutoff after now.
  Order by descending point then ascending copy identity. No rows when none qualify.
```
