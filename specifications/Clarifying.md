# Clarifying

## Purpose

Keep a doubtful interpretation open until a supporting reply distinguishes one meaning from the alternatives.

## Principle

An organizer asks whether “Friday” means this week or next. The speaker says “after lunch.” Both readings remain possible. The speaker then confirms next Friday. A late reply guessing this week cannot change the recorded answer.

## Types

```types
external Point
  One ambiguity in a fixed statement, distinct from later revisions.
external Meaning
  A possible interpretation of that point.
opaque Alternatives
  A set of distinct meanings, possibly empty.
opaque Reply
  An immutable response with a question identity, original text and set of supported meanings.
```

## State

```state
a set of Questions with
  a unique point Point
  a wording String
  a choices Alternatives
  an optional answer Reply
  an optional interpretation Meaning

Rule: Every question has at least two choices. An answer and its single supported choice appear together and are permanent.
Rule: A reply fits when it names this question and supports exactly one meaning, which is among its choices.
Rule: Checks and changes are atomic. Refusal leaves the question unchanged.
```

## Actions

```actions
ask(point: Point, wording: String, choices: Alternatives) : returns (question: Question)
  where a question exists for point and wording and choices match it
  then
    use that question
    returns question
  where a question exists for point and at least one of wording and choices differs
  then
    refuses DIFFERENT_QUESTION "This point already has a question."
  where point is new and either wording is blank or choices contain fewer than two meanings
  then
    refuses INVALID_QUESTION "Ask about at least two possible readings."
  where point is new and wording is nonblank and choices contain at least two meanings
  then
    create an unanswered question for point with wording and choices
    returns question

resolve(question: Question, reply: Reply) : returns (interpretation: Meaning)
  where question is unknown
  then
    refuses UNKNOWN_QUESTION "Ask first."
  where question has answer reply
  then
    use its interpretation
    returns interpretation
  where question has a different answer
  then
    refuses ALREADY_RESOLVED "This point already has a decisive reply."
  where question is unanswered and reply does not fit
  then
    refuses INCONCLUSIVE "The reply must distinguish one listed meaning for this question."
  where question is unanswered and reply fits
  then
    store reply as answer and its sole supported meaning as interpretation
    returns interpretation
```

## Queries

```queries
_interpretation(point: Point) : optional (question: Question, wording: String, choices: Alternatives, answer?: Reply, interpretation?: Meaning)
  Return the question and choices, with answer and meaning only if resolved. No row for an unknown point.
```
