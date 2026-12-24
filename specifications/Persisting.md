# Persisting

## Purpose

Keep confirmed values available after a writer restarts and distinguish a failed write from a successful read of an earlier value.

## Principle

A writer saves draft A and gets a confirmation. Storage cannot meet the promised durability for draft B. The writer records that failure. After restart the current value is A and the receipt for B says FAILED. Repeating the request for B returns that failure.

## Types

```types
external Key
  A stable identity for one stored value.
external Write
  One request, reused only to retry that request.
external Value
  An immutable value to retain.
Outcome is CONFIRMED or FAILED
  Whether the requested value received the durability guarantee.
```

## State

```state
a set of Receipts with
  a unique write Write
  a key Key
  a value Value
  an outcome Outcome
  a position Number
  unique key and position

Rule: Receipts survive writer restart. Only confirmed values are available as stored values. The last confirmed receipt per key supplies its current value.
Rule: A failed receipt retains the requested value for comparison only. Positions start at 1 per key and follow acceptance order without gaps.
Rule: The storage owner supplies whether it can honor the promise at the decision. Recording the receipt and making a confirmed value durable are one step. A refusal changes nothing.
```

## Actions

```actions
save(write: Write, key: Key, value: Value, durable: Flag) : returns (receipt: Receipt, outcome: Outcome)
  where write already identifies a receipt for this key and value
  then
    use its receipt and recorded outcome regardless of current durability
    returns receipt, outcome
  where write already identifies a different key or value
  then
    refuses WRITE_CONFLICT "This write already identifies another request."
  where write is new and durable is false
  then
    create receipt for write, key and value at the next position with outcome FAILED
    returns receipt, outcome
  where write is new and durable is true
  then
    retain value for key and create receipt for write, key and value at the next position with outcome CONFIRMED
    returns receipt, outcome
```

## Queries

```queries
_load(key: Key) : optional (value: Value, write: Write)
  Return the value and write of the last confirmed receipt for key. No row without a confirmation.

_result(write: Write) : optional (key: Key, position: Number, outcome: Outcome)
  Return the recorded outcome for this request. No row for an unknown write.

_history(key: Key) : many (write: Write, position: Number, outcome: Outcome)
  Return every receipt for key in ascending position order. No rows before the first receipt.
```
