# Instantiating

## Purpose

Start independent work from a common pattern so edits to one copy cannot change the starting point for the next.

## Principle

A librarian uses a notice with a space for a return date. She inserts Monday and adds a personal note. A second notice uses Friday and has no personal note. Repeating the first request finds the edited first notice.

## Types

```types
external Pattern
  One fixed version of a source pattern.
external Request
  One intention to make a copy.
```

## State

```state
a set of Blueprints with
  a unique source Pattern
  a prefix String
  a suffix String

a set of Copies with
  a unique request Request
  a source Pattern
  a value String
  a text String
  a revision Number

Rule: Each action checks and changes its own state atomically.
Rule: A blueprint fixes a pattern's prefix and suffix. Each pattern places one supplied value between fixed pieces of text. Source and initial value are immutable.
Rule: Every copy refers to an existing pattern. Only edits change a copy's text and revision. Refusals change nothing.
```

## Actions

```actions
define(source: Pattern, prefix: String, suffix: String) : returns (source: Pattern)
  where source is new
  then
    store the pattern with prefix and suffix
    returns source
  where source already has exactly these pieces
  then
    keep the pattern unchanged
    returns source
  where source exists with different pieces
  then
    refuses PATTERN_EXISTS "Choose a fresh version for a different pattern."

instantiate(request: Request, source: Pattern, value: String) : returns (copy: Copy)
  where request already names this source and value
  then
    use the same copy without resetting any edits
    returns copy
  where request names a different source or value
  then
    refuses DIFFERENT_INPUT "This request already created another copy."
  where request is new and source is unknown
  then
    refuses NO_PATTERN "Define the pattern first."
  where request is new and source is known
  then
    atomically create one copy for request, source and value at revision 1 with text equal to prefix followed by value followed by suffix
    returns copy

edit(copy: Copy, expected: Number, text: String) : returns (revision: Number)
  where copy is unknown or its revision differs from expected
  then
    refuses NO_CURRENT_COPY "Select the current copy and revision."
  where the copy has revision expected
  then
    in one step replace only that copy's text and increment its revision by one
    returns revision
```

## Queries

```queries
_copy(request: Request) : optional (copy: Copy, source: Pattern, value: String, text: String, revision: Number)
  Return the copy, original inputs and current text and revision. No row for an unknown request.

_pattern(source: Pattern) : optional (prefix: String, suffix: String)
  Return the original pieces or no row if the pattern is unknown.
```
