# Continuing

## Purpose

Continue from the last confirmed effect so that a pause cannot send a worker back to the beginning or past unfinished work.

## Principle

A clerk seals the first of three envelopes and records the seal. After a break, the second envelope is missing. The clerk leaves the checkpoint alone. When the envelope turns up, two reports of its seal advance the task just once. The third envelope is next.

## Types

```types
external Task
  One execution of a fixed plan.
opaque InputList
  A finite ordered sequence of Input values compared position by position.
external Input
  The immutable instructions and material for one position.
opaque Confirmation
  An immutable receipt naming its task and position and identifying the completed effect. Equality compares all three.
```

## State

```state
a set of Plans with
  a unique task Task
  an inputs seq of Input
a set of Checkpoints with
  a plan Plan
  a position Number
  a unique confirmation Confirmation
  unique plan and position

Rule: Plans and checkpoints are permanent. Positions start at 1. Checkpoints cover an initial segment of the inputs without gaps.
Rule: A pause or blockage leaves the segment intact. Each action checks and changes state atomically. Refusals change nothing.
```

## Actions

```actions
start(task: Task, inputs: InputList) : returns (plan: Plan)
  where task has a plan with the same input sequence
  then
    bind plan to the existing plan
    returns plan
  where task has a plan with different inputs
  then
    refuses PLAN_CHANGED "This task already has a different plan."
  where task has no plan and inputs is empty
  then
    refuses EMPTY_PLAN "Supply at least one step."
  where task has no plan and inputs is nonempty
  then
    create a plan for task with inputs and no checkpoints
    returns plan

confirm(plan: Plan, position: Number, confirmation: Confirmation) : returns (checkpoint: Checkpoint)
  where plan is unknown
  then
    refuses UNKNOWN_PLAN "Start the task first."
  where plan is known and this position already has this confirmation
  then
    bind checkpoint to the existing checkpoint
    returns checkpoint
  where plan is known and this position has a different confirmation
  then
    refuses CONFLICT "This step already has different evidence."
  where plan is known and the position has no checkpoint and is not the first unfinished position, including when all steps are finished
  then
    refuses OUT_OF_ORDER "Confirm the next unfinished step."
  where plan is known, position is the first unfinished position and confirmation names a different task or position
  then
    refuses WRONG_STEP "This receipt does not confirm the requested step."
  where plan is known, position is the first unfinished position and confirmation names the task of this plan and this position
  then
    create a checkpoint for plan with position and confirmation
    returns checkpoint
```

## Queries

```queries
_progress(task: Task) : optional (plan: Plan, confirmed: Number, remaining: InputList)
  Returns the plan, checkpoint count and remaining inputs in plan order. The first remaining input is next. An empty sequence means finished. No row for an unknown task.

_history(plan: Plan) : many (position: Number, confirmation: Confirmation)
  Returns checkpoints in ascending position order. No rows for an unknown plan or one without confirmations.
```
