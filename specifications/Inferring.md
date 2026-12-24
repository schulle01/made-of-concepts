# Inferring

## Purpose

Expose a model's candidate answer without presenting a partial or failed run as complete. Keep retries from duplicating pieces of a streamed response.

## Principle

A worker takes a caption request and writes “Two cyclists”. The connection fails. The reader sees the fragment and the failure reason. A delayed completion is refused. A new run can produce a complete caption for review.

## Types

```types
external Task
  One intended run with its immutable input and chosen model.
external Worker
  An executor of the selected model.
opaque Update
  A nonempty fragment, a completion with uncertainty information if available, or a failure with a nonblank reason.

Stage is WAITING or WRITING or COMPLETE or FAILED
  Whether a run awaits a worker, has an active writer or has ended.
```

## State

```state
a set of Runs with
  a unique task Task
  a stage Stage
  an optional worker Worker
  a text String
  a position Number
  an optional ending Update

Rule: A run starts at position zero with empty text. Each accepted update advances its position by one.
Rule: Taking a run binds one worker permanently. Only that worker may update the run. Completion requires nonblank text.
Rule: Only COMPLETE and FAILED have an ending. Both preserve the text so far. Neither can change.
Rule: Checks and changes are atomic. Refusal changes nothing.
```

## Actions

```actions
submit(task: Task) : returns (run: Run)
  where an existing run has task
  then
    use the existing run
    returns run
  where no run has task
  then
    create a waiting run with task, empty text, position zero and no worker or ending
    returns run

take(run: Run, worker: Worker) : returns (run: Run)
  where run is unknown or its stage is not WAITING
  then
    refuses NOT_WAITING "Only a waiting run can be taken."
  where run is waiting
  then
    bind worker and set stage to WRITING
    returns run

update(run: Run, worker: Worker, expected: Number, change: Update) : returns (position: Number, stage: Stage)
  where run is unknown or its stage is not WRITING or its worker differs
  then
    refuses NOT_WRITING "Only the active writer may update this run."
  where run is writing for worker and expected differs from its position
  then
    refuses STALE_POSITION "Read the current text before continuing."
  where run is writing for worker and expected matches and change completes blank text
  then
    refuses EMPTY_ANSWER "Supply text or report failure."
  where run is writing for worker and expected matches and change is a fragment
  then
    append the fragment and advance the position by one
    returns position, stage
  where run is writing for worker and expected matches and either change is a failure or change is a completion with nonblank text
  then
    store change as ending, set stage to FAILED for failure or COMPLETE for completion and advance the position by one
    returns position, stage
```

## Queries

```queries
_answer(task: Task) : optional (run: Run, stage: Stage, position: Number, text: String, worker?: Worker, ending?: Update)
  Return the text so far and the current stage and position. Include the worker once taken and the ending only on completion or failure. No row for an unknown task.
```
