# Cataloguing

## Purpose

Find items by current descriptions while keeping earlier citations tied to the exact edition they named.

## Principle

A librarian registers the pocket edition of a guide under its old title. She corrects the title. A search for the new title returns the pocket edition. A second editor using the original description cannot overwrite the correction. A new edition has a separate citation.

## Types

```types
external Item
  The common identity across variants and editions.
external Variant
  A distinguishing form of an item.
external Edition
  One immutable edition of one variant.
opaque Description
  Immutable text and a finite set of search strings. Equality compares text and the entire set. Search tests exact string membership.
```

## State

```state
a set of Entries with
  a unique edition Edition
  an item Item
  a variant Variant

a set of Listings with
  an entry Entry
  a description Description
  a position Number
  unique entry and position

Rule: Entries and listings are permanent. Listings start at position 1 per entry and increase by one. The largest position supplies its current description.
Rule: Checking an edition or its current listing and appending are atomic. A refusal changes nothing.
```

## Actions

```actions
register(item: Item, variant: Variant, edition: Edition, description: Description) : returns (entry: Entry)
  where edition already has an entry matching item, variant and its first description
  then
    use that entry without resetting its description
    returns entry
  where edition already has an entry with different registration details
  then
    refuses EDITION_CONFLICT "This edition already has a different registration."
  where edition is new
  then
    create entry for item, variant and edition with its first listing for description at position 1
    returns entry

revise(edition: Edition, expected: Listing, description: Description) : returns (listing: Listing)
  where edition is unknown
  then
    refuses UNKNOWN_EDITION "Register this edition first."
  where edition is known and expected is not its current listing
  then
    refuses STALE_DESCRIPTION "Read this edition's current description first."
  where expected is the current listing for edition
  then
    append listing for its entry with description at the next position
    returns listing
```

## Queries

```queries
_edition(edition: Edition) : optional (item: Item, variant: Variant, listing: Listing, description: Description)
  Return the named edition's item, variant and current listing with its description. No row for an unknown edition.

_find(attribute: String) : many (edition: Edition, item: Item, variant: Variant, description: Description)
  Return each edition whose current description includes attribute, ordered by ascending edition identity. No rows without matches.

_history(edition: Edition) : many (listing: Listing, position: Number, description: Description)
  Return all listings for edition in ascending position order. No rows for an unknown edition.
```
