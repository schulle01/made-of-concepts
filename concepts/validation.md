# Validation · Validierung

Determine whether a proposed value or change meets its acceptance conditions.

[Full specification](../specifications/Validating.md)

**Principle.** An order passes its quantity check. The address check is missing, so validation is incomplete. An address warning completes the checks without blocking the order. A blocking error would prevent acceptance.

**Variations.** Define the applicable checks and severity policy in a fixed rule set. Change the candidate or rule version before reassessing changed inputs.

**Composition.** The rule owner guarantees the first mapping between each position and criterion, evaluates each check against the original inputs and supplies the finding and explanation. Validation rejects later changes to that mapping. Validation combines those findings. The order owner verifies the candidate and rules are still current at the write. Passing alone cannot commit the order.

**Another use.** An import has valid dates but a duplicate product key. The importer sees the offending check and can correct the data before submitting a fresh batch.

**References.** [Approving](../upstream/sync-engine/Approving.md) delegates a decision. A successful check alone conveys no [authority](authorization.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
