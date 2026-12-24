# Authentication · Authentifizierung

Establish who is participating in an interaction.

**State.** Claimed identity, accepted evidence, verification outcome and validity period.

**Actions and principle.** Receive a claim, check the supplied evidence and establish a verified context or reject the claim. End the context on sign-out.

**Rule and variations.** An unverified claim cannot establish the actor. Products choose the evidence and when to check again.

**Password sign-in.** Use [Authenticating](../upstream/sync-engine/Authenticating.md) for this variant. Registration establishes a unique username. A successful password change invalidates the old password for the next sign-in. An unsuccessful attempt establishes no identity.

**Application choices.** A product may delegate verification to an identity provider. Decide separately whether changing the password ends existing [sessions](session.md). The example’s length limits are product choices.

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
