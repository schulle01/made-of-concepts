# Routing

## Purpose

Choose an eligible route to a fixed destination without letting fallback bypass the constraints on the original request.

## Principle

A dispatcher has two approved relays for a private message. The first confirms it could not forward the message. The dispatcher selects the second. A delayed duplicate of the first failure returns the same selection. If the second also fails, no public relay can take its place.

## Types

```types
external Request
  One request with fixed purpose and constraints.
external Destination
  The intended endpoint.
external Path
  One route to the endpoint.
opaque PathsInOrder
  A finite ordered list of paths, compared position by position.
```

## State

```state
a set of Routes with
  a unique request Request
  a destination Destination
  a permitted seq of Path
  a failed Number

Rule: The permitted list contains distinct paths in preference order. It and the destination never change.
Rule: Failed counts the prefix known not to have forwarded the request. The next path is selected, or none if the list is exhausted.
Rule: Actions check and change state atomically. Refusals change nothing.
```

## Actions

```actions
choose(request: Request, destination: Destination, permitted: PathsInOrder) : returns (route: Route)
  where request has a route with this destination and ordered list
  then
    bind route to that route
    returns route
  where request has a route with a different destination or ordered list
  then
    refuses ROUTE_CONFLICT "The request already has a different routing policy."
  where request is new and permitted repeats a path
  then
    refuses DUPLICATE_PATH "List each path only once."
  where request is new and permitted has distinct paths, including an empty list
  then
    create route with request, destination, permitted and zero failed
    returns route

ruleOut(route: Route, path: Path, confirmedNotForwarded: Flag) : returns (route: Route)
  where route is unknown or path is outside its permitted list
  then
    refuses UNKNOWN_PATH "This route does not include that path."
  where path is listed for route and confirmedNotForwarded is false
  then
    refuses UNCERTAIN "Confirm that the path did not forward the request."
  where path is in the failed prefix of route and confirmedNotForwarded is true
  then
    returns route
  where path is selected for route and confirmedNotForwarded is true
  then
    increase failed by one
    returns route
  where path follows the selected path of route and confirmedNotForwarded is true
  then
    refuses NOT_SELECTED "Only the selected path can fail next."
```

## Queries

```queries
_selection(request: Request) : optional (route: Route, destination: Destination, selected?: Path)
  Returns the route and destination with the selected path, omitting it when no path qualifies. No row for an unknown request.

_paths(route: Route) : many (path: Path, failed: Flag)
  Returns paths in preference order, marking the failed prefix. No rows for an unknown route or an empty list.
```
