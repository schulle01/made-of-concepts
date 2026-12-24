# Continuation · Fortsetzung

Carry an unfinished task forward from known progress.

[Full specification](../specifications/Continuing.md)

**Principle.** A batch has three parcels. The first label is confirmed. After a pause, the worker sees the second parcel and its address. If the printer is unavailable, the first confirmation still stands.

**Variations.** Choose the checkpoint size and retry limit. This design fixes the order and inputs at the start. Inserting a step needs a new plan with an explicit account of earlier effects.

**Composition.** The task owner supplies the ordered inputs. Before printing, the printer must deduplicate by task and position. The printer confirms the exact task and position. The checkpoint owner rejects a receipt naming a different task or position. If the reply is lost, [reconcile](reconciliation.md) the effect before retrying. Use [Resumption](resumption.md) to assign an interrupted step to one worker.

**Another use.** A clerk has checked two pages of a ledger. The next session opens the third page with the original figures for comparison.

**References.** [Registering](../upstream/sync-engine/Registering.md) detects repeated occurrences. A checkpoint also identifies the first unfinished step and its remaining inputs. See [Reuse decisions](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
