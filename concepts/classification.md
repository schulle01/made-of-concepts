# Classification · Klassifikation

Sort inputs into defined categories for further handling.

[Full specification](../specifications/Classifying.md)

**Principle.** A team renames “urgent” to “priority”. Assignments follow the category identity. When the eligibility rule changes, the team can see which items used the old criteria and decide what to reassess.

**Variations.** Choose one or several labels and whether to allow uncertainty. This variant assigns a single category when exactly one criterion matches. Overlap and no match both call for clarification.

**Composition.** The catalogue supplies stable category identities, current names and a fixed rule version at inspection. The classifier records the comparison once per item revision and version. Check that result after a lost reply. [Clarification](clarification.md) can supply facts for a fresh revision before routing.

**Another use.** A librarian classifies a recording by language. A bilingual recording matches two categories and goes to a librarian for clarification under the same single-category rule.

**References.** [Labeling](../upstream/sync-engine/Labeling.md) and its [source](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/labeling/spec.md) preserve applications through renaming. Classification also records why a particular rule version matched or left a choice open. See [reuse decisions](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
