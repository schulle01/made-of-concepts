# Approval · Freigabe

Permit a specific proposal or transition once its conditions hold.

**State.** Subject and revision, approving authority, conditions, evidence and outcome.

**Actions and principle.** Check the proposed state, grant or withhold approval and check that the same state is still covered before proceeding.

**Rule and variations.** Approval cannot silently transfer to a changed proposal. Products choose required evidence and who can approve.

**Source comparison.** [Approving](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/approving/spec.md). Use this variation when a second person must decide. It disallows self-approval. A rule-based approval with no assigned reviewer has a different decision maker.

**TypeScript example.** [MIT Sync Engine · in-memory implementation at `86145eb4`](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/approving/approving.memory.ts). Indexes pending reviews by subject and reviewer. Durable storage is a separate choice.

**Recipe.** [Controlled publication](../recipes/controlled-publication.md)

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
