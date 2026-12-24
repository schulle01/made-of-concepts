# Selection · Auswahl

Restrict a task to an explicit subset of available items.

**State.** Eligible items, chosen references and selection scope.

**Actions and principle.** Offer eligible items, record a choice and use the exact references the user selected.

**Rule and variations.** A missing choice never expands the selection. Products choose defaults, cardinality and replacement rules.

**One current item.** Use [Selecting](../upstream/sync-engine/Selecting.md) for this variant. Choose B after A in the same workspace and only B is current. Another workspace keeps its own choice. Replacement and clearing remove the old selection from both the stored and current sets. Clearing an empty selection fails.

**Application choices.** For a private choice of two attachments, bind both references to the request. If one file disappears, report it before proceeding. Never substitute every available file for an empty selection.

**TypeScript example.** [MIT Sync Engine · in-memory implementation at `86145eb4`](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/selecting/selecting.memory.ts). Tracks a single current item per scope. Use a different rule for multiple simultaneous choices.

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
