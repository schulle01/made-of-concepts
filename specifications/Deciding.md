# Deciding

## Purpose

Explain which alternative a decision maker chose for a bounded question, or why the choice must wait. A delayed proposal must not replace a settled outcome.

## Principle

A committee considers two venues. The chair defers because capacity is unknown. Two members prepare decisions against that deferral. The chair records the larger venue after checking the figures. The competing submission is refused. The history still shows why the first choice had to wait.

## Types

```types
opaque Question
  A specific issue with fixed scope and a set of at least two distinct alternatives.
external Maker
  The person or body making a judgment.
external Basis
  The immutable information considered for this judgment.
opaque Proposal
  A deferral or a choice naming one alternative, with a nonblank reason.
opaque Mandate
  A maker, a question and an advisory or binding designation.
```

## State

```state
a set of Rulings with
  a question Question
  a position Number
  a maker Maker
  a basis Basis
  a proposal Proposal
  a mandate Mandate
  unique question and position

Rule: A question is open when it has no rulings or its last ruling deferred.
Rule: Positions start at 1 and increase without gaps. A choice settles the question and ends the history, while a deferral leaves it open.
Rule: A valid submission has a mandate matching this maker and question and either defers or chooses a listed alternative.
Rule: Rulings are permanent. Position checks and recording are atomic. Refusal changes nothing.
```

## Actions

```actions
record(question: Question, expected: Number, maker: Maker, basis: Basis, proposal: Proposal, mandate: Mandate) : returns (ruling: Ruling)
  where expected differs from the number of rulings for question
  then
    refuses STALE_HISTORY "Read the current history before deciding."
  where expected equals that count and the question is settled
  then
    refuses SETTLED "This question already has a choice."
  where expected equals that count and the question is open and the submission is invalid
  then
    refuses INVALID_PROPOSAL "Check the mandate and alternatives."
  where expected equals that count and the question is open and the submission is valid
  then
    append a ruling with the supplied facts at position expected plus one
    returns ruling
```

## Queries

```queries
_history(question: Question) : many (ruling: Ruling, position: Number, maker: Maker, basis: Basis, proposal: Proposal, mandate: Mandate)
  Return all rulings for this question in increasing position order. No rows before the first ruling.
```
