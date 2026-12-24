# Classifying

## Purpose

Make an assignment traceable to the criteria used so a new label or revised rule cannot silently alter an earlier judgment.

## Principle

A dispatcher compares a ticket with two urgency tests. Only the urgent test matches. Renaming that category to priority changes its display name. Under a revised rule both tests match. The dispatcher sees an unresolved result for the new version and the original assignment for the old one.

## Types

```types
external Item
  One immutable revision of the material inspected.
external Category
  A stable meaning independent of its display name.
opaque Scheme
  A version with a fixed set of categories and one test per category.
opaque Matches
  A set of categories whose tests matched, possibly empty.

Outcome is ASSIGNED or UNCERTAIN
  Whether exactly one test matched.
```

## State

```state
a set of Classifications with
  an item Item
  a scheme Scheme
  a matches Matches
  a rationale String
  an outcome Outcome
  an optional category Category
  unique item and scheme

Rule: A comparison is valid when every match belongs to the scheme and the rationale is nonblank. The caller supplies the comparison and its explanation.
Rule: Only ASSIGNED has a category, the sole match. Names come from the caller at display time.
Rule: Results are permanent. Checks and writes are atomic. Refusal changes nothing.
```

## Actions

```actions
classify(item: Item, scheme: Scheme, matches: Matches, rationale: String) : returns (result: Classification)
  where a result exists for item and scheme with identical matches and rationale
  then
    use that result
    returns result
  where a result exists for item and scheme with different matches or rationale
  then
    refuses CONFLICTING_COMPARISON "Inspect the recorded comparison."
  where no result exists for this pair and the comparison is invalid
  then
    refuses INVALID_COMPARISON "Use this scheme's categories and give reasons."
  where no result exists for this pair and the comparison is valid with exactly one match
  then
    record the comparison as ASSIGNED with that category
    returns result
  where no result exists for this pair and the comparison is valid with zero or multiple matches
  then
    record the comparison as UNCERTAIN without a category
    returns result
```

## Queries

```queries
_result(item: Item, scheme: Scheme) : optional (outcome: Outcome, category?: Category, matches: Matches, rationale: String)
  Return the comparison for this pair, omitting category for UNCERTAIN. No row if the pair has no result.
```
