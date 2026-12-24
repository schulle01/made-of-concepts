# Versioning · Versionierung

Distinguish states of the same object so work based on one state cannot silently replace another.

**Principle.** Two people start at revision 3. One corrects an input, making revision 4 current. The other submits work based on 3. The owner detects the mismatch before writing.

**State.** Object, current revision, expected revision for an operation and any retained versions with their identities.

**Actions.** Identify the basis when work starts. Compare it with the current revision when accepting a change. Record the resulting revision. Where supported, save and load named versions.

**Rule.** A revision identifies its basis within the object. Loading earlier content must not make an obsolete [job](job-binding.md) current again. Products choose which changes matter, what to keep and how to handle a mismatch.

**Recipe.** [Delayed work](../recipes/delayed-work.md)

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
