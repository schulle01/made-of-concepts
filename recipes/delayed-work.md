# Delayed work

[Recipes](README.md) · [All concepts](../INDEX.md)

A result arrives while a person is editing another item.

[Job Binding](../concepts/job-binding.md) identifies the original target. [Versioning](../concepts/versioning.md) checks the basis. [Authorization](../concepts/authorization.md) checks current authority.

## Who decides?

The component responsible for the original item accepts or withholds the result. A worker can produce a proposal without gaining write access to the item.

## What happens?

1. On request, record the attempt, original item, relevant input revision and authority needed at acceptance.
2. On return, match the attempt and resolve its original item. An unknown attempt, deleted target or lost authority prevents an update.
3. At the write boundary, check that the attempt is still undecided, the basis is current and the action is permitted. Make the update and the final decision together. Return the recorded outcome on repeated delivery.

## What can go wrong?

A translator starts work on page A, then opens B. A colleague edits A. The translation for the old revision can never overwrite the new text or appear on B.

## Product choices

Which edits invalidate a result? Can a superseded result be retained for comparison? A product may discard it instead. Decide separately whether an accepted draft can be [published](../concepts/publication.md).
