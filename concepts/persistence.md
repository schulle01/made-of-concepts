# Persistence · Persistenz

Keep state available beyond the lifetime of the process that wrote it.

**State.** Stored identity, value, durability expectation and lifecycle.

**Actions and principle.** Write a value, obtain confirmation and retrieve it after the writer restarts. Surface failed writes independently of successful reads.

**Rule and variations.** Only a confirmed write carries the promised durability. Products choose retention and durability guarantees.

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
