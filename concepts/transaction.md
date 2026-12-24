# Transaction · Transaktion

Make related changes succeed or fail together.

**State.** Boundary, participating reads and changes, consistency conditions and outcome.

**Actions and principle.** Check the required state, stage related changes and commit together. On conflict, roll back the group.

**Rule and variations.** A failed group cannot leave partial committed effects inside the boundary. Products choose what belongs together and how conflicts are handled.

**Recipe.** [Time-limited holds](../recipes/time-limited-holds.md)

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
