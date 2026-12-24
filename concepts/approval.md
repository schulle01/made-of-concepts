# Approval · Freigabe

Permit a specific proposal or transition once its conditions hold.

**State.** Subject and revision, approving authority, conditions, evidence and outcome.

**Actions and principle.** Check the proposed state, grant or withhold approval and check that the same state is still covered before proceeding.

**Rule and variations.** Approval cannot silently transfer to a changed proposal. Products choose required evidence and who can approve.

**Assigned reviewer.** Start with [Approving](../upstream/sync-engine/Approving.md) and add the withdrawal rule below. A requester names a different reviewer. Only one review per subject can be pending. The reviewer can approve it or give a reason for rejection. The requester can withdraw it. A second decision fails.

**Local rule for withdrawal.** The source defines a withdrawal action but omits its result from `ReviewStatus`. Add `WITHDRAWN` as a terminal state. Only the requester can move a `PENDING` review to `WITHDRAWN`. Set `decidedAt` to the withdrawal time. Both `_get` and `_history` show that outcome. Remove the review from `_pendingFor` and allow a fresh request for the subject. A late decision on the withdrawn review fails and leaves the new review untouched.

**Application choices.** Use the proposal and revision together as the subject. Approval of draft 7 leaves draft 8 unapproved. The owner checks that binding again at publication. Automated approval needs its own decision rule.

**TypeScript example.** [MIT Sync Engine · in-memory implementation at `86145eb4`](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/approving/approving.memory.ts). Indexes pending reviews by subject and reviewer. Durable storage is a separate choice.

**Recipe.** [Controlled publication](../recipes/controlled-publication.md)

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
