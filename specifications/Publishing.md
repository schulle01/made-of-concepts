# Publishing

## Purpose

Identify the last confirmed edition for an audience at a destination so a pending or failed replacement cannot displace it.

## Principle

A library offers edition A. It selects B for the same audience, but the release fails. The listing still names A. A new attempt succeeds and B becomes current. After C replaces B, a repeated confirmation for B leaves C current.

## Types

```types
external Channel
  One destination and audience together.
external Edition
  Immutable content chosen for release.
external Attempt
  A distinct release request, stable across retries.
Outcome is PENDING or SUCCEEDED or FAILED
  PENDING includes an attempt whose final outcome is still unknown.
```

## State

```state
a set of Releases with
  a unique attempt Attempt
  a channel Channel
  an edition Edition
  an outcome Outcome

a set of Pending Releases where outcome is PENDING with
  unique channel

a set of Listings with
  a unique channel Channel
  a release Release

Rule: Pending Releases are exactly the releases whose outcome is PENDING. Membership follows the outcome.
Rule: A listing points to the last release to succeed on its channel. Before the first success there is no listing.
Rule: A release keeps its identity, channel and edition. Final outcomes are permanent. A refusal changes nothing.
```

## Actions

```actions
select(attempt: Attempt, channel: Channel, edition: Edition) : returns (release: Release)
  where attempt already identifies this channel and edition
  then
    use the existing release without reopening it
    returns release
  where attempt already identifies another channel or edition
  then
    refuses ATTEMPT_CONFLICT "This attempt already names another release."
  where attempt is new and a release is pending on channel
  then
    refuses RELEASE_PENDING "Resolve the pending release for this channel first."
  where attempt is new and no release is pending on channel
  then
    create a PENDING release for attempt, channel and edition without changing the listing
    returns release

resolve(attempt: Attempt, outcome: Outcome) : returns (release: Release)
  where outcome is PENDING
  then
    refuses UNCONFIRMED "An unknown outcome cannot settle a release."
  where outcome is final and attempt is unknown
  then
    refuses NO_RELEASE "No release matches this attempt."
  where the release for attempt is PENDING and outcome is SUCCEEDED
  then
    in one step mark the release SUCCEEDED and replace or create the listing for its channel pointing to the release
    returns release
  where the release for attempt is PENDING and outcome is FAILED
  then
    mark the release FAILED and leave its channel's listing unchanged
    returns release
  where outcome is final and the release already has that outcome
  then
    use the recorded release without changing the listing
    returns release
  where outcome is final and the release has a different final outcome
  then
    refuses CONFLICTING_OUTCOME "The release already has a different final outcome."
```

## Queries

```queries
_current(channel: Channel) : optional (attempt: Attempt, edition: Edition)
  Returns the last confirmed listing for channel, including while a replacement is pending.
  No row until a release succeeds on channel.

_pending(channel: Channel) : optional (attempt: Attempt, edition: Edition)
  Returns the unresolved attempt and candidate for channel. No row if none is pending.

_outcome(attempt: Attempt) : optional (channel: Channel, edition: Edition, outcome: Outcome)
  Returns the release details and current outcome. No row for an unknown attempt.
```
