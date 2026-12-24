# Authorization · Autorisierung

Decide whether an actor may perform an action on a target under the applicable conditions.

**Principle.** An adviser can request an assessment. Access is withdrawn while it runs. The result still matches the case, but the owner refuses to apply it.

**State.** Actor, action, scope, applicable grants and conditions. A delayed operation may also carry the authority under which it started.

**Actions.** Grant or withdraw permission. Evaluate the requested action in scope. For delayed changes, check the authority required at acceptance before applying the effect.

**Rule.** A denied action leaves the protected state unchanged. Permission for one action implies no permission for another. Products decide who may act, the scope and whether an earlier grant must still be valid.

**Two routes to one file.** An owner grants a direct share, then the recipient also joins a permitted group. Removing the direct share changes one grant. Evaluate group membership and the requested action again before claiming access has ended. See [Sharing](../upstream/conceptbox/Sharing.md).

**Source comparison.** [Déjà Vu Authorization](https://github.com/deja-vu-platform/deja-vu/blob/f10593a34606de750702037052baa41649e3620b/packages/catalog/authorization/README.md). The owner and viewer distinction fits simple resource sharing. Action-specific permissions and a withdrawn grant on delayed work need additional rules.

**Recipe.** [Delayed work](../recipes/delayed-work.md)

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
