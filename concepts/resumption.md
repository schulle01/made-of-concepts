# Resumption · Wiederaufnahme

Assign one restart point to one worker after the effect of an interrupted step is known.

[Full specification](../specifications/Resuming.md)

**Principle.** A printer stops while sending a label. If the printer confirms it printed, continue with packing. If it confirms nothing printed, restart printing. While the answer is unknown, wait. Only one worker can claim this restart.

**Variations.** Choose what proves the effect, which prerequisites must still hold and when a person must intervene. Leave the interruption open if any prerequisite fails.

**Composition.** The process owner finds interrupted runs and records one interruption per stop. It [reconciles](reconciliation.md) the effect, guarantees current readiness at the instant of claim and enforces permission at execution. After a lost claim reply, read the assigned worker and step. If work stops again, record a fresh interruption. A claim alone proves no external effect.

**Another use.** A catalogue import stops after sending a release. If the destination confirms activation, continue with the import report. A timeout alone cannot justify sending again.

**References.** [Reasoning](../upstream/conceptbox/Reasoning.md) identifies unfinished prompts. This local design also distinguishes effects that already happened. See [Scheduled imports](../recipes/scheduled-imports.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
