# Transfer · Übertragung

Move selected content to the intended destination with a traceable outcome.

[Full specification](../specifications/Transferring.md)

**Principle.** An upload starts before its bytes arrive. If the final reply is lost, check the stored file by identity. Storage confirms arrival at that destination. A separate recipient may still need to confirm delivery.

**Variations.** Choose what counts as acknowledgement and when to clean up. Here delivery requires a recipient receipt. A storage-only product can stop at confirmed storage. Processing needs separate evidence.

**Composition.** The sender supplies the [selection](selection.md) and checks permission for the destination at dispatch. The destination deduplicates by transfer identity and verifies the exact content. After a lost reply, [reconcile](reconciliation.md) storage and receipt before repeating any irreversible effect. The recipient owns processing.

**Another use.** A print shop stores a poster file in its inbox. The operator’s receipt confirms that the shop received that exact file. Printing and shipping the posters are separate jobs.

**References.** [Storing](../upstream/conceptbox/Storing.md) distinguishes an unfinished upload from a stored file. Its download links work for anyone holding them. Choose access rules separately. [Déjà Vu Transfer](https://github.com/deja-vu-platform/deja-vu/blob/f10593a34606de750702037052baa41649e3620b/packages/catalog/transfer/README.md) moves value between accounts. Sending a document can leave the source intact. See [Reuse decisions](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
