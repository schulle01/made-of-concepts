# Design System · Gestaltungssystem

Give equivalent interactions a consistent appearance and meaning.

[Full specification](../specifications/Styling.md)

**Principle.** A designer defines a warning cue for an irreversible action. A list and a detail view use it for the same condition. A routine confirmation cannot borrow that cue.

**Variations.** Choose styles, interaction patterns, supported states and variants. This design reserves a cue for one meaning within a release. A changed visual language needs a new release.

**Composition.** The design team supplies the cue and its meaning. The view owner looks up the pattern for the actual control state before rendering. The design system rejects collisions and returns the same pattern on retry. After a lost reply, check the release entry. [Detail View](detail-view.md) owns the displayed content.

**Another use.** A ticket machine and a web checkout use the same warning pattern for a nonrefundable fare. Neither uses that cue for a refundable choice.

**References.** The [reuse review](../REUSE.md) found no close design governing the meaning of repeated cues across controls.

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
