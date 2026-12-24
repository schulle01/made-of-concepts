# Identity · Identität

Recognize the same subject across interactions even when display attributes change.

[Full specification](../specifications/Identifying.md)

**Principle.** Two directories issue the same subject key to different people named River. One person changes their name. Each original issuer and key still resolves to its own identity.

**Variations.** Choose the identifier namespace and retirement policy. This variant assumes a retired key cannot be reassigned. Recycled keys need a generation as well.

**Composition.** The directory owner accepts verified issuer data, orders name changes and checks active status before use. A repeated registration cannot undo a rename or retirement. [Authentication](authentication.md) establishes who is present.

**Another use.** A museum and a library both issue card 17. Reprinting the library card after a name change preserves its borrowing history without joining the museum record.

**References.** ConceptBox [Registering](../upstream/conceptbox/Registering.md) covers local username uniqueness. Here the stable pair is issuer and key.

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
