# Approval · Freigabe

Permit a specific proposal or transition once its conditions hold.

[Full specification](../specifications/SeekingApproval.md)

**Principle.** A requester withdraws the review of draft 7 and submits it again. A late approval for the withdrawn request fails. The new reviewer can still decide the fresh request.

**Variations.** Choose the required evidence and eligible reviewers. Bind the proposal to its revision and scope. Automated decisions need their own policy.

**Composition.** The requester chooses a different reviewer. Only the requester can withdraw. Only the assigned reviewer can approve or reject. The [publisher](publication.md) checks that the exact proposal remains eligible at release. Approval of draft 7 leaves draft 8 unapproved.

**Another use.** A manager rejects a travel budget with a reason. The revised amount gets a separate submission. The original rejection remains visible.

**References.** [Approving](../upstream/sync-engine/Approving.md) defines withdrawal but omits its result from `ReviewStatus`. This local contract makes `WITHDRAWN` terminal, records `decidedAt`, removes it from `_pendingFor` and shows it in `_get` and `_history`. Its submission identity also distinguishes a retry from a new request.

**TypeScript example.** [MIT Sync Engine · in-memory implementation at `86145eb4`](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/approving/approving.memory.ts). Indexes pending reviews by subject and reviewer. Durable storage is a separate choice.

**Recipe.** [Controlled publication](../recipes/controlled-publication.md)

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
