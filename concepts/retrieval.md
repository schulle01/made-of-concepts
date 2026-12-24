# Retrieval · Abruf

Obtain material from a selected source with a known outcome.

[Full specification](../specifications/Retrieving.md)

**Principle.** A catalogue returns a file with zero bytes. That is a successful retrieval. A timeout on the next attempt leaves the earlier observation intact. Only an explicit answer about the missing file establishes absence at that source.

**Variations.** Choose sources, size limits and retry policy. This design records one response per attempt. A multipart download needs a separate rule for completeness.

**Composition.** The requester supplies the exact source and resource. The fetcher checks [authorization](authorization.md) before sending and matches the response to the attempt. The source owner distinguishes a confirmed absence from a failed fetch. After a lost reply, inspect the attempt before starting another. Only successful checks can renew [freshness evidence](freshness-evidence.md).

**Another use.** A weather station returns an empty readings file for a quiet hour. A broken connection during the next hour tells the observer nothing about the readings.

**References.** [Storing](../upstream/conceptbox/Storing.md) offers access to stored files. A download link alone cannot establish what the source returned or why a fetch failed. See [Reuse decisions](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
