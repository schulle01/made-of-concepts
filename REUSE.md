# Reuse decisions

[Guide](GUIDE.md) · [Concept index](INDEX.md) · [Sources](SOURCES.md) · [Original files and licenses](upstream/README.md)

These decisions cover the 59 concepts in this review. A match concerns behavior in a particular situation. The same label can describe different designs. Recheck the [live collections](SOURCES.md) when a requirement changes.

We compared the Sync Engine catalog (16 concepts and three recipes), 19 Déjà Vu entries, nine Software Concepts models and ten ConceptBox designs. We also consulted the Software Concept Design Forum and the [Alloy task and label examples](https://github.com/dpapathanasiou/concept-catalog/tree/a5286cb616d380de4d7a1932ab90fb6a57acb2a6/concepts) (references only). A missing match is limited to this review. The table names the most useful comparison or explains the gap.

## Adopt (7)

Use the complete specification for the named variant. The concept page explains its limits.

| Concept | Comparison | Decision |
| --- | --- | --- |
| [Authentication](concepts/authentication.md) | [Authenticating](upstream/sync-engine/Authenticating.md) | The model covers password registration, verification and change. External sign-in can use a provider. |
| [Deadline](concepts/deadline.md) | [Expiring](upstream/sync-engine/Expiring.md) | The deadline has lapsed at the cutoff. A timer and the effect of expiry remain separate. |
| [Deletion](concepts/deletion.md) | [Trashing](upstream/sync-engine/Trashing.md) | Restore and purge cover the undo phase. Track physical copies separately. |
| [Reservation](concepts/reservation.md) | [Reserving](upstream/sync-engine/Reserving.md) | An exclusive unit is consumed on fulfilment. Retries and pooled quantities need extra rules. |
| [Selection](concepts/selection.md) | [Selecting](upstream/sync-engine/Selecting.md) | Replacing one choice per scope fits shared focus. A set of attachments has different cardinality. |
| [Session](concepts/session.md) | [Sessioning](upstream/sync-engine/Sessioning.md) | Expiry and termination fit subject sessions. Retain the selected profile separately. |
| [Status Notice](concepts/status-notice.md) | [Alerting](upstream/sync-engine/Alerting.md) | An addressed alert needs acknowledgement. A status banner can clear on refresh. |

## Extend (17)

Use the local specification for the rule or scenario that goes beyond the comparison. A linked model covers part of the behavior. Job and Bookmark use original examples with external references.

| Concept | Comparison | Decision |
| --- | --- | --- |
| [Approval](concepts/approval.md) | [Approving](upstream/sync-engine/Approving.md) | Add the missing withdrawn state so a fresh request is possible and history preserves the earlier outcome. |
| [Authorization](concepts/authorization.md) | [Sharing](upstream/conceptbox/Sharing.md) | Check independent grants and the requested action after a share is removed. |
| [Bookmark](concepts/bookmark.md) | [Favorite](https://forum.essenceofsoftware.com/t/favorite-media-in-which-a-user-saves-item-for-later-review/30) | A saved shortcut has no public score and grants no continuing access. |
| [Classification](concepts/classification.md) | [Labeling](upstream/sync-engine/Labeling.md) | Keep assignments on rename and record the criteria used to make them. |
| [Conversation](concepts/conversation.md) | [Commenting](upstream/sync-engine/Commenting.md) | Bind replies to one thread and decide how withdrawn replies affect context. |
| [Evidence](concepts/evidence.md) | [Auditing](upstream/sync-engine/Auditing.md) | Detect conflicting replays of a check and preserve the specific source passage. |
| [Identity](concepts/identity.md) | ConceptBox [Registering](upstream/conceptbox/Registering.md) | Distinguish local username uniqueness from identity across issuers. |
| [Import](concepts/import.md) | Sync Engine [Registering](upstream/sync-engine/Registering.md) | Distinguish a duplicate delivery from an incomplete batch. |
| [Inference](concepts/inference.md) | [Reasoning](upstream/conceptbox/Reasoning.md) | Separate a partial answer from a concluded or abandoned one. |
| [Job](concepts/job.md) | [Task](https://github.com/deja-vu-platform/deja-vu/blob/f10593a34606de750702037052baa41649e3620b/packages/catalog/task/README.md) | Distinguish claiming a task, retrying acceptance and completing it. |
| [Job Binding](concepts/job-binding.md) | [Reasoning](upstream/conceptbox/Reasoning.md) | Match the original input revision even when two questions have the same subject. |
| [Read Model](concepts/read-model.md) | [Auditing](upstream/sync-engine/Auditing.md) | Use trail positions to expose gaps and avoid counting a replay twice. |
| [Report](concepts/report.md) | [Tallying](upstream/sync-engine/Tallying.md) | Count accepted outcomes once and preserve exceptions individually. |
| [Review](concepts/review.md) | [Approving](upstream/sync-engine/Approving.md) | Keep the original objection when a new revision receives a different decision. |
| [Revocation](concepts/revocation.md) | [Sharing](upstream/conceptbox/Sharing.md) | Withdrawing one share need not remove access through another route. |
| [Transfer](concepts/transfer.md) | [Storing](upstream/conceptbox/Storing.md) | Distinguish starting an upload, storing the file and confirming delivery. |
| [Worklist](concepts/worklist.md) | [Alerting](upstream/sync-engine/Alerting.md) | Rebuild a missing reminder from the review and check progress separately. |

## Keep (35)

Use the independent local specification. The closest design serves a different purpose or leaves the key decision open.

| Concept | Comparison | Decision |
| --- | --- | --- |
| [Archiving](concepts/archiving.md) | [Trashing](upstream/sync-engine/Trashing.md) | An archive retains records for reopening. Purge can make recovery impossible. |
| [Assessment](concepts/assessment.md) | [Rating](https://github.com/deja-vu-platform/deja-vu/blob/f10593a34606de750702037052baa41649e3620b/packages/catalog/rating/README.md) | A crowd average cannot explain a judgment against evidence and explicit criteria. |
| [Backup](concepts/backup.md) | [Storing](upstream/conceptbox/Storing.md) | A stored file alone cannot establish the scope or consistency of a recovery point. |
| [Catalogue](concepts/catalogue.md) | [Property](https://github.com/deja-vu-platform/deja-vu/blob/f10593a34606de750702037052baa41649e3620b/packages/catalog/property/README.md) | Filtering attributes helps discovery. A catalog also needs stable references to earlier entries. |
| [Clarification](concepts/clarification.md) | [Reasoning](upstream/conceptbox/Reasoning.md) | Producing an answer cannot decide which facts still require a human response. |
| [Configuration](concepts/configuration.md) | No close match | No reviewed design resolves defaults by context and preserves settings for work already started. |
| [Continuation](concepts/continuation.md) | Sync Engine [Registering](upstream/sync-engine/Registering.md) | Detecting duplicate occurrences does not locate the last confirmed effect. |
| [Dataset](concepts/dataset.md) | [Property](https://github.com/deja-vu-platform/deja-vu/blob/f10593a34606de750702037052baa41649e3620b/packages/catalog/property/README.md) | Object attributes do not say which population a snapshot covers or what an omission means. |
| [Decision](concepts/decision.md) | [Approving](upstream/sync-engine/Approving.md) | Choosing among alternatives with reasons is broader than accepting or rejecting a request. |
| [Design System](concepts/design-system.md) | No close match | No reviewed entry governs the meaning of repeated visual cues across different controls. |
| [Detail View](concepts/detail-view.md) | [Selecting](upstream/sync-engine/Selecting.md) | A current selection does not specify which fields to show or how to handle a missing target. |
| [Dialogue](concepts/dialogue.md) | [Chat](https://github.com/deja-vu-platform/deja-vu/blob/f10593a34606de750702037052baa41649e3620b/packages/catalog/chat/README.md) | Message exchange leaves the conversational goal, unanswered questions and handover open. |
| [Extraction](concepts/extraction.md) | [Reasoning](upstream/conceptbox/Reasoning.md) | A completed answer alone gives no field-level provenance or treatment of missing values. |
| [Freshness Evidence](concepts/freshness-evidence.md) | [Expiring](upstream/sync-engine/Expiring.md) | A cutoff cannot establish which records a successful observation actually covered. |
| [Navigation](concepts/navigation.md) | [Permalink](https://github.com/alcinocunha/SoftwareConcepts/blob/87d3e6df6eb0af2509da15f2d9b194a6fe6f4489/Concepts/Permalink.md) | A stable address does not determine focus order or a fallback after a control disappears. |
| [Onboarding](concepts/onboarding.md) | [Inviting](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/inviting/spec.md) | Accepting an invitation says nothing about first-use progress or when guidance should recur. |
| [Persistence](concepts/persistence.md) | [Storing](upstream/conceptbox/Storing.md) | A completed file upload cannot define durability for all accepted writes after a restart. |
| [Process Instance](concepts/process-instance.md) | [Task](https://github.com/deja-vu-platform/deja-vu/blob/f10593a34606de750702037052baa41649e3620b/packages/catalog/task/README.md) | Completing a task does not track a multi-stage instance or its terminal outcome. |
| [Publication](concepts/publication.md) | [Posting](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/catalog/entries/concept/posting/spec.md) | Publishing a message immediately omits staged revisions, activation and failed replacement. |
| [Reconciliation](concepts/reconciliation.md) | [Auditing](upstream/sync-engine/Auditing.md) | A local event history cannot settle a conflicting observation at an external destination. |
| [Record](concepts/record.md) | [Auditing](upstream/sync-engine/Auditing.md) | An event trail alone cannot organize correctable statements and supporting material for one case. |
| [Repository](concepts/repository.md) | [Storing](upstream/conceptbox/Storing.md) | File storage leaves the record owner, update conflicts and storage contract unspecified. |
| [Research](concepts/research.md) | [Label](https://github.com/deja-vu-platform/deja-vu/blob/f10593a34606de750702037052baa41649e3620b/packages/catalog/label/README.md) | Finding tagged items cannot establish source coverage or a stopping condition. |
| [Restoration](concepts/restoration.md) | [Trashing](upstream/sync-engine/Trashing.md) | Undoing a removal differs from recovering a snapshot and reconciling later revocations. |
| [Resumption](concepts/resumption.md) | [Reasoning](upstream/conceptbox/Reasoning.md) | Listing unfinished prompts cannot establish which external effects already occurred. |
| [Retraction](concepts/retraction.md) | [Commenting](upstream/sync-engine/Commenting.md) | Removing a reply from a thread does not withdraw dependent claims or explain a correction. |
| [Retrieval](concepts/retrieval.md) | [Storing](upstream/conceptbox/Storing.md) | A download link cannot distinguish a failed fetch from confirmed absence at the source. |
| [Routing](concepts/routing.md) | No close match | No reviewed design chooses an eligible destination and preserves constraints on fallback. |
| [Scheduling](concepts/scheduling.md) | [Schedule](https://github.com/deja-vu-platform/deja-vu/blob/f10593a34606de750702037052baa41649e3620b/packages/catalog/schedule/README.md) | Finding a shared meeting time differs from deciding which recurring work is due after downtime. |
| [Template](concepts/template.md) | No close match | A project scaffold illustrates reuse but does not model independent copies after editing. |
| [Timer](concepts/timer.md) | [Expiring](upstream/sync-engine/Expiring.md) | Testing the clock does not deliver a wake-up or handle a delayed signal. |
| [Transaction](concepts/transaction.md) | [Reserving](upstream/sync-engine/Reserving.md) | A single exclusive claim leaves the commit boundary across several related changes open. |
| [Validation](concepts/validation.md) | [Approving](upstream/sync-engine/Approving.md) | Checking a constraint can report a violation without giving anyone authority to proceed. |
| [Validity](concepts/validity.md) | [Expiring](upstream/sync-engine/Expiring.md) | A single cutoff cannot represent an effective start, a date range and unknown applicability. |
| [Versioning](concepts/versioning.md) | [Auditing](upstream/sync-engine/Auditing.md) | Event order alone cannot detect an edit based on a superseded revision. |
