# Authentication · Authentifizierung

Establish who is participating in an interaction.

**State.** Claimed identity, accepted evidence, verification outcome and validity period.

**Actions and principle.** Receive a claim, check the supplied evidence and establish a verified context or reject the claim. End the context on sign-out.

**Rule and variations.** An unverified claim cannot establish the actor. Products choose the evidence and when to check again.

**Source comparison.** [Authenticating](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/authenticating/spec.md). A concrete specialization for password-based sign-in. A service relying on an external identity provider can leave the verification method to that provider.

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
