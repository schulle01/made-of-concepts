# Job · Auftrag

Hand over a bounded piece of work with a traceable outcome.

[Full specification](../specifications/Commissioning.md)

**Principle.** Two people open the same unassigned task. When Jo accepts first, Lee sees Jo as the assignee. Jo can repeat the acceptance without taking on another job. A separate report records completion or refusal.

**Variations.** Choose who may accept and which effects are permitted. This design allows the assignee to decline after checking the work. Cancellation or reassignment needs a rule for late results.

**Composition.** The issuer supplies a stable request identity, scope and permitted effect. The worker checks the scope before accepting. The target owner checks [authority](authorization.md) at the effect, applies it once per request and records the result. After a lost reply, check that record before retrying. [Job Binding](job-binding.md) preserves the input revision.

**Another use.** A library requests a scan of one chapter. The technician can report that the binding is too fragile. Receiving the request alone says nothing about whether a scan exists.

**References.** [Déjà Vu Task](https://github.com/deja-vu-platform/deja-vu/blob/f10593a34606de750702037052baa41649e3620b/packages/catalog/task/README.md) covers claiming and completing a task. This design also identifies repeated requests for automated work and retains a refusal. See [Delayed work](../recipes/delayed-work.md). See [Reuse decisions](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
