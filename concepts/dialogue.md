# Dialogue · Dialog

Use successive turns to reach a shared goal.

[Full specification](../specifications/Dialoguing.md)

**Principle.** A visitor asks for directions. The guide asks which entrance they can use. The visitor replies “the ramp”. The guide can now choose a route. A handover before the reply keeps the entrance question open.

**Variations.** Choose who leads, when to hand over and when to stop. This variant has one open question at a time. Parallel questions need separate reply bindings.

**Composition.** [Conversation](conversation.md) supplies the turns. Each question gets a unique identity across all dialogues. The guide identifies the exact question a reply addresses. Dialogue advances the expected turn once and retains the open question on handover. Check the latest turn after an uncertain submission. The route planner owns the directions.

**Another use.** A repair adviser asks which model a customer owns. A colleague taking over sees that question and can continue when the customer supplies the model number.

**References.** [Chat](https://github.com/deja-vu-platform/deja-vu/blob/f10593a34606de750702037052baa41649e3620b/packages/catalog/chat/README.md) supports message exchange. Here the current goal, unanswered question and lead determine whether a turn can advance. See [reuse decisions](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
