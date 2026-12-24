# Reviewing

## Purpose

Keep objections and their resolution attached to the proposal that was examined so a later decision cannot hide unresolved concerns.

## Principle

An editor questions a price in draft 3 and asks for a source. The author supplies the corrected price in draft 4. The editor records that correction against the original objection. A different concern on draft 3 is still open.

## Types

```types
external Proposal
  One exact revision under examination.
external Criterion
  The question asked of this proposal.
external Evidence
  A fixed source or an account of the missing support.
external Finding
  A single observation by a reviewer.
Disposition is OPEN or SUPPORTED or CORRECTED or ACCEPTED
  SUPPORTED records a positive finding. CORRECTED and ACCEPTED distinguish remedies from accepted exceptions.
```

## State

```state
a set of Observations with
  a unique finding Finding
  a proposal Proposal
  a criterion Criterion
  an evidence Evidence
  a comment String
  a concern Flag
  a disposition Disposition
  an optional resolution String

Rule: Each action checks and changes its own state atomically.
Rule: Positive findings remain SUPPORTED. Only concerns can be OPEN, CORRECTED or ACCEPTED.
Rule: A resolution is present exactly for CORRECTED or ACCEPTED. Original finding inputs never change. Refusals leave state unchanged.
```

## Actions

```actions
examine(finding: Finding, proposal: Proposal, criterion: Criterion, evidence: Evidence, comment: String, concern: Flag) : returns (observation: Observation)
  where comment is blank
  then
    refuses NO_FINDING "Describe the result of the examination."
  where comment is nonblank and finding has identical original inputs
  then
    keep the original observation and current disposition
    returns observation
  where comment is nonblank and finding is recorded with different inputs
  then
    refuses CONFLICTING_FINDING "Record a separate finding for another observation."
  where comment is nonblank and finding is new
  then
    create one observation with the given inputs, no resolution and disposition OPEN for a concern or SUPPORTED otherwise
    returns observation

resolve(finding: Finding, outcome: Disposition, reason: String) : returns (observation: Observation)
  where finding is unknown or not an open concern
  then
    refuses NO_OPEN_OBJECTION "Only an open objection can be resolved."
  where finding is open and either reason is blank or outcome is neither CORRECTED nor ACCEPTED
  then
    refuses MISSING_RESOLUTION "Explain the correction or why the exception is acceptable."
  where finding is open, reason is nonblank and outcome is either CORRECTED or ACCEPTED
  then
    in the same step as the open check record the outcome and resolution reason, retaining the original proposal
    returns observation
```

## Queries

```queries
_findings(proposal: Proposal) : many (finding: Finding, criterion: Criterion, evidence: Evidence, comment: String, disposition: Disposition, resolution?: String)
  Return all observations on this proposal in ascending Observation identity order. No rows if none.
  Include resolution only for a corrected or accepted concern.
```
