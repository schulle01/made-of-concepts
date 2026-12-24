# All concepts

[Made of Concepts](README.md) · [Recipes](recipes/README.md) · [Guide](GUIDE.md) · [Sources](SOURCES.md) · [Reuse decisions](REUSE.md)

Start with a [recipe](recipes/README.md) for a whole interaction. Search below by purpose, English name or German term for a single behavior. The concept page explains the scope and product choices. The last column opens the exact specification. Seven definitions come directly from the [MIT-SDG source collection](upstream/README.md).

[Machine-readable catalog](catalog.tsv) · UTF-8, tab-separated, one entry per line. The first five rows after the header are recipes. Paths are relative to the repository root. Aliases include original design names. For Registering, check the project name to distinguish usernames from event occurrences. Check the linked entry for precise behavior.

## Delayed results and publication

| Concept | German term | Purpose | Specification |
| --- | --- | --- | --- |
| [Job Binding](concepts/job-binding.md) | Auftragsbindung | Keep a result tied to the work that requested it, even when the user has moved on. | [BindingJobs](specifications/BindingJobs.md) |
| [Versioning](concepts/versioning.md) | Versionierung | Distinguish states of the same object so work based on one state cannot silently replace another. | [Versioning](specifications/Versioning.md) |
| [Authorization](concepts/authorization.md) | Autorisierung | Decide whether an actor may perform an action on a target under the applicable conditions. | [Authorizing](specifications/Authorizing.md) |
| [Publication](concepts/publication.md) | Veröffentlichung | Identify the last confirmed edition for an audience and destination while work on other revisions continues. | [Publishing](specifications/Publishing.md) |

## Workspace and interaction

| Concept | German term | Purpose | Specification |
| --- | --- | --- | --- |
| [Conversation](concepts/conversation.md) | Konversation | Keep a shared exchange understandable across visits. | [Conversing](specifications/Conversing.md) |
| [Template](concepts/template.md) | Vorlage | Start new work from a reusable example. | [Instantiating](specifications/Instantiating.md) |
| [Navigation](concepts/navigation.md) | Navigation | Move between reachable places without losing orientation. | [Navigating](specifications/Navigating.md) |
| [Detail View](concepts/detail-view.md) | Detailansicht | Inspect one item while retaining its surrounding context. | [Inspecting](specifications/Inspecting.md) |
| [Design System](concepts/design-system.md) | Gestaltungssystem | Give equivalent interactions a consistent appearance and meaning. | [Styling](specifications/Styling.md) |
| [Onboarding](concepts/onboarding.md) | Einführung | Give a person the guidance needed at first use. | [Onboarding](specifications/Onboarding.md) |
| [Bookmark](concepts/bookmark.md) | Lesezeichen | Return quickly to an item without changing the item itself. | [Bookmarking](specifications/Bookmarking.md) |

## Records and lifecycle

| Concept | German term | Purpose | Specification |
| --- | --- | --- | --- |
| [Record](concepts/record.md) | Akte | Keep facts, supporting material and decisions together for one subject. | [Recording](specifications/Recording.md) |
| [Process Instance](concepts/process-instance.md) | Vorgang | Track one course of work from start to outcome. | [Proceeding](specifications/Proceeding.md) |
| [Archiving](concepts/archiving.md) | Archivierung | Move inactive items out of active work while preserving their identity. | [Archiving](specifications/Archiving.md) |
| [Deadline](concepts/deadline.md) | Frist | Determine when a time-bound obligation becomes due. | [Expiring](upstream/sync-engine/Expiring.md) |
| [Deletion](concepts/deletion.md) | Löschung | Remove specified material and track what remains to be cleared. | [Trashing](upstream/sync-engine/Trashing.md) |
| [Job](concepts/job.md) | Auftrag | Hand over a bounded piece of work with a traceable outcome. | [Commissioning](specifications/Commissioning.md) |

## Advice and interpretation

| Concept | German term | Purpose | Specification |
| --- | --- | --- | --- |
| [Read Model](concepts/read-model.md) | Lesemodell | Present a view tailored to a question without changing the underlying facts. | [Projecting](specifications/Projecting.md) |
| [Validation](concepts/validation.md) | Validierung | Determine whether a proposed value or change meets its acceptance conditions. | [Validating](specifications/Validating.md) |
| [Selection](concepts/selection.md) | Auswahl | Restrict a task to an explicit subset of available items. | [Selecting](upstream/sync-engine/Selecting.md) |
| [Dialogue](concepts/dialogue.md) | Dialog | Use successive turns to reach a shared goal. | [Dialoguing](specifications/Dialoguing.md) |
| [Clarification](concepts/clarification.md) | Klärung | Resolve an ambiguity before drawing a conclusion. | [Clarifying](specifications/Clarifying.md) |
| [Research](concepts/research.md) | Recherche | Find relevant candidates and make the scope of the search clear. | [Researching](specifications/Researching.md) |
| [Assessment](concepts/assessment.md) | Bewertung | Judge how well a subject meets explicit criteria on a given basis. | [Assessing](specifications/Assessing.md) |
| [Retraction](concepts/retraction.md) | Rücknahme | Withdraw an earlier assertion when its basis no longer holds. | [Retracting](specifications/Retracting.md) |

## Catalogue and evidence

| Concept | German term | Purpose | Specification |
| --- | --- | --- | --- |
| [Catalogue](concepts/catalogue.md) | Katalog | Make a curated collection searchable by stable identity and distinguishing features. | [Cataloguing](specifications/Cataloguing.md) |
| [Dataset](concepts/dataset.md) | Datenbestand | Supply a defined collection for others to examine or compare. | [Snapshotting](specifications/Snapshotting.md) |
| [Retrieval](concepts/retrieval.md) | Abruf | Obtain material from a selected source with a known outcome. | [Retrieving](specifications/Retrieving.md) |
| [Import](concepts/import.md) | Import | Bring externally supplied information into a local working set. | [Importing](specifications/Importing.md) |
| [Evidence](concepts/evidence.md) | Nachweis | Let another person check which source supports a specific statement. | [Citing](specifications/Citing.md) |
| [Freshness Evidence](concepts/freshness-evidence.md) | Aktualitätsnachweis | Show when and how far information was last confirmed. | [ConfirmingFreshness](specifications/ConfirmingFreshness.md) |
| [Status Notice](concepts/status-notice.md) | Statushinweis | Draw attention to a condition that changes how information should be read. | [Alerting](upstream/sync-engine/Alerting.md) |
| [Validity](concepts/validity.md) | Gültigkeit | Decide whether a rule or statement applies at a particular point in time. | [DatingApplicability](specifications/DatingApplicability.md) |

## Review and decisions

| Concept | German term | Purpose | Specification |
| --- | --- | --- | --- |
| [Classification](concepts/classification.md) | Klassifikation | Sort inputs into defined categories for further handling. | [Classifying](specifications/Classifying.md) |
| [Extraction](concepts/extraction.md) | Extraktion | Turn source material into identifiable statements that can be checked. | [Extracting](specifications/Extracting.md) |
| [Review](concepts/review.md) | Prüfung | Examine whether a proposal is supported well enough for a decision. | [Reviewing](specifications/Reviewing.md) |
| [Decision](concepts/decision.md) | Entscheidung | Choose a course of action for a defined question and record why. | [Deciding](specifications/Deciding.md) |
| [Approval](concepts/approval.md) | Freigabe | Permit a specific proposal or transition once its conditions hold. | [SeekingApproval](specifications/SeekingApproval.md) |
| [Reconciliation](concepts/reconciliation.md) | Abgleich | Resolve discrepancies between observations of the same subject. | [Reconciling](specifications/Reconciling.md) |

## Scheduled and interrupted work

| Concept | German term | Purpose | Specification |
| --- | --- | --- | --- |
| [Scheduling](concepts/scheduling.md) | Zeitplanung | Determine which work should occur when. | [Scheduling](specifications/Scheduling.md) |
| [Timer](concepts/timer.md) | Zeitgeber | Notify a responsible component when a given time is reached. | [Signalling](specifications/Signalling.md) |
| [Worklist](concepts/worklist.md) | Arbeitsliste | Keep outstanding items visible and selectable for action. | [ListingWork](specifications/ListingWork.md) |
| [Continuation](concepts/continuation.md) | Fortsetzung | Carry an unfinished task forward from known progress. | [Continuing](specifications/Continuing.md) |
| [Resumption](concepts/resumption.md) | Wiederaufnahme | Assign one restart point to one worker after the effect of an interrupted step is known. | [Resuming](specifications/Resuming.md) |
| [Report](concepts/report.md) | Bericht | Summarize what happened within a defined scope and period. | [Reporting](specifications/Reporting.md) |

## Model access and external services

| Concept | German term | Purpose | Specification |
| --- | --- | --- | --- |
| [Configuration](concepts/configuration.md) | Konfiguration | Select settings appropriate to a context without changing the operation itself. | [Configuring](specifications/Configuring.md) |
| [Session](concepts/session.md) | Sitzung | Keep related interactions in a consistent context for a limited span. | [Sessioning](upstream/sync-engine/Sessioning.md) |
| [Reservation](concepts/reservation.md) | Reservierung | Hold finite capacity for one operation until its use is settled. | [Reserving](upstream/sync-engine/Reserving.md) |
| [Transfer](concepts/transfer.md) | Übertragung | Move selected content to the intended destination with a traceable outcome. | [Transferring](specifications/Transferring.md) |
| [Routing](concepts/routing.md) | Routing | Direct a request through a path allowed for its purpose. | [Routing](specifications/Routing.md) |
| [Inference](concepts/inference.md) | Inferenz | Produce a prediction or generated answer from supplied input and a selected model. | [Inferring](specifications/Inferring.md) |

## Identity and access

| Concept | German term | Purpose | Specification |
| --- | --- | --- | --- |
| [Identity](concepts/identity.md) | Identität | Recognize the same subject across interactions even when display attributes change. | [Identifying](specifications/Identifying.md) |
| [Authentication](concepts/authentication.md) | Authentifizierung | Establish who is participating in an interaction. | [Authenticating](upstream/sync-engine/Authenticating.md) |
| [Revocation](concepts/revocation.md) | Widerruf | End a previously granted authority, including its effect on pending work. | [Revoking](specifications/Revoking.md) |

## Storage and recovery

| Concept | German term | Purpose | Specification |
| --- | --- | --- | --- |
| [Repository](concepts/repository.md) | Repository | Give a domain owner a stable way to load and save its records. | [SavingRecords](specifications/SavingRecords.md) |
| [Transaction](concepts/transaction.md) | Transaktion | Make related changes succeed or fail together. | [Transacting](specifications/Transacting.md) |
| [Persistence](concepts/persistence.md) | Persistenz | Keep state available beyond the lifetime of the process that wrote it. | [Persisting](specifications/Persisting.md) |
| [Backup](concepts/backup.md) | Datensicherung | Preserve a recoverable copy of a defined state before loss or corruption. | [BackingUp](specifications/BackingUp.md) |
| [Restoration](concepts/restoration.md) | Wiederherstellung | Recover usable state from an earlier copy without reviving invalid changes. | [Restoring](specifications/Restoring.md) |
