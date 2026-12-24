# Extraction · Extraktion

Turn source material into identifiable statements that can be checked.

[Full specification](../specifications/Extracting.md)

**Principle.** A reviewer finds two different closing dates in a notice. Each value carries its passage location. The deadline needs review. The missing contact number stays missing.

**Variations.** Choose fields, normalization and how to represent conflicts. This variant compares normalized values within one source version. A different normalization policy requires a new field definition.

**Composition.** The source owner supplies an immutable version. The reader supplies passages and locations after checking a field. Extraction records one review per field and refuses a conflicting retry. Inspect that review after a lost reply. [Clarification](clarification.md) owns any resolution of contradictory statements.

**Another use.** A buyer checks a product sheet. Two different weights remain visible with their page numbers. An absent warranty period stays missing.

**References.** [Reasoning](../upstream/conceptbox/Reasoning.md) offers a completed answer. Extraction also distinguishes an unchecked field from a checked gap and preserves competing passages. See [reuse decisions](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
