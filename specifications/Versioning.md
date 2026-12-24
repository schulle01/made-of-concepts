# Versioning

## Purpose

Distinguish successive states of one subject so that an edit based on an older state cannot silently replace a later edit.

## Principle

Two editors start with the same draft. The first saves a correction. The second tries to save against the original draft and is refused. Restoring the original text creates a third revision. The first draft is still stale, even though its text is current again.

## Types

```types
external Subject
  A stable identity for the thing being revised.
external Snapshot
  An immutable reference to one state of the subject.
```

## State

```state
a set of Revisions with
  a subject Subject
  a snapshot Snapshot
  a position Number
  an optional predecessor Revision
  unique subject and position

Rule: Positions for a subject start at 1 and increase by one without gaps. Its greatest position is current.
Rule: Only position 1 lacks a predecessor. All others name the preceding revision of the same subject.
Rule: Revisions are permanent and immutable. A refusal changes nothing.
```

## Actions

```actions
begin(subject: Subject, snapshot: Snapshot) : returns (revision: Revision)
  where a revision exists for subject
  then
    refuses ALREADY_STARTED "This subject already has a history."
  where no revision exists for subject
  then
    create revision for subject and snapshot at position 1 with no predecessor
    returns revision

revise(subject: Subject, expected: Revision, snapshot: Snapshot) : returns (revision: Revision)
  where subject has no revisions
  then
    refuses MISSING_HISTORY "Start this subject's history first."
  where subject has a history and expected is not its current revision, including an unknown or foreign revision
  then
    refuses STALE_BASIS "The supplied revision is not current for this subject."
  where expected is the current revision of subject
  then
    in the same step as the current check, append a fresh revision for subject and snapshot at the next position with predecessor expected, even for a repeated snapshot
    returns revision
```

## Queries

```queries
_current(subject: Subject) : optional (revision: Revision, snapshot: Snapshot)
  Returns the latest revision and its snapshot. No row for a subject without a history.

_get(revision: Revision) : optional (subject: Subject, snapshot: Snapshot, position: Number, predecessor?: Revision)
  Returns the stored revision, omitting predecessor at position 1. No row for an unknown revision.

_history(subject: Subject) : many (revision: Revision, position: Number, snapshot: Snapshot)
  Returns all revisions for subject in ascending position order. No rows before the first revision.
```
