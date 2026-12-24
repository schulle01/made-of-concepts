# Inference · Inferenz

Produce a prediction or generated answer from supplied input and a selected model.

[Full specification](../specifications/Inferring.md)

**Principle.** One worker takes a pending question. Only that worker can extend the partial answer. If the run stops, the reader sees the incomplete text and the reason. A completed answer alone establishes neither truth nor authority to act.

**Variations.** Choose acceptable formats, uncertainty measures and evaluation criteria. This variant binds a run to one model and one worker. Trying another model requires a fresh run.

**Composition.** [Authorization](authorization.md) checks permitted input before submission. The model service supplies the worker and response. Its dispatcher deduplicates model calls by run and checks the recorded stage after a lost reply. Inference owns the candidate and [Assessment](assessment.md) judges its fitness before any [Decision](decision.md).

**Another use.** A forecasting model streams demand estimates. A failed run leaves a partial forecast visible, with its failure reason. A planner receives a completed candidate for review.

**References.** [Reasoning](../upstream/conceptbox/Reasoning.md) distinguishes waiting, partial, concluded and abandoned answers. This variant fixes the model and input at submission and checks the expected position on each update. See [reuse decisions](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
