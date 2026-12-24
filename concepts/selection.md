# Selection · Auswahl

Restrict a task to an explicit subset of available items.

[Full specification](../upstream/sync-engine/Selecting.md)

**Principle.** A workshop chooses B after A. Only B is current in this workspace. Other workspaces retain their choice. Replacement and clearing remove the old selection. Clearing an empty selection fails.

**Variations.** The specification covers one shared choice per scope. Multiple simultaneous items require a set. Choose eligibility, defaults and cardinality explicitly.

**Composition.** The task owner checks eligibility and binds the exact choice when work starts. A missing selection cannot expand to every item. Changing focus later cannot redirect an existing [job](job-binding.md).

**Another use.** A curator selects one artwork for the shared preview. A private request with two attachments instead binds both references. If one disappears, report it before proceeding.

**References.** Adopted for shared focus. See the [original specification and license](../upstream/README.md).

**TypeScript example.** [MIT Sync Engine · in-memory implementation at `86145eb4`](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/selecting/selecting.memory.ts). Tracks a single current item per scope. Use a different rule for multiple simultaneous choices.

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
