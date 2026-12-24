# Commissioning

## Purpose

Give one worker responsibility for a bounded request and distinguish acceptance from a reported outcome even when messages arrive twice.

## Principle

A curator requests a scan of one photograph. Both Jo and Lee offer to scan it. Jo accepts first, so Lee sees Jo's name. Jo repeats the acceptance after a lost reply. The job still has no outcome until Jo reports that the original is too fragile to scan.

## Types

```types
external Request
  The issuer's stable identity for one piece of work, reused on delivery retries.
external Party
  An issuer or prospective worker.
external Scope
  The immutable subject and limits of the work.
external Effect
  The permitted change or delivery.
Outcome is COMPLETED or DECLINED
  The worker's final report.
```

## State

```state
a set of Jobs with
  a unique request Request
  an issuer Party
  a scope Scope
  an effect Effect
  an optional worker Party
  an optional outcome Outcome
  an optional detail String

Rule: A job is offered without a worker, accepted with a worker and no outcome, and closed with both outcome and detail.
Rule: The request facts, worker and final report are permanent once recorded. Each action checks and changes state atomically. Refusals change nothing.
```

## Actions

```actions
issue(request: Request, issuer: Party, scope: Scope, effect: Effect) : returns (job: Job)
  where no job has request
  then
    create job with request, issuer, scope and effect, without worker or report
    returns job
  where request matches a job with identical issuer, scope and effect
  then
    bind job to that job
    returns job
  where request matches a job with different issuer, scope or effect
  then
    refuses REQUEST_CONFLICT "This request already describes different work."

accept(job: Job, worker: Party) : returns (assignee: Party, accepted: Flag)
  where job is unknown
  then
    refuses UNKNOWN_JOB "There is no such job."
  where job is known and unassigned
  then
    assign worker to job
    bind assignee to worker and accepted to true
    returns assignee, accepted
  where job already has an assignee
  then
    bind assignee to the recorded worker and accepted to whether assignee equals worker
    returns assignee, accepted

finish(job: Job, worker: Party, outcome: Outcome, detail: String) : returns (job: Job)
  where job is unknown or has no worker or has a different worker
  then
    refuses NOT_ASSIGNED "Only the assigned worker can report an outcome."
  where worker is assigned to job and the final report matches outcome and detail
  then
    returns job
  where worker is assigned to job and the final report differs in outcome or detail
  then
    refuses CLOSED "This job already has a different outcome."
  where worker is assigned to job and there is no report and detail is blank
  then
    refuses NO_DETAIL "Give a result reference or a reason for declining."
  where worker is assigned to job and there is no report and detail is nonblank
  then
    record outcome and detail together on job
    returns job
```

## Queries

```queries
_get(request: Request) : optional (job: Job, issuer: Party, scope: Scope, effect: Effect, worker?: Party, outcome?: Outcome, detail?: String)
  Returns the job and its recorded facts, omitting unassigned fields. No row for an unknown request.
```
