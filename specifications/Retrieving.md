# Retrieving

## Purpose

Make the answer to one source request inspectable so that empty content, confirmed absence and failure remain distinguishable.

## Principle

An archivist requests a day's log and receives an empty file. The next request times out. Both observations remain visible, and the empty file is still available for inspection. A later explicit absence response applies only to that later request.

## Types

```types
external Attempt
  One request identity, reused for retries of the same exchange.
external Source
  The selected origin.
external Resource
  The requested item at that origin.
external Material
  An immutable response body, including a possible zero-length body.
Outcome is PRESENT or ABSENT or FAILED
  Material returned, authoritative absence reported or retrieval unsuccessful.
```

## State

```state
a seq of Requests with
  a unique attempt Attempt
  a source Source
  a resource Resource
  an optional observedAt DateTime
  an optional outcome Outcome
  an optional material Material
  an optional detail String

Rule: A pending request has no observation. A settled request has a time and outcome. PRESENT has only material, ABSENT has neither material nor detail, and FAILED has only a nonblank detail.
Rule: Every request and its response are permanent. Actions check and change state atomically. Refusals change nothing.
```

## Actions

```actions
request(attempt: Attempt, source: Source, resource: Resource, allowed: Flag) : returns (request: Request)
  where attempt already identifies a request for this source and resource
  then
    bind request to that request
    returns request
  where attempt identifies a different source or resource
  then
    refuses ATTEMPT_CONFLICT "This attempt already names another target."
  where attempt is new and allowed is false
  then
    refuses DENIED "The request is not permitted."
  where attempt is new and allowed is true
  then
    append a pending request with attempt, source and resource
    returns request

observe(attempt: Attempt, source: Source, resource: Resource, at: DateTime, outcome: Outcome, material?: Material, detail?: String) : returns (request: Request)
  where attempt is unknown or its source or resource differs
  then
    refuses WRONG_REQUEST "The response does not match that request."
  where attempt matches a settled request and the stored observation equals at, outcome, material and detail including omissions
  then
    bind request to that request
    returns request
  where attempt matches a settled request and its stored observation differs in any of those fields
  then
    refuses RESPONSE_CONFLICT "This request already has a different response."
  where attempt matches a pending request and material and detail violate the rule for outcome
  then
    refuses INVALID_RESPONSE "Supply only the material or failure detail required by the outcome."
  where attempt matches a pending request and material and detail satisfy the rule for outcome
  then
    bind request to that request and record at as observedAt with outcome, material and detail
    returns request
```

## Queries

```queries
_get(attempt: Attempt) : optional (source: Source, resource: Resource, observedAt?: DateTime, outcome?: Outcome, material?: Material, detail?: String)
  Returns the target and any recorded response, omitting absent fields. No row for an unknown attempt.

_history(source: Source, resource: Resource) : many (attempt: Attempt, observedAt: DateTime, outcome: Outcome, material?: Material, detail?: String)
  Returns settled responses for the exact target in ascending observation time, breaking ties by request creation order. No rows without settled responses.
```
