# All concepts

[Made of Concepts](README.md) · [Recipes](recipes/README.md) · [Guide](GUIDE.md) · [Sources](SOURCES.md) · [Reuse decisions](REUSE.md)

Start with a [recipe](recipes/README.md) for a whole interaction. Search below by purpose, English name or German term for a single behavior.

[Machine-readable catalog](catalog.tsv) · UTF-8, tab-separated, one entry per line. The first five rows after the header are recipes. Paths are relative to the repository root. Aliases include original design names. For Registering, check the project name to distinguish usernames from event occurrences. Check the linked entry for precise behavior.

## Delayed results and publication

| Concept | German term | Purpose |
| --- | --- | --- |
| [Job Binding](concepts/job-binding.md) | Auftragsbindung | Keep a result tied to the work that requested it, even when the user has moved on. |
| [Versioning](concepts/versioning.md) | Versionierung | Distinguish states of the same object so work based on one state cannot silently replace another. |
| [Authorization](concepts/authorization.md) | Autorisierung | Decide whether an actor may perform an action on a target under the applicable conditions. |
| [Publication](concepts/publication.md) | Veröffentlichung | Identify the last confirmed edition for an audience and destination while work on other revisions continues. |

## Workspace and interaction

| Concept | German term | Purpose |
| --- | --- | --- |
| [Conversation](concepts/conversation.md) | Konversation | Keep a shared exchange understandable across visits. |
| [Template](concepts/template.md) | Vorlage | Start new work from a reusable example. |
| [Navigation](concepts/navigation.md) | Navigation | Move between reachable places without losing orientation. |
| [Detail View](concepts/detail-view.md) | Detailansicht | Inspect one item while retaining its surrounding context. |
| [Design System](concepts/design-system.md) | Gestaltungssystem | Give equivalent interactions a consistent appearance and meaning. |
| [Onboarding](concepts/onboarding.md) | Einführung | Give a person the guidance needed at first use. |
| [Bookmark](concepts/bookmark.md) | Lesezeichen | Return quickly to an item without changing the item itself. |

## Records and lifecycle

| Concept | German term | Purpose |
| --- | --- | --- |
| [Record](concepts/record.md) | Akte | Keep facts, supporting material and decisions together for one subject. |
| [Process Instance](concepts/process-instance.md) | Vorgang | Track one course of work from start to outcome. |
| [Archiving](concepts/archiving.md) | Archivierung | Move inactive items out of active work while preserving their identity. |
| [Deadline](concepts/deadline.md) | Frist | Determine when a time-bound obligation becomes due. |
| [Deletion](concepts/deletion.md) | Löschung | Remove specified material and track what remains to be cleared. |
| [Job](concepts/job.md) | Auftrag | Hand over a bounded piece of work with a traceable outcome. |

## Advice and interpretation

| Concept | German term | Purpose |
| --- | --- | --- |
| [Read Model](concepts/read-model.md) | Lesemodell | Present a view tailored to a question without changing the underlying facts. |
| [Validation](concepts/validation.md) | Validierung | Determine whether a proposed value or change meets its acceptance conditions. |
| [Selection](concepts/selection.md) | Auswahl | Restrict a task to an explicit subset of available items. |
| [Dialogue](concepts/dialogue.md) | Dialog | Use successive turns to reach a shared goal. |
| [Clarification](concepts/clarification.md) | Klärung | Resolve an ambiguity before drawing a conclusion. |
| [Research](concepts/research.md) | Recherche | Find relevant candidates and make the scope of the search clear. |
| [Assessment](concepts/assessment.md) | Bewertung | Judge how well a subject meets explicit criteria on a given basis. |
| [Retraction](concepts/retraction.md) | Rücknahme | Withdraw an earlier assertion when its basis no longer holds. |

## Catalogue and evidence

| Concept | German term | Purpose |
| --- | --- | --- |
| [Catalogue](concepts/catalogue.md) | Katalog | Make a curated collection searchable by stable identity and distinguishing features. |
| [Dataset](concepts/dataset.md) | Datenbestand | Supply a defined collection for others to examine or compare. |
| [Retrieval](concepts/retrieval.md) | Abruf | Obtain material from a selected source with a known outcome. |
| [Import](concepts/import.md) | Import | Bring externally supplied information into a local working set. |
| [Evidence](concepts/evidence.md) | Nachweis | Let another person check which source supports a specific statement. |
| [Freshness Evidence](concepts/freshness-evidence.md) | Aktualitätsnachweis | Show when and how far information was last confirmed. |
| [Status Notice](concepts/status-notice.md) | Statushinweis | Draw attention to a condition that changes how information should be read. |
| [Validity](concepts/validity.md) | Gültigkeit | Decide whether a rule or statement applies at a particular point in time. |

## Review and decisions

| Concept | German term | Purpose |
| --- | --- | --- |
| [Classification](concepts/classification.md) | Klassifikation | Sort inputs into defined categories for further handling. |
| [Extraction](concepts/extraction.md) | Extraktion | Turn source material into identifiable statements that can be checked. |
| [Review](concepts/review.md) | Prüfung | Examine whether a proposal is supported well enough for a decision. |
| [Decision](concepts/decision.md) | Entscheidung | Choose a course of action for a defined question and record why. |
| [Approval](concepts/approval.md) | Freigabe | Permit a specific proposal or transition once its conditions hold. |
| [Reconciliation](concepts/reconciliation.md) | Abgleich | Resolve discrepancies between observations of the same subject. |

## Scheduled and interrupted work

| Concept | German term | Purpose |
| --- | --- | --- |
| [Scheduling](concepts/scheduling.md) | Zeitplanung | Determine which work should occur when. |
| [Timer](concepts/timer.md) | Zeitgeber | Notify a responsible component when a given time is reached. |
| [Worklist](concepts/worklist.md) | Arbeitsliste | Keep outstanding items visible and selectable for action. |
| [Continuation](concepts/continuation.md) | Fortsetzung | Carry an unfinished task forward from known progress. |
| [Resumption](concepts/resumption.md) | Wiederaufnahme | Assign one restart point to one worker after the effect of an interrupted step is known. |
| [Report](concepts/report.md) | Bericht | Summarize what happened within a defined scope and period. |

## Model access and external services

| Concept | German term | Purpose |
| --- | --- | --- |
| [Configuration](concepts/configuration.md) | Konfiguration | Select settings appropriate to a context without changing the operation itself. |
| [Session](concepts/session.md) | Sitzung | Keep related interactions in a consistent context for a limited span. |
| [Reservation](concepts/reservation.md) | Reservierung | Hold finite capacity for one operation until its use is settled. |
| [Transfer](concepts/transfer.md) | Übertragung | Move selected content to the intended destination with a traceable outcome. |
| [Routing](concepts/routing.md) | Routing | Direct a request through a path allowed for its purpose. |
| [Inference](concepts/inference.md) | Inferenz | Produce a prediction or generated answer from supplied input and a selected model. |

## Identity and access

| Concept | German term | Purpose |
| --- | --- | --- |
| [Identity](concepts/identity.md) | Identität | Recognize the same subject across interactions even when display attributes change. |
| [Authentication](concepts/authentication.md) | Authentifizierung | Establish who is participating in an interaction. |
| [Revocation](concepts/revocation.md) | Widerruf | End a previously granted authority, including its effect on pending work. |

## Storage and recovery

| Concept | German term | Purpose |
| --- | --- | --- |
| [Repository](concepts/repository.md) | Repository | Give a domain owner a stable way to load and save its records. |
| [Transaction](concepts/transaction.md) | Transaktion | Make related changes succeed or fail together. |
| [Persistence](concepts/persistence.md) | Persistenz | Keep state available beyond the lifetime of the process that wrote it. |
| [Backup](concepts/backup.md) | Datensicherung | Preserve a recoverable copy of a defined state before loss or corruption. |
| [Restoration](concepts/restoration.md) | Wiederherstellung | Recover usable state from an earlier copy without reviving invalid changes. |
