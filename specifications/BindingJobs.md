# BindingJobs

## Purpose

Keep a returned result attached to the original target and input basis of a job, so changing the current selection cannot redirect the result.

## Principle

A translator starts job J for page A at draft 3 and opens page B. The reply for J still identifies A at draft 3. A has changed since then, so the owner records that the result was withheld. Delivering the same reply again reveals that outcome. A different reply cannot replace it.

## Types

```types
external Job
  A distinct attempt, never reused for another attempt.
external Target
  The intended recipient of the work.
external Basis
  The exact inputs on which this attempt depends.
external Result
  An immutable result identity, without the payload.
Disposition is WAITING or RECEIVED or APPLIED or WITHHELD or DISCARDED
  The last three outcomes are final for this attempt.
```

## State

```state
a set of Bindings with
  a unique job Job
  a target Target
  a basis Basis
  an optional result Result
  a disposition Disposition

Rule: A binding retains its job, target and basis permanently. Only WAITING lacks a result.
Rule: A received result never changes. A refusal changes nothing.
```

## Actions

```actions
bind(job: Job, target: Target, basis: Basis) : returns (binding: Binding)
  where no binding exists for job
  then
    create binding for job with target, basis, no result and disposition WAITING
    returns binding
  where job already has the same target and basis
  then
    use its existing binding without resetting it
    returns binding
  where job is bound to another target or basis
  then
    refuses JOB_REBOUND "This attempt already has a different origin."

receive(job: Job, result: Result) : returns (target: Target, basis: Basis, disposition: Disposition)
  where job has no binding
  then
    refuses UNKNOWN_JOB "No origin is registered for this attempt."
  where the binding is WAITING
  then
    record result and set the disposition to RECEIVED
    read the original target and basis with the new disposition
    returns target, basis, disposition
  where the binding already has this result
  then
    read the original target, basis and current disposition without changing them
    returns target, basis, disposition
  where the binding already has a different result
  then
    refuses RESULT_CONFLICT "This attempt already received a different result."

settle(job: Job, result: Result, outcome: Disposition) : returns (disposition: Disposition)
  where outcome is WAITING or RECEIVED
  then
    refuses NONFINAL_OUTCOME "Choose a final disposition."
  where outcome is final and there is no binding with this job and result
  then
    refuses NO_MATCHING_RESULT "This result was not received for this attempt."
  where outcome is final and the matching binding is RECEIVED
  then
    record outcome as its disposition
    returns disposition
  where outcome is final and the matching binding already records outcome
  then
    read its disposition unchanged
    returns disposition
  where outcome is final and the matching binding records a different final outcome
  then
    refuses ALREADY_SETTLED "The recorded outcome cannot be replaced."
```

## Queries

```queries
_origin(job: Job) : optional (target: Target, basis: Basis, disposition: Disposition, result?: Result)
  Returns the immutable origin and current outcome for job. No row for an unknown job.
  Omit result only while WAITING.
```
