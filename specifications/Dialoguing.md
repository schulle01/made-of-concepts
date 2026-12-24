# Dialoguing

## Purpose

Keep participants working toward the same goal through successive turns. A handover or unrelated reply must not silently settle an unanswered question.

## Principle

A guide helping a visitor find a route asks about step-free access. A colleague takes over. The visitor's earlier reply about opening hours cannot answer the access question. The visitor confirms a ramp is needed. The colleague sees the answer and can finish with directions.

## Types

```types
external Goal
  One intended exchange, including the request and its initial context.
external Person
  A participant identified by the caller.
external Question
  One occurrence of a request for a missing fact.
opaque Reply
  A response identifying its question and supplying the requested fact.
opaque Move
  Exactly one of asking with a Question, answering with a Reply, handing over to a Person or finishing with a result string.
```

## State

```state
a set of Dialogues with
  a unique goal Goal
  a lead Person
  a position Number
  an optional pending Question
  an optional result String

a set of Turns with
  a dialogue Dialogue
  a position Number
  an actor Person
  a move Move
  unique dialogue and position

Rule: Positions start at zero before any turn. Each turn advances the position by one and remains in the context.
Rule: A dialogue is open until it has a result. A fresh question has never been asked in any recorded turn across all dialogues, including closed ones.
Rule: A result closes the dialogue. A pending question survives handover until a matching reply.
Rule: In an open dialogue the lead alone may ask a fresh question when none is pending, hand over to another person, or finish with a nonblank result when none is pending.
Rule: Any person may answer the pending question with a reply for that exact occurrence. These are the only permitted moves.
Rule: Checks and changes are atomic. Refusal changes nothing.
```

## Actions

```actions
start(goal: Goal, lead: Person) : returns (dialogue: Dialogue)
  where goal already has a dialogue
  then
    refuses ALREADY_STARTED "Read the existing dialogue."
  where goal has no dialogue
  then
    create a dialogue with goal and lead at position zero without question or result
    returns dialogue

advance(dialogue: Dialogue, expected: Number, actor: Person, move: Move) : returns (turn: Turn)
  where dialogue is unknown
  then
    refuses UNKNOWN_DIALOGUE "Start the exchange first."
  where dialogue is known and expected differs from its position
  then
    refuses STALE_TURN "Read the latest turn."
  where dialogue is known and expected matches and it has a result
  then
    refuses FINISHED "The exchange has ended."
  where dialogue is open and expected matches and the move is forbidden for actor
  then
    refuses INVALID_MOVE "Check the lead and the pending question."
  where dialogue is open and expected matches and the move is permitted for actor
  then
    append the turn with actor and move at the next position and advance the dialogue there
    set pending on asking, clear it on answering, replace lead on handover or set result on finishing
    returns turn
```

## Queries

```queries
_current(goal: Goal) : optional (dialogue: Dialogue, lead: Person, position: Number, pending?: Question, result?: String)
  Return the current lead and position with any pending question or result. No row for an unknown goal.

_turns(dialogue: Dialogue) : many (position: Number, actor: Person, move: Move)
  Return the dialogue's turns in ascending position order. No rows before the first turn or for an unknown dialogue.
```
