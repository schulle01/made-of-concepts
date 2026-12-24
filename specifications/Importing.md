# Importing

## Purpose

Stage valid input once per delivery while keeping gaps and rejections visible so partial input cannot pass for a complete replacement.

## Principle

A supplier promises rows A, B and C. The importer receives A and B. B has an invalid date. The batch shows A staged, B rejected and C missing. The supplier resends the same delivery. The importer refuses the duplicate and the staged set still contains only A.

## Types

```types
external Feed
  The expected source of a batch.
external Delivery
  A globally distinct occurrence, stable across retries.
external Generation
  The supplier's edition of the feed.
external Schema
  The expected structure for this generation.
external Row
  The stable identity of a row within one generation.
external Value
  The immutable content of a received row.
opaque Input
  A claimed origin and an immutable finite map from row identities to values. Equality compares both.
opaque Report
  An immutable validation result naming the exact feed, generation, schema and input. It includes flags for verified origin, valid envelope and verified population, a set of accepted row identities, a map from rejected row identities to reasons and a set of missing identities. Equality compares all these details.
Coverage is COMPLETE or PARTIAL
  Whether all expected rows were verified and accepted.
```

## State

```state
a set of Batches with
  a unique delivery Delivery
  a feed Feed
  a generation Generation
  a schema Schema
  an input Input
  a report Report
  a coverage Coverage

Rule: The feed owner supplies the report. A valid partition assigns every received row to exactly one of the accepted and rejected sets, assigns no other rows to them and lists only unreceived identities as missing.
Rule: A batch is admissible exactly when the report matches the inputs, has a valid partition, confirms origin and verifies the envelope. Staged rows are the input values for its accepted identities.
Rule: Coverage is COMPLETE only if the report verifies the expected population and has no gaps or rejected rows. Otherwise it is PARTIAL.
Rule: Registration and staging are atomic. Batches remain immutable throughout retries and thereafter. A refusal changes nothing.
```

## Actions

```actions
stage(delivery: Delivery, feed: Feed, generation: Generation, schema: Schema, input: Input, report: Report) : returns (batch: Batch, coverage: Coverage)
  where delivery already identifies a batch matching all supplied details
  then
    refuses DUPLICATE_DELIVERY "This delivery has already been staged."
  where delivery already identifies a batch with different details
  then
    refuses DELIVERY_CONFLICT "This delivery identifies different input or validation."
  where delivery is new and the batch is inadmissible
  then
    refuses INVALID_BATCH "Verify origin, structure and report binding before staging."
  where delivery is new and the batch is admissible
  then
    determine coverage by the report's population, gaps and rejected rows
    create batch with the supplied details and coverage, staging its accepted rows
    returns batch, coverage
```

## Queries

```queries
_batch(delivery: Delivery) : optional (feed: Feed, generation: Generation, schema: Schema, input: Input, report: Report, coverage: Coverage)
  Return the batch and report including accepted rows, rejections and gaps. No row for an unknown delivery.

_staged(feed: Feed, generation: Generation) : many (delivery: Delivery, report: Report, coverage: Coverage)
  Return staged batches for the exact feed and generation in ascending delivery identity order, including empty accepted sets. No rows without a batch.
```
