# Controlled publication

[Recipes](README.md) · [All concepts](../INDEX.md)

A reviewer approves a particular revision while an editor continues working.

[Versioning](../concepts/versioning.md) identifies the candidate. [Approval](../concepts/approval.md) covers a specific change. [Publication](../concepts/publication.md) records the last confirmed edition for an audience and destination.

## Who decides?

The publication component owns the confirmed listing. The destination controls what readers can actually see. Reviewers decide on a named candidate. A later edit cannot move that approval to another candidate.

## What happens?

1. Select a saved revision and the intended destination. Record the review against that revision.
2. Choose an attempt for that revision and channel. Repeating `select` returns the same release, even after completion. Selection alone never authorizes a send.
3. The publisher checks permission for the exact revision and channel as it accepts the pending attempt for dispatch. It records acceptance and commits to dispatch in one step. Concurrent or repeated requests for that attempt return the recorded decision without another dispatch.
4. Report success only when the destination confirms the intended revision for that attempt. A known rejection leaves the previous publication under its prior conditions.

## What can go wrong?

A timeout leaves the outcome open. The destination may already serve the new edition while the listing still names the previous one. [Reconcile](../concepts/reconciliation.md) the outcome of that exact attempt before retrying. The same edition may already be live from another attempt. A late confirmation for an older request must not displace a newer release.

## Product choices

Choose who may approve, which changes require fresh approval and whether the live revision can expire. A single-person workflow may omit a separate reviewer.
