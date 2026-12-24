# Configuring

## Purpose

Choose a compatible setting for a context and keep that choice stable for work already started.

## Principle

An editor starts a print job with the default page size. A local size becomes available during printing. The existing job still uses its original setting. A new job picks the local size.

## Types

```types
external Context
  The situation in which a choice is required.
external Format
  A compatibility requirement including the purpose.
external Setting
  An immutable version of a compatible set of values.
external Work
  A single operation that needs a stable setting.
```

## State

```state
a set of Options with
  an optional context Context
  a format Format
  a setting Setting

a set of Choices with
  a unique work Work
  a context Context
  a format Format
  a setting Setting

Rule: Each action checks and changes its own state atomically.
Rule: At most one option exists per context and format, with at most one additional default per format (absent context).
Rule: Only compatible settings may be supplied. The caller establishes compatibility with format and orders setting changes. The last accepted update to a slot wins.
Rule: Resolve first by exact context and format, then by the default for that format. Choices are permanent. Refusals change nothing.
```

## Actions

```actions
setOption(format: Format, setting: Setting, context?: Context) : returns (option: Option)
  where true
  then
    atomically create or replace the setting for this format and exact context, using the default slot if context is absent
    keep all existing choices intact
    returns option

choose(work: Work, context: Context, format: Format) : returns (setting: Setting)
  where work already has a choice for this context and format
  then
    read the original choice unchanged
    returns setting
  where work already has a choice for a different context or format
  then
    refuses CHOICE_CONFLICT "This operation is bound to another context or format."
  where work is new and neither an exact nor a default option matches
  then
    refuses NO_SETTING "No compatible setting is available."
  where work is new and resolution finds an option
  then
    in one step resolve the option and bind its setting to work, context and format
    returns setting
```

## Queries

```queries
_choice(work: Work) : optional (context: Context, format: Format, setting: Setting)
  Return the original choice for work. No row if no choice has been made.

_effective(context: Context, format: Format) : optional (setting: Setting)
  Return the exact setting if present, otherwise the compatible default. No row when neither exists.
```
