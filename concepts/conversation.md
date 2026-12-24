# Conversation · Konversation

Keep a shared exchange understandable across visits.

[Full specification](../specifications/Conversing.md)

**Principle.** A participant opens a thread, asks a question and receives a reply. On reopening, a reader sees both in context. If the author withdraws the question, a marker still explains what the reply refers to.

**Variations.** Choose visibility, retention and whether withdrawal leaves a gap or a marker. This design keeps the marker and orders contributions by time, then identity.

**Composition.** The application checks [Authorization](authorization.md) for each visit and supplies the author and posting time. Conversation owns the thread and deduplicates contributions by identity. After a lost reply, inspect the thread. [Dialogue](dialogue.md) decides which question to ask next.

**Another use.** A repair team records a fault and a technician's answer on one machine's thread. A withdrawn report leaves the answer attached to its original place.

**References.** [Commenting](../upstream/sync-engine/Commenting.md) uses a common target and removes retracted comments. This variant binds replies to a thread and retains a marker. The [Message Board](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/recipe/message-board/spec.md) combines posts and comments for a shared exchange. See [reuse decisions](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
