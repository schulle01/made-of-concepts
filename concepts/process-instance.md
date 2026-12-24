# Process Instance · Vorgang

Track one course of work from start to outcome.

[Full specification](../specifications/Proceeding.md)

**Principle.** An application waits for a missing postcode. The answer resumes that application at the same stage. Repeating the answer cannot close the application twice or advance another case for the same person.

**Variations.** Choose the stages and stop conditions. This design allows one open question and a fixed sequence. Parallel questions need a rule for joining answers.

**Composition.** The case owner supplies the subject and stage order. [Clarification](clarification.md) supplies answers tied to the exact question. The stage owner confirms each effect once per instance and stage. If its reply is lost, check its record before advancing. The case owner checks the final conditions at closure.

**Another use.** A repair waits for a customer's choice of part. The reply resumes that repair. A second repair of the same bicycle keeps its own history.

**References.** [Déjà Vu Task](https://github.com/deja-vu-platform/deja-vu/blob/f10593a34606de750702037052baa41649e3620b/packages/catalog/task/README.md) tracks a task. A process also needs stage progress, a question that pauses work and one final decision. See [Reuse decisions](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
