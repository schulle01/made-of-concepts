# Validity · Gültigkeit

Decide whether a rule or statement applies at a particular point in time.

[Full specification](../specifications/DatingApplicability.md)

**Principle.** A fare applies from June through August to students. A recent check cannot make it apply in September. In July, a missing enrolment record leaves the answer unresolved.

**Variations.** Choose the date boundaries and treatment of unknowns. This design includes both endpoints and distinguishes an unknown bound from an unlimited one. Overlapping rules need a separate precedence decision.

**Composition.** The rule owner supplies the exact version and period. The case owner supplies the reference date and assesses the stated conditions for that date. It checks the answer again at the effect and records the decision once per case. After uncertainty, recover that decision before acting again. [Freshness evidence](freshness-evidence.md) dates a check separately.

**Another use.** A warranty covers repairs from purchase through the end of the second year. A missing purchase date leaves coverage unresolved unless an exclusion already settles it.

**References.** [Expiring](../upstream/sync-engine/Expiring.md) compares one cutoff with an instant. Applicability also needs a start, conditions and a way to express missing dates. See [Reuse decisions](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
