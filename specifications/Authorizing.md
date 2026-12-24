# Authorizing

## Purpose

Determine whether an actor has a current grant for an exact action on a target, without inferring broader rights from a narrower grant.

## Principle

Jay can read a file by invitation and through a team. The invitation ends. Team access still allows reading, but neither path allows editing. When the team grant ends, the next read is denied.

## Types

```types
external Grant
  One distinct route to permission, never recycled.
external Actor
  A specific beneficiary.
external Operation
  One kind of action, such as reading.
external Target
  A resource including its scope.
```

## State

```state
a set of Permissions with
  a unique grant Grant
  an actor Actor
  an operation Operation
  a target Target
  an active Flag

Rule: Each action checks and changes its own state atomically.
Rule: A grant retains its original scope. Withdrawal is permanent for that grant. Refusal changes nothing.
```

## Actions

```actions
grantAccess(grant: Grant, actor: Actor, operation: Operation, target: Target) : returns (permission: Permission)
  where grant is new
  then
    create an active permission for exactly these inputs
    returns permission
  where grant has these same terms
  then
    keep the existing permission including its current active flag
    returns permission
  where grant has different terms
  then
    refuses DIFFERENT_TERMS "This grant already names another permission."

withdraw(grant: Grant) : returns (permission: Permission)
  where grant is unknown
  then
    refuses NO_GRANT "This grant does not exist."
  where grant is known
  then
    set only that permission's active flag to false, even on repeat
    returns permission
```

## Queries

```queries
_allowed(actor: Actor, operation: Operation, target: Target) : one (allowed: Flag)
  Return true exactly when at least one active permission matches all three inputs. Return false for no match, including unknown actors or targets.

_terms(grant: Grant) : optional (actor: Actor, operation: Operation, target: Target, active: Flag)
  Return this grant's terms and active flag, or no row for an unknown grant.
```
