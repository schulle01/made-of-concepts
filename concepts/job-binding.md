# Job Binding · Auftragsbindung

Keep a result tied to the work that requested it, even when the user has moved on.

**Principle.** A user starts a job for A at revision 3 and opens B. The job completes. If A still matches and the action is allowed, its owner updates A. B stays untouched.

**State.** Job identity, original target, input basis, result and its disposition (applied, withheld or discarded).

**Actions.** Bind the job to its origin once. Match the return to that job. Resolve the original target. Check the [basis](versioning.md) and [authority](authorization.md) when applying the result.

**Rule.** An unmatched return changes nothing. A late return cannot recreate a deleted target or overwrite newer work. The product chooses the relevant inputs and whether it may retain a superseded result.

**A delayed answer.** A prompt identifies the question and its subject. Also bind the input revision when dispatching it. If two revisions of the same subject have pending prompts, matching the subject alone can attach yesterday’s answer to today’s edit. See [Reasoning](../upstream/conceptbox/Reasoning.md).

**Recipe.** [Delayed work](../recipes/delayed-work.md)

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
