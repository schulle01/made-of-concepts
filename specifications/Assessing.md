# Assessing

## Purpose

Keep a judgment explainable against the evidence and criteria available on a given date. An unsupported condition must remain visible.

## Principle

On June 1 a reviewer checks a claim against cost and delivery criteria. A receipt supports the cost. The reviewer records delivery as open because the date is missing. A later delivery slip belongs to a fresh assessment. The June findings remain readable.

## Types

```types
external Subject
  The item under review.
opaque Basis
  An immutable scope, effective date and set of evidence identities.
external Criterion
  One test with a fixed definition.
opaque Checklist
  An ordered, nonempty list of distinct criteria.
opaque Support
  A possibly empty set of evidence identities.

Finding is MET or FAILED or OPEN
  Whether the evidence supports, contradicts or leaves the test unresolved.
```

## State

```state
a set of Assessments with
  a subject Subject
  a basis Basis
  a checklist Checklist
  unique subject and basis and checklist

a set of Judgments with
  an assessment Assessment
  a criterion Criterion
  a finding Finding
  a reason String
  a support Support
  unique assessment and criterion

Rule: Each judgment covers one listed criterion. A decisive finding needs support from the assessment's basis.
Rule: A submission is valid exactly when the reason is nonblank, support is a subset of the basis evidence and either support is nonempty or the finding is OPEN.
Rule: A missing judgment means unexamined. OPEN records a review with an explicit gap.
Rule: Records are permanent. Checks and writes are atomic. Refusal changes nothing.
```

## Actions

```actions
begin(subject: Subject, basis: Basis, checklist: Checklist) : returns (assessment: Assessment)
  where an assessment exists for this triple
  then
    use that assessment
    returns assessment
  where none exists for this triple
  then
    create an assessment with subject, basis and checklist
    returns assessment

judge(assessment: Assessment, criterion: Criterion, finding: Finding, reason: String, support: Support) : returns (judgment: Judgment)
  where assessment is unknown or criterion is outside its checklist
  then
    refuses OUTSIDE_SCOPE "Use a criterion on this assessment."
  where the criterion belongs to this assessment and already has a judgment
  then
    refuses ALREADY_JUDGED "Read the recorded finding."
  where the criterion belongs to this assessment and has no judgment and the submission is invalid
  then
    refuses INVALID_BASIS "Give a reason and cite this assessment's evidence."
  where the criterion belongs to this assessment and has no judgment and the submission is valid
  then
    record a judgment with the supplied values
    returns judgment
```

## Queries

```queries
_findings(assessment: Assessment) : many (criterion: Criterion, finding?: Finding, reason?: String, support?: Support)
  Return one row per criterion in checklist order. Omit judgment fields for unexamined criteria. No rows for an unknown assessment.
```
