# Navigation · Navigation

Move between reachable places without losing orientation.

[Full specification](../specifications/Navigating.md)

**Principle.** A reader follows a link from a list into a detail, moves focus, then goes back to the original row. If the row disappeared, focus moves to the first reachable control in the list.

**Variations.** Choose focus order and fallback. This variant keeps one return point and a reachable home. Nested visits need a stack of return points.

**Composition.** The view owner supplies the current reachable places and controls at each move and render. [Detail View](detail-view.md) supplies the originating context. Navigation accepts one move per position. After an uncertain response, read the current position before moving again. The view owner applies the resulting focus.

**Another use.** A keyboard user opens a station from a route map. Returning after the station closes focuses the first remaining station control.

**References.** [Permalink](https://github.com/alcinocunha/SoftwareConcepts/blob/87d3e6df6eb0af2509da15f2d9b194a6fe6f4489/Concepts/Permalink.md) provides a stable address. Navigation also needs reachable focus order and a fallback for a vanished control. See [reuse decisions](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
