# Proceeding

## Purpose

Track a course of work separately from its subject so that a late answer or repeated completion cannot advance a different instance or settle the same one twice.

## Principle

A clerk starts two applications for one household. The first waits for a postcode during checking. The answer unblocks checking on that application alone. The clerk records the check and closes the application with a decision. A second report of the check leaves the decision intact.

## Types

```types
external Case
  The identity of one run, distinct from its subject.
external Subject
  The person or thing the work concerns.
opaque StageList
  A finite ordered sequence of Stage values compared position by position.
external Stage
  One named step in a run.
external Question
  One request for information, never reused for another pause.
```

## State

```state
a set of Runs with
  a unique caseId Case
  a subject Subject
  a stages seq of Stage
  a completed Number
  an optional outcome String
a set of Pauses with
  a run Run
  a stage Stage
  a unique question Question
  an optional answer String

Rule: A run's subject and distinct ordered stages never change. Completed counts the finished prefix. Only the next stage can have an unanswered question, at most one.
Rule: A run waits while a question is unanswered, closes with an outcome and otherwise remains open. Its next active stage is the first unfinished stage only while open and not waiting. Answers and outcomes are final.
Rule: Actions check and change state atomically. Refusals change nothing.
```

## Actions

```actions
start(caseId: Case, subject: Subject, stages: StageList) : returns (run: Run)
  where caseId identifies a run with the same subject and stage sequence
  then
    bind run to that run
    returns run
  where caseId identifies a run with a different subject or sequence
  then
    refuses CASE_CONFLICT "This case already has different work."
  where caseId is new and either stages is empty or stages repeats a stage
  then
    refuses INVALID_STAGES "Supply a nonempty sequence of distinct stages."
  where caseId is new and stages is nonempty with distinct stages
  then
    create run with caseId, subject, stages, zero completed and no outcome
    returns run

ask(run: Run, stage: Stage, question: Question) : returns (pause: Pause)
  where question already identifies a pause for run and stage
  then
    bind pause to that pause
    returns pause
  where question already identifies a different run or stage
  then
    refuses QUESTION_CONFLICT "This question belongs elsewhere."
  where question is new and either run is unknown or stage is not its next active stage
  then
    refuses NOT_READY "Only the next active stage can pause."
  where question is new and stage is the next active stage of a known run
  then
    create pause for run, stage and question without an answer
    returns pause

answer(question: Question, reply: String) : returns (pause: Pause)
  where question is unknown
  then
    refuses UNKNOWN_QUESTION "There is no such pause."
  where question identifies a pause with answer equal to reply
  then
    bind pause to that pause
    returns pause
  where question identifies a pause with a different answer
  then
    refuses ANSWER_CONFLICT "The question already has an answer."
  where question identifies an unanswered pause and reply is blank
  then
    refuses EMPTY_REPLY "An answer is required."
  where question identifies an unanswered pause and reply is nonblank
  then
    bind pause to that pause and record reply as its answer
    returns pause

complete(run: Run, stage: Stage) : returns (run: Run)
  where run is known and stage is already completed
  then
    returns run
  where run is unknown or stage is neither completed nor the next active stage of run
  then
    refuses NOT_ACTIVE "Finish only the next stage with no open question."
  where run is known and stage is its next active stage
  then
    increase completed by one
    returns run

close(run: Run, outcome: String) : returns (run: Run)
  where run is unknown or has unfinished stages
  then
    refuses UNFINISHED "Complete all stages first."
  where run has all stages completed and already has this outcome
  then
    returns run
  where run has all stages completed and has a different outcome
  then
    refuses CLOSED "This run already has a final outcome."
  where run has all stages completed, no outcome and outcome is blank
  then
    refuses EMPTY_OUTCOME "Give the final decision."
  where run has all stages completed, no outcome and outcome is nonblank
  then
    record outcome on run
    returns run
```

## Queries

```queries
_get(caseId: Case) : optional (run: Run, subject: Subject, stages: StageList, completed: Number, waitingFor?: Question, outcome?: String)
  Returns the run, its ordered stages, completed prefix length, unanswered question if any and outcome if closed. No row for an unknown case.

_answer(question: Question) : optional (run: Run, stage: Stage, reply?: String)
  Returns the original run and stage with the reply if recorded. No row for an unknown question.
```
