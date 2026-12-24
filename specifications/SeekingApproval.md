# SeekingApproval

## Purpose

Give a different person the decision on an exact proposal, while allowing its requester to withdraw an undecided submission.

## Principle

Mira submits draft 7 to Ben and then withdraws it. She resubmits that draft to Kim. Ben’s late approval cannot decide either submission. Kim rejects the new one with a reason. The history shows both outcomes.

## Types

```types
external Proposal
  An immutable subject including its revision and any required scope.
external Person
  One participant.
external Submission
  One request identity, stable across delivery retries.
Verdict is PENDING or APPROVED or REJECTED or WITHDRAWN
  Only a pending request can change.
```

## State

```state
a set of Requests with
  a unique submission Submission
  a proposal Proposal
  a requester Person
  a reviewer Person
  a requestedAt DateTime
  a verdict Verdict
  an optional decidedAt DateTime
  an optional reason String

a set of Pending Requests where verdict is PENDING with
  unique proposal

Rule: Each action checks and changes its own state atomically.
Rule: A request keeps its original parties and proposal. They cannot be supplied by a later decision.
Rule: Only the requester is entitled to WITHDRAWN. Only the reviewer is entitled to APPROVED or REJECTED. Nobody is entitled to decide PENDING.
Rule: A valid reason is a nonblank string of at most 500 characters for REJECTED and absent for all other verdicts.
Rule: A terminal verdict always has a decision time. Only rejection has a reason. Refusals leave all requests unchanged.
```

## Actions

```actions
submit(submission: Submission, proposal: Proposal, requester: Person, reviewer: Person, at: DateTime) : returns (request: Request)
  where submission already names this proposal and both parties in these roles
  then
    keep the original request, time and verdict
    returns request
  where submission is known but the proposal or parties differ
  then
    refuses REUSED_SUBMISSION "This request already has different terms."
  where submission is new and requester equals reviewer
  then
    refuses SAME_PERSON "Choose another reviewer."
  where submission is new, the people differ and proposal has a pending request
  then
    refuses STILL_PENDING "This proposal already awaits a decision."
  where submission is new, the people differ and proposal has no pending request
  then
    atomically create the pending request for those inputs with requestedAt set to at and no decision time or reason
    returns request

conclude(submission: Submission, actor: Person, verdict: Verdict, at: DateTime, reason?: String) : returns (request: Request)
  where submission is unknown or already final
  then
    refuses NOT_OPEN "Only an open request can be concluded."
  where submission is pending and actor is not entitled to the supplied verdict
  then
    refuses NOT_ENTITLED "This participant cannot give that verdict."
  where submission is pending, actor is entitled and either at precedes requestedAt or reason is invalid for verdict
  then
    refuses INVALID_DECISION "Use a time at or after submission and a nonblank reason of at most 500 characters for rejection only."
  where submission is pending, actor is entitled, at is at least requestedAt and reason is valid for verdict
  then
    in the same step as the pending check set verdict, decidedAt to at and reason as supplied, ending pending membership
    returns request
```

## Queries

```queries
_get(submission: Submission) : optional (proposal: Proposal, requester: Person, reviewer: Person, requestedAt: DateTime, verdict: Verdict, decidedAt?: DateTime, reason?: String)
  Return the request or no row if unknown. Omit decidedAt while pending and reason unless rejected.

_pendingFor(reviewer: Person) : many (submission: Submission, proposal: Proposal, requestedAt: DateTime)
  Return only this reviewer's open requests, earliest request time first then by Request identity. No rows if none.

_history(proposal: Proposal) : many (submission: Submission, verdict: Verdict, requestedAt: DateTime, decidedAt?: DateTime, reason?: String)
  Return all requests for proposal in ascending request time then Request identity. No rows before submission.
  Omit decidedAt while pending and reason unless rejected.
```
