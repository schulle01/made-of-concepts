# Controlled publication

[Recipes](README.md) · [All concepts](../INDEX.md)

A reviewer approves a particular revision while an editor continues working.

[Versioning](../concepts/versioning.md) identifies the candidate. [Approval](../concepts/approval.md) covers a specific change. [Publication](../concepts/publication.md) determines what the audience can see.

## Who decides?

The publication component owns the audience-facing version. Reviewers decide on a named candidate. A later edit cannot move that approval to another candidate.

## What happens?

1. Select a saved revision and the intended destination. Record the review against that revision.
2. When publication is requested, check that the exact revision and destination remain permitted. Select one release attempt for that revision and channel. Send it for activation only once.
3. Report success only when the destination confirms the intended revision. A known rejection leaves the previous publication under its prior conditions.

## What can go wrong?

A timeout leaves the outcome open. [Reconcile](../concepts/reconciliation.md) the outcome of that exact attempt before retrying. The same edition may already be live from another attempt. A late confirmation for an older request must not displace a newer release.

## Product choices

Choose who may approve, which changes require fresh approval and whether the live revision can expire. A single-person workflow may omit a separate reviewer.
