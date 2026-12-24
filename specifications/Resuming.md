# Resuming

## Purpose

Assign a single restart point for an interruption so that workers cannot claim a restart while the interrupted step's effect is uncertain.

## Principle

A printer stops just as it sends a label. No one knows whether the label printed. A request to restart has to wait. After the printer confirms the label printed, a worker takes the next step. A second worker cannot take the same restart. If the printer had confirmed no label printed, the interrupted step itself would have been eligible.

## Types

```types
external Work
  A continuing piece of work.
external Break
  One interruption, distinct from every later interruption of the same work.
external Step
  A point at which execution may start, including a final check.
external Worker
  A participant taking responsibility for restarting the work.
Effect is UNKNOWN or ABSENT or PRESENT
  The outcome of the interrupted step.
```

## State

```state
a set of Pauses with
  a unique interruption Break
  a work Work
  an interrupted Step
  a following Step
  an effect Effect
  an optional worker Worker

Rule: The caller supplies ready for this interruption and worker at the instant of claim. It makes no promise about later execution.
Rule: At most one pause per work lacks a worker. An unclaimed pause may be held indefinitely.
Rule: A claimed pause retains its worker and confirmed effect forever. A refusal changes nothing.
```

## Actions

```actions
pause(interruption: Break, work: Work, interrupted: Step, following: Step) : returns (pause: Pause)
  where interruption already names exactly this work and these two steps in this order
  then
    use the existing pause without resetting it
    returns pause
  where interruption already names different work or steps
  then
    refuses BREAK_CONFLICT "This interruption has different restart points."
  where interruption is new and interrupted equals following
  then
    refuses SAME_STEP "The two restart points must differ."
  where interruption is new and the steps differ and work has an unclaimed pause
  then
    refuses ALREADY_PAUSED "This work already has an outstanding interruption."
  where interruption is new and the steps differ and work has no unclaimed pause
  then
    create pause with the supplied details, effect UNKNOWN and no worker
    returns pause

confirm(interruption: Break, effect: Effect) : returns (pause: Pause)
  where effect is UNKNOWN
  then
    refuses NO_CONCLUSION "A confirmed effect must be present or absent."
  where effect is conclusive and interruption is unknown
  then
    refuses MISSING_PAUSE "This interruption has not been recorded."
  where effect is conclusive and the pause has effect UNKNOWN
  then
    record effect on the pause
    returns pause
  where effect is conclusive and equals the recorded effect
  then
    use the existing pause unchanged
    returns pause
  where effect is conclusive and conflicts with a prior conclusion
  then
    refuses EFFECT_CONFLICT "The interruption already has a different confirmed effect."

claim(interruption: Break, worker: Worker, ready: Flag) : returns (step: Step)
  where interruption is unknown
  then
    refuses NO_INTERRUPTION "There is no interruption to claim."
  where the pause already has a worker
  then
    refuses ALREADY_CLAIMED "This restart has already been claimed."
  where the pause has no worker and its effect is UNKNOWN
  then
    refuses UNKNOWN_EFFECT "Resolve the previous effect before restarting."
  where the pause has no worker and its effect is conclusive and ready is false
  then
    refuses NOT_READY "The current prerequisites do not allow a restart."
  where the pause has no worker and its effect is conclusive and ready is true
  then
    atomically assign worker to the unclaimed pause
    choose interrupted as step for ABSENT and following as step for PRESENT
    returns step
```

## Queries

```queries
_open(work: Work) : optional (interruption: Break, effect: Effect)
  Returns the unclaimed interruption for work with its last known effect. No row if there is none.

_get(interruption: Break) : optional (work: Work, interrupted: Step, following: Step, effect: Effect, worker?: Worker, step?: Step)
  Returns the pause and both restart points. No row for an unknown interruption.
  Omit worker and step until claimed. Once claimed, return the recorded worker and the step selected by the confirmed effect.
```
