# Reconciling

## Purpose

Resolve inconsistent accounts of one fact while keeping uncertainty visible when the evidence cannot establish an answer.

## Principle

A provisional directory lists a shop as open. A partial feed omits it. The omission cannot establish closure, so the question remains open. A complete register for the same district and date explicitly records that the shop closed. The reviewer settles the disagreement using that record. A later date needs a new comparison.

## Types

```types
external Question
  One subject and fact at a fixed scope and time, including the comparison round.
external Source
  An identifiable origin of observations.
external Observation
  One recording of evidence for one question. Reusing the evidence in a new round requires a fresh identity.
external Finding
  A comparable assertion, including an explicit negative assertion when supported.
Strength is PARTIAL or CONCLUSIVE
  Whether the observation can settle this exact question on its own.
```

## State

```state
a set of Comparisons with
  a unique question Question
  an optional chosen Observation

a set of Reports with
  a unique observation Observation
  a comparison Comparison
  a source Source
  a strength Strength
  an optional finding Finding
  a position Number
  unique comparison and position

Rule: Report positions start at 1 in each comparison and increase by one in recording order.
Rule: A report is valid if it is PARTIAL or has a finding. An omitted finding records uncertainty.
Rule: A comparison is open until chosen identifies one of its conclusive reports.
Rule: Reports and choices are permanent. A refusal changes nothing.
```

## Actions

```actions
record(question: Question, observation: Observation, source: Source, strength: Strength, finding?: Finding) : returns (comparison: Comparison)
  where observation already has a report matching every input including the presence of finding
  then
    use its existing comparison unchanged, even after settlement
    returns comparison
  where observation already has a report with different inputs
  then
    refuses OBSERVATION_CONFLICT "This observation already identifies different evidence."
  where observation is new and strength is CONCLUSIVE and finding is missing
  then
    refuses MISSING_FINDING "An omission cannot establish a conclusion."
  where observation is new and the report is valid and question is settled
  then
    refuses CLOSED_COMPARISON "Use a new comparison round for later evidence."
  where observation is new and the report is valid and question has no settled comparison
  then
    find or create the open comparison for question and append a report at the next position with the given observation, source, strength and optional finding
    returns comparison

settle(question: Question, observation: Observation) : returns (finding: Finding)
  where no comparison exists for question
  then
    refuses UNKNOWN_QUESTION "There are no reports for this question."
  where the comparison already chose observation
  then
    use the chosen report's finding without changing the comparison
    returns finding
  where the comparison already chose another observation
  then
    refuses ALREADY_RESOLVED "The comparison already has a different decision."
  where the comparison is open and observation is not one of its conclusive reports
  then
    refuses INSUFFICIENT_EVIDENCE "Supply conclusive evidence for this question."
  where the comparison is open and observation is one of its conclusive reports and another conclusive report for the question has a different finding
  then
    refuses DISPUTED "Conclusive sources disagree. Reassess the evidence in a new round."
  where the comparison is open and observation is one of its conclusive reports and all conclusive reports for the question agree
  then
    in the same step as the agreement check, set chosen to observation and use its finding
    returns finding
```

## Queries

```queries
_status(question: Question) : optional (comparison: Comparison, disputed: Flag, chosen?: Observation, finding?: Finding)
  No row until a report exists. Return the comparison and whether two conclusive findings differ.
  Omit chosen and finding while open. Once settled return the chosen observation and its finding.

_reports(question: Question) : many (observation: Observation, source: Source, strength: Strength, finding?: Finding)
  Return all reports for question in ascending position order. Omit finding only when absent.
  No rows if there are no reports for question.

_report(observation: Observation) : optional (question: Question, source: Source, strength: Strength, finding?: Finding)
  Returns the recorded question and evidence details, omitting finding if none was supplied.
  No row for an unknown observation.
```
