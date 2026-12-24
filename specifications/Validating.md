# Validating

## Purpose

Distinguish a candidate that passes every required check from one that has blocking errors or still lacks results.

## Principle

An order passes its quantity check. The address check is still missing, so the order is incomplete. A warning about address formatting completes the checks without blocking the order. A corrected address needs a separate evaluation.

## Types

```types
external Candidate
  An immutable proposal including its input basis.
external RuleSet
  A fixed collection of checks with agreed severity criteria.
external Criterion
  One named test in that collection.
Result is PASS or WARNING or ERROR
  A finding already assessed against the criterion.
Verdict is INCOMPLETE or INVALID or VALID
  Whether the recorded checks establish acceptance under these rules.
```

## State

```state
a set of Evaluations with
  a candidate Candidate
  a rules RuleSet
  a count Number
  unique candidate and rules

a set of Findings with
  an evaluation Evaluation
  a criterion Criterion
  a position Number
  a result Result
  a message String
  unique evaluation and position
  unique evaluation and criterion

Rule: Each action checks and changes its own state atomically.
Rule: Each rule set has a fixed positive number of criteria. The supplied positions are integers from 1 through count.
Rule: The rule owner provides each criterion and its evaluated result. Warnings and errors require a nonblank message. An exact replay matches both message and result.
Rule: Within each rule set, each position has one fixed criterion and each criterion has one position. Findings are immutable. Refusals change nothing.
```

## Actions

```actions
begin(candidate: Candidate, rules: RuleSet, count: Number) : returns (evaluation: Evaluation)
  where count is not a positive integer or differs from a recorded count for rules
  then
    refuses BAD_COUNT "Supply the fixed positive size of the rule set."
  where count is valid and an evaluation exists for candidate and rules
  then
    keep the existing evaluation and findings
    returns evaluation
  where count is valid and no evaluation exists for candidate and rules
  then
    atomically create an evaluation with the given values and no findings
    returns evaluation

assess(evaluation: Evaluation, position: Number, criterion: Criterion, result: Result, message: String) : returns (finding: Finding)
  where evaluation is unknown or position is outside its integer range
  then
    refuses NO_SLOT "Use an existing check position in this evaluation."
  where the slot is valid, result is not PASS and message is blank
  then
    refuses NO_EXPLANATION "Explain each warning or failure."
  where slot and message are valid but the criterion and position conflict with the recorded mapping for these rules
  then
    refuses CHANGED_RULE "This check belongs to a different position."
  where slot, message and criterion are consistent and this evaluation already records the same finding there
  then
    keep the existing finding unchanged
    returns finding
  where slot, message and criterion are consistent and this evaluation records a different result or message there
  then
    refuses REVISED_FINDING "Use a new candidate or rule set to evaluate changed inputs."
  where slot, message and criterion are consistent and this evaluation has no finding there
  then
    check the mapping and store the supplied finding together
    returns finding
```

## Queries

```queries
_verdict(evaluation: Evaluation) : optional (verdict: Verdict)
  No row for an unknown evaluation. Return INVALID if any error exists, otherwise INCOMPLETE if any position is empty, otherwise VALID.

_findings(evaluation: Evaluation) : many (position: Number, criterion: Criterion, result: Result, message: String)
  Return recorded findings in ascending position order. No rows before the first finding or for an unknown evaluation.
```
