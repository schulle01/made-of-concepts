# Publication · Veröffentlichung

Identify the last confirmed edition for an audience and destination while work on other revisions continues.

[Full specification](../specifications/Publishing.md)

**Principle.** Readers have edition A. Selecting B leaves A listed. A failed release keeps A. A new attempt succeeds and B becomes current. A late confirmation for B cannot undo a later release of C.

**Variations.** Choose the destination, audience, approval and expiry rules. Each destination and audience pair has one channel. A timeout leaves the attempt pending and blocks a replacement on that channel.

**Composition.** The publisher checks permission and [approval](approval.md) for the exact [revision](versioning.md) at activation. Repeated selection gives no permission to send again. Only a trusted outcome for this attempt can settle it. The listing gives the last confirmed edition. [Reconcile](reconciliation.md) an uncertain delivery before retrying. Access, expiry and withdrawal remain separate decisions.

**Another use.** An internal handbook can advance to B while the public edition remains at A. Each channel has its own confirmation.

**References.** The [source comparison](../REUSE.md) explains why immediate posting is insufficient. See [Controlled publication](../recipes/controlled-publication.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
