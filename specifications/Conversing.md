# Conversing

## Purpose

Preserve the context of a shared exchange across visits, even when a participant withdraws a contribution.

## Principle

Lea asks a question in a project thread. Jo replies there. Lea withdraws her question. A reader sees the withdrawal marker followed by Jo's reply. An attempt to attach that reply to a different project thread fails.

## Types

```types
external Person
  A participant identified by the caller.
external Topic
  The identity of one intended exchange.
external Message
  A stable contribution identity with a total order for ties.
opaque Contribution
  Immutable author, message identity, posting time, nonblank text and optional parent message.

Status is VISIBLE or WITHDRAWN
  Whether readers see the contribution or a marker.
```

## State

```state
a set of Threads with
  a unique topic Topic
  an opener Person

a set of Posts with
  a thread Thread
  a unique message Message
  an author Person
  a time DateTime
  an optional parent Post
  a text String
  a status Status

Rule: A valid parent already exists in the same thread and precedes the reply in ascending time and then message order.
Rule: A withdrawal hides text from readers. Original values remain for duplicate checks. No post moves or reopens.
Rule: Participants are the opener and all authors. Checks and changes are atomic. Refusal changes nothing.
```

## Actions

```actions
open(topic: Topic, opener: Person) : returns (thread: Thread)
  where topic has no thread
  then
    create a thread for topic and opener
    returns thread
  where topic has a thread opened by opener
  then
    use that thread
    returns thread
  where topic has a thread opened by someone else
  then
    refuses ALREADY_OPEN "This exchange already has an opener."

post(thread: Thread, contribution: Contribution) : returns (post: Post)
  where the message exists and thread and all contribution fields match
  then
    use the existing post
    returns post
  where the message exists and any field or thread differs
  then
    refuses MESSAGE_CONFLICT "This message identity already has a contribution."
  where the message is new and thread is unknown
  then
    refuses UNKNOWN_THREAD "Open the thread first."
  where the message is new and thread is known and a supplied parent is invalid
  then
    refuses INVALID_PARENT "Reply to an earlier contribution in this thread."
  where the message is new and thread is known and either no parent was supplied or the supplied parent is valid
  then
    record a visible post with the supplied fields and any parent
    returns post

withdraw(post: Post, author: Person) : returns (post: Post)
  where post is unknown or has a different author
  then
    refuses NOT_AUTHOR "Only the author can withdraw this contribution."
  where post belongs to author and is visible
  then
    mark it WITHDRAWN
    returns post
  where post belongs to author and is withdrawn
  then
    returns post
```

## Queries

```queries
_thread(thread: Thread) : optional (topic: Topic, opener: Person)
  Return the thread's topic and opener, or no row for an unknown thread.

_posts(thread: Thread) : many (post: Post, message: Message, author: Person, time: DateTime, status: Status, parent?: Post, text?: String)
  Return posts by ascending time then message identity. Omit text for withdrawals and parent for top-level posts. No rows for an empty or unknown thread.
```
