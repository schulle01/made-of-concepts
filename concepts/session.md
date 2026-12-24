# Session · Sitzung

Keep related interactions in a consistent context for a limited span.

[Full specification](../upstream/sync-engine/Sessioning.md)

**Principle.** A reader signs in on two devices. Ending the first session leaves the second active. At its cutoff the second no longer resolves to the reader either.

**Variations.** Choose the duration and renewal policy. The specification covers one subject per session with a fixed cutoff and explicit termination.

**Composition.** Open the session for the verified [identity](identity.md). The interaction owner checks it at use and ends or revalidates the context on account change. Store selected profiles separately. A later profile switch cannot redirect a pending [result](job-binding.md).

**Another use.** A shared kiosk ends its current session between visitors. A later visitor cannot continue under the previous visitor’s identity.

**References.** Adopted for fixed-lifetime subject sessions. See the [original specification and license](../upstream/README.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
