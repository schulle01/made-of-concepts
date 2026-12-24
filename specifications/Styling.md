# Styling

## Purpose

Keep equivalent interactions recognizable across views and prevent a familiar warning from signaling a different condition.

## Principle

A designer reserves an amber triangle for irreversible removal in the compact layout. The list and the detail panel both look up that treatment. A second designer tries to assign the triangle to an ordinary save. The system refuses and both views still receive the original warning.

## Types

```types
external Release
  One edition of the visual language.
external Meaning
  A condition and interaction state with a shared interpretation.
external Variant
  A presentation context with a stable identity order, such as a compact layout.
external Cue
  A recognizable signal independent of layout.
opaque Pattern
  A fixed style and interaction description with exactly one cue.
```

## State

```state
a set of Treatments with
  a release Release
  a meaning Meaning
  a variant Variant
  a pattern Pattern
  unique release and meaning and variant

Rule: A cue may recur across variants only for the same meaning in a release.
Rule: A treatment is permanent. A new release allows different definitions.
Rule: Checks and changes are atomic. Refusal changes nothing.
```

## Actions

```actions
define(release: Release, meaning: Meaning, variant: Variant, pattern: Pattern) : returns (treatment: Treatment)
  where a treatment exists for this release, meaning and variant with that pattern
  then
    use that treatment
    returns treatment
  where a treatment exists for this release, meaning and variant with a different pattern
  then
    refuses ALREADY_DEFINED "Use the existing treatment or a new release."
  where this combination is new and the cue already signals another meaning in release
  then
    refuses CUE_CONFLICT "This cue already has a different meaning."
  where this combination is new and the cue signals no other meaning in release
  then
    create a treatment with the supplied values
    returns treatment
```

## Queries

```queries
_pattern(release: Release, meaning: Meaning, variant: Variant) : optional (pattern: Pattern)
  Return the treatment's pattern for this exact combination. No row for an unsupported combination.

_compare(release: Release, meaning: Meaning) : many (variant: Variant, pattern: Pattern)
  Return all patterns for this meaning in this release in ascending order of variant identity. No rows if none are defined.
```
