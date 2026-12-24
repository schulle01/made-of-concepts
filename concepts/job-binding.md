# Job Binding · Auftragsbindung

Keep a result tied to the work that requested it, even when the user has moved on.

[Full specification](../specifications/BindingJobs.md)

**Principle.** A translator starts a job for page A at revision 3 and opens B. The reply still belongs to A at 3. If A has changed, its owner can withhold the translation. A second delivery reports the same decision.

**Variations.** Choose which inputs matter and whether to keep obsolete proposals for comparison. Withholding ends this attempt. Trying again needs a new attempt.

**Composition.** The job owner binds the origin before dispatch. The target owner checks existence, [basis](versioning.md) and [authority](authorization.md) at the write. It must decide once, recording the outcome together with any update. Two deliveries can both see `RECEIVED`. That state alone grants neither a write nor permission to recreate a deleted target.

**Another use.** A case adviser asks two questions about different drafts of one case. Bind each answer to its own prompt and draft. A shared case number cannot distinguish them.

**References.** [Reasoning](../upstream/conceptbox/Reasoning.md) links answers to prompts. This local design adds the original input basis and a final disposition. [Delayed work](../recipes/delayed-work.md) shows the owner's decision.

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
