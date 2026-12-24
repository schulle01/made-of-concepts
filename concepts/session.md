# Session · Sitzung

Keep related interactions in a consistent context for a limited span.

**State.** Session identity, bound context, validity and end condition.

**Actions and principle.** Open a session with a selected context, reuse it for related steps and end or revalidate it when the context changes.

**Rule and variations.** An interaction cannot silently switch to a different participant or account. Products choose duration and renewal conditions.

**Fixed lifetime.** Use [Sessioning](../upstream/sync-engine/Sessioning.md) for this variant. A session resolves to one subject before its cutoff. At the cutoff or after explicit termination it no longer resolves. Ending one session leaves the subject’s other sessions alone.

**Application choices.** If the session also selects a tool profile, record that choice separately. A change of profile must not redirect a result already in flight.

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
