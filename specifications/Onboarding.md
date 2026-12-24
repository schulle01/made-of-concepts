# Onboarding

## Purpose

Offer the right guidance at first use and remember acknowledgement without suppressing a different audience's introduction.

## Principle

A volunteer first opens the checkout screen as a borrower. The application shows the borrower guide. The volunteer leaves without acknowledging it, so it appears again. After acknowledgement the guide is skipped. When the volunteer opens staff checkout, the staff guide still appears.

## Types

```types
external Person
  The learner whose progress is recorded.
external Audience
  A role or group for which guidance is written.
external Occasion
  The action that triggers the introduction.
opaque Guide
  One edition containing its audience, occasion and guidance content.

Progress is DUE or ACKNOWLEDGED
  Whether the learner still needs this introduction.
```

## State

```state
a set of Receipts with
  a person Person
  a guide Guide
  unique person and guide

Rule: A guide identifies immutable content, audience and occasion. A receipt covers only that edition for that learner.
Rule: Acknowledgements are permanent. Checks and changes are atomic. Refusal changes nothing.
```

## Actions

```actions
acknowledge(person: Person, audience: Audience, occasion: Occasion, guide: Guide) : returns (receipt: Receipt)
  where guide is for another audience or occasion
  then
    refuses WRONG_GUIDE "Use the guide for this audience and occasion."
  where guide matches both and a receipt exists for person and guide
  then
    use the existing receipt
    returns receipt
  where guide matches both and no such receipt exists
  then
    record a receipt for person and guide
    returns receipt
```

## Queries

```queries
_guidance(person: Person, audience: Audience, occasion: Occasion, guide: Guide) : optional (progress: Progress, show?: Guide)
  Return no row if the guide is for another audience or occasion.
  Return DUE with the guide before acknowledgement, including for a new person. Return ACKNOWLEDGED without the guide once a receipt exists.
```
