# Authentication · Authentifizierung

Establish who is participating in an interaction.

[Full specification](../upstream/sync-engine/Authenticating.md)

**Principle.** A reader changes a password. The new password verifies on the next sign-in. The old one fails, so a claim made with it establishes no identity.

**Variations.** This variant uses unique usernames and password verification. The length limits belong to this example. When several inputs fail together the original does not specify which refusal takes precedence. The account stays unchanged. External sign-in may delegate evidence checks to a provider.

**Composition.** The sign-in owner establishes an actor only after successful verification. Decide separately when to recheck evidence and whether changing a password ends other [sessions](session.md). Sign-out ends the relevant context.

**Another use.** A volunteer portal verifies a coordinator’s account. Permission to edit the rota is a separate [authorization](authorization.md) decision.

**References.** Adopted for password sign-in. See the [original specification and license](../upstream/README.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
