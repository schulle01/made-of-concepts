# Extracting

## Purpose

Make each extracted statement checkable against its source. Preserve conflicting values and distinguish a missing field from one nobody has examined.

## Principle

A reader checks the closing date in a notice. Page one says May 3 and page four says May 5. Both passages appear under a conflict. The reader checks the fee and finds no mention. The fee is missing while the unexamined address remains unchecked.

## Types

```types
external Source
  One immutable version of the material.
external Field
  A requested fact with a fixed normalization rule.
opaque Request
  An ordered, nonempty list of distinct fields.
opaque Passages
  An ordered sequence of source, field, location and normalized value tuples, possibly empty. Each location occurs once.

Status is MISSING or FOUND or CONFLICT
  Whether a completed review found zero, one or several distinct values.
```

## State

```state
a set of Extractions with
  a source Source
  a request Request
  unique source and request

a set of Reviews with
  an extraction Extraction
  a field Field
  a passages Passages
  a status Status
  unique extraction and field

Rule: Every review covers a requested field and only passages for that field in the source version.
Rule: A review is permanent. Absence of a review means unchecked. A different source version has its own extraction.
Rule: Checks and changes are atomic. Refusal changes nothing.
```

## Actions

```actions
begin(source: Source, request: Request) : returns (extraction: Extraction)
  where an extraction exists for this pair
  then
    use that extraction
    returns extraction
  where no extraction exists for this pair
  then
    create an extraction for source and request
    returns extraction

capture(extraction: Extraction, field: Field, passages: Passages) : returns (review: Review)
  where extraction is unknown or field is outside its request
  then
    refuses UNKNOWN_FIELD "Use a field from this extraction."
  where field is requested and its review has identical passages
  then
    use that review
    returns review
  where field is requested and its review has different passages
  then
    refuses CONFLICTING_REPLAY "Inspect the recorded passages."
  where field is requested and unreviewed and any passage belongs to another source or field
  then
    refuses WRONG_PASSAGE "Cite this field in this source version."
  where field is requested and unreviewed and all passages match the source and field
  then
    record a review with the supplied passages and status MISSING for zero distinct values, FOUND for one or CONFLICT for more
    returns review
```

## Queries

```queries
_fields(extraction: Extraction) : many (field: Field, status?: Status, passages?: Passages)
  Return requested fields in request order. Include the status and passages in supplied order for reviewed fields only. No rows for an unknown extraction.
```
