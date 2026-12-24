# Revocation · Widerruf

End a previously granted authority, including its effect on pending work.

[Full specification](../specifications/Revoking.md)

**Principle.** An export is waiting under a share that the owner withdraws. Granting a new share tomorrow leaves that export blocked. An already committed export remains recorded.

**Variations.** Choose where an effect becomes irreversible. Decide which committed effects need [reconciliation](reconciliation.md) or compensation.

**Composition.** The [authorization owner](authorization.md) verifies that a grant exists and covers the proposed use. It records withdrawal and blocks waiting uses together with ending that grant. The effect owner commits once against that same decision. A replay grants no new dispatch. Other access paths are evaluated separately.

**Another use.** Withdrawing a courier’s pickup authority blocks pending pickups under that authority. A parcel already collected needs a separate return decision.

**References.** [Sharing](../upstream/conceptbox/Sharing.md) removes one share. This design also identifies uses bound to that exact share.

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
