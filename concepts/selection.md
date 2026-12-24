# Selection · Auswahl

Restrict a task to an explicit subset of available items.

**State.** Eligible items, chosen references and selection scope.

**Actions and principle.** Offer eligible items, choose two and pass their references onward. If one disappears, report the gap before continuing.

**Rule and variations.** A missing choice never expands the selection. Products choose defaults, cardinality and replacement rules.

**Source comparison.** [Selecting](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/selecting/spec.md). This variation gives a group one shared current item. A private set of attachments for one request needs different scope and cardinality.

**TypeScript example.** [MIT Sync Engine · in-memory implementation at `86145eb4`](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/selecting/selecting.memory.ts). Tracks a single current item per scope. Use a different rule for multiple simultaneous choices.

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
