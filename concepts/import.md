# Import · Import

Bring externally supplied information into a local working set.

**State.** Source, input generation, expected structure, coverage and accepted or rejected items.

**Actions and principle.** Receive a batch, check its structure and origin, then stage accepted items and expose gaps for review.

**Rule and variations.** Partial input remains distinguishable from a complete replacement. Products choose whether to admit valid subsets.

**Repeated delivery.** Give each delivery a stable occurrence identity and associate it with the feed. A duplicate registration is refused. Look up the recorded batch to distinguish a retry from an identity conflict. Registration alone says nothing about completeness or whether processing finished. Keep the registration for the full retry window. See Sync Engine [Registering](../upstream/sync-engine/Registering.md).

**Recipe.** [Scheduled imports](../recipes/scheduled-imports.md)

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
