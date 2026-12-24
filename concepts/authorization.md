# Authorization · Autorisierung

Decide whether an actor may perform an action on a target under the applicable conditions.

[Full specification](../specifications/Authorizing.md)

**Principle.** An adviser starts an assessment and later loses the required access. When the result arrives, its [binding](job-binding.md) still matches. The owner denies the update and leaves the case intact.

**Variations.** Model each permitted action separately. Decide whether current access suffices or the [original grant](revocation.md) must still hold.

**Composition.** The policy owner issues and withdraws grants and keeps group-derived permissions current. The protected operation checks the exact actor, action and target together with the effect. A previous answer cannot authorize a later write.

**Another use.** A direct share and team membership independently permit reading a file. Withdrawing the direct share leaves team access intact. Neither grants editing.

**References.** [Sharing](../upstream/conceptbox/Sharing.md) covers a share. This design checks the remaining routes for the requested action.

**Source comparison.** [Déjà Vu Authorization](https://github.com/deja-vu-platform/deja-vu/blob/f10593a34606de750702037052baa41649e3620b/packages/catalog/authorization/README.md). The owner and viewer distinction fits simple resource sharing. Action-specific permissions and a withdrawn grant on delayed work need additional rules.

**Recipe.** [Delayed work](../recipes/delayed-work.md)

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
