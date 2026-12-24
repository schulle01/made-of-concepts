# Researching

## Purpose

Find candidates within an explicit search scope and expose gaps so that a limited search cannot masquerade as proof of absence.

## Principle

A librarian searches two catalogues for an edition. The first is fully checked with no matches. The second yields one candidate before the connection drops. The librarian records partial coverage and sees the candidate alongside the gap. A search under a new spelling leaves the first result intact.

## Types

```types
external Request
  One search attempt, fresh for a refinement.
opaque SourceList
  A finite ordered sequence of Source values compared position by position.
external Source
  One collection within the intended scope.
opaque CandidateList
  A finite ordered sequence of Candidate values compared position by position.
external Candidate
  One possible match, with a stable identity across sources.
Coverage is COMPLETE or PARTIAL or UNAVAILABLE
  Whether the source was fully searched, partly searched or inaccessible.
```

## State

```state
a set of Searches with
  a unique request Request
  a question String
  a criteria String
  a sources seq of Source
a set of Findings with
  a search Search
  a source Source
  a coverage Coverage
  a matches seq of Candidate
  unique search and source

Rule: A search has distinct sources in priority order. Findings refer only to listed sources and contain distinct matches in discovery order.
Rule: An unavailable source has no matches. A missing finding means unchecked. Searches and findings never change.
Rule: Actions check and change state atomically. Refusals change nothing.
```

## Actions

```actions
start(request: Request, question: String, criteria: String, sources: SourceList) : returns (search: Search)
  where request matches a search with identical question, criteria and ordered sources
  then
    bind search to that search
    returns search
  where request matches a search with any of those facts different
  then
    refuses SEARCH_CONFLICT "Use a fresh request for a changed search."
  where request is new and any of these is true (blank question, blank criteria, empty source list or a repeated source)
  then
    refuses INVALID_SCOPE "Give a question, criteria and at least one distinct source."
  where request is new and question and criteria are nonblank and sources is nonempty with distinct entries
  then
    create search with request, question, criteria and sources
    returns search

record(search: Search, source: Source, coverage: Coverage, matches: CandidateList) : returns (finding: Finding)
  where search is unknown or source is outside its scope
  then
    refuses OUTSIDE_SCOPE "This source is not listed for that search."
  where source is listed and its finding matches coverage and the ordered matches
  then
    bind finding to that finding
    returns finding
  where source is listed and its finding differs in coverage or ordered matches
  then
    refuses FINDING_CONFLICT "This search already has a different finding for the source."
  where source is listed without a finding and either matches repeats a candidate or coverage is UNAVAILABLE with nonempty matches
  then
    refuses INVALID_MATCHES "Use distinct matches and none for an unavailable source."
  where source is listed without a finding and matches are distinct and either coverage is not UNAVAILABLE or matches is empty
  then
    create finding with search, source, coverage and matches
    returns finding
```

## Queries

```queries
_scope(request: Request) : optional (search: Search, question: String, criteria: String, complete: Flag)
  Returns the search and criteria. Complete is true exactly when every listed source has COMPLETE coverage. No row for an unknown request.

_findings(search: Search) : many (source: Source, coverage?: Coverage, matches: CandidateList)
  Returns each listed source in priority order with its ordered matches. Unchecked sources have no coverage and an empty sequence. No rows for an unknown search.
```
