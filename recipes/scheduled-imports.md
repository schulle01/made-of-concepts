# Scheduled imports

[Recipes](README.md) · [All concepts](../INDEX.md)

A recurring feed changes. Some items are missing from the latest response.

[Scheduling](../concepts/scheduling.md) identifies the due period. [Import](../concepts/import.md) stages input. [Reconciliation](../concepts/reconciliation.md) compares qualified reports about the same fact. [Publication](../concepts/publication.md) records the confirmed edition.

## Who decides?

Catalogue management owns the published view. The source owner checks the date, scope, coverage and authority of each input. A timer can request work without deciding which data is trustworthy.

## What happens?

1. Identify the source and period, then reuse the existing run if it already exists. Retrieve and stage the candidate separately from published data.
2. The source owner rates the evidence for each question. Only verified complete coverage can justify an explicit finding of absence from the feed. Compare reports for the same scope and time. Leave conflicting conclusive findings unresolved.
3. Publish the accepted snapshot and its coverage together. Preserve the previous view on failure and show when it was last confirmed.

## What can go wrong?

A truncated response contains half the usual entries. The owner marks coverage incomplete and leaves the published snapshot intact. Even a verified omission only establishes absence from the feed.

## Product choices

Define what proves completeness, which changes need review and how to [resume interrupted work](../concepts/resumption.md). An unchanged snapshot can receive new [freshness evidence](../concepts/freshness-evidence.md).
