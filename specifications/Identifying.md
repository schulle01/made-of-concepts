# Identifying

## Purpose

Recognize the same subject across name changes while keeping identical names from different issuers distinct.

## Principle

Two directories both send a subject called river. Each gets its own identity. When the first changes the displayed name to Morgan, its original identifier still resolves to that same identity. Retiring it does not affect the second.

## Types

```types
external Issuer
  A namespace for stable subject identifiers.
external Key
  A non-recycled subject identifier within that namespace.
```

## State

```state
a set of Identities with
  an issuer Issuer
  a key Key
  a name String
  an active Flag
  unique issuer and key

Rule: Each action checks and changes its own state atomically.
Rule: Issuer and key are permanent. Names may be shared. A retired identity cannot become active again. Refusals leave state unchanged.
```

## Actions

```actions
register(issuer: Issuer, key: Key, name: String) : returns (identity: Identity)
  where an identity already has issuer and key
  then
    keep the original identity, current name and status unchanged
    returns identity
  where no identity has issuer and key
  then
    in the same step as the uniqueness check create an active identity with the supplied values
    returns identity

rename(identity: Identity, name: String) : returns (identity: Identity)
  where identity is unknown or inactive
  then
    refuses NO_ACTIVE_SUBJECT "This subject cannot be renamed."
  where identity is active
  then
    replace its display name with name, even if unchanged
    returns identity

retire(identity: Identity) : returns (identity: Identity)
  where identity is unknown
  then
    refuses UNKNOWN_SUBJECT "There is no such identity."
  where identity is known
  then
    mark it inactive, retaining the original key on every call
    returns identity
```

## Queries

```queries
_resolve(issuer: Issuer, key: Key) : optional (identity: Identity, name: String, active: Flag)
  Return the identity, current name and status for the exact pair, including retired identities. No row for an unknown pair.
```
