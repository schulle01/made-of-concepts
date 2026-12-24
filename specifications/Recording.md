# Recording

## Purpose

Keep one subject's facts and decisions together so correcting a fact cannot rewrite the basis of an earlier judgment.

## Principle

A caseworker records a parcel's weight as 8 kg from a slip. An assessor chooses a shipping rate from that fact. The caseworker corrects the weight to 6 kg using a new slip. The record now shows 6 kg, while the shipping decision still cites 8 kg.

## Types

```types
external Subject
  A single case subject.
external Field
  One question about the subject.
external Value
  An immutable answer to a field.
external Reference
  A fixed source for the answer.
external Judgment
  The immutable content of an assessment or decision.
external Request
  One decision request, stable across retries.
```

## State

```state
a set of Files with
  a unique subject Subject

a set of Facts with
  a file File
  a field Field
  a value Value
  a reference Reference
  a time DateTime
  a position Number
  unique file and position

a set of Decisions with
  a unique request Request
  a file File
  a basis Fact
  a judgment Judgment
  a time DateTime
  a position Number
  unique file and position

Rule: A file has a single numbered history of facts and decisions. Positions start at 1 and increase without gaps across both sets.
Rule: The current fact for a field has the highest position for that field in the file. Each decision cites one fact current in its file when recorded.
Rule: Times identify the stated observation or judgment time. History order follows acceptance. All entries are permanent. Checks and changes are atomic. A refusal changes nothing.
```

## Actions

```actions
open(subject: Subject) : returns (file: File)
  where subject already has a file
  then
    use that file unchanged
    returns file
  where subject has no file
  then
    create file for subject with empty history
    returns file

stateFact(file: File, field: Field, value: Value, reference: Reference, at: DateTime, expected?: Fact) : returns (fact: Fact)
  where file is unknown
  then
    refuses UNKNOWN_FILE "Open a file for this subject first."
  where file is known and expected differs from the current fact for field, counting absence as a value
  then
    refuses STALE_FACT "Read the current fact for this field first."
  where file is known and expected matches the current fact for field, including when both are absent
  then
    append fact at the next history position for file with field, value, reference and time at
    returns fact

decide(file: File, request: Request, basis: Fact, judgment: Judgment, at: DateTime) : returns (decision: Decision)
  where request already identifies a decision with all these details
  then
    use the existing decision unchanged
    returns decision
  where request already identifies another decision
  then
    refuses REQUEST_CONFLICT "This request already has a different decision."
  where request is new and basis is not a current fact of file, including an unknown file or fact
  then
    refuses INVALID_BASIS "Choose a current fact from this file."
  where request is new and basis is a current fact of file
  then
    append decision at the next history position for file with request, basis, judgment and time at
    returns decision
```

## Queries

```queries
_file(subject: Subject) : optional (file: File)
  Return the subject's file. No row before opening.

_facts(file: File) : many (fact: Fact, field: Field, value: Value, reference: Reference, time: DateTime, position: Number, current: Flag)
  Return every fact in ascending position order, marking the latest for each field current. No rows for an unknown file or one without facts.

_decisions(file: File) : many (request: Request, basis: Fact, judgment: Judgment, time: DateTime, position: Number)
  Return decisions with their original facts in ascending position order. No rows for an unknown file or one without decisions.
```
