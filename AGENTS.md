# Made of Concepts · Agent guide

## Designing an application

1. Read the brief and prototype. Identify the outcome, who can cause it and one conflict that matters.
2. Scan [the index](INDEX.md) and [recipe titles](recipes/README.md). Read only relevant entries. Compare purpose, state, actions and failure behavior.
3. If an entry is missing or unsuitable, check the **current** [external collections](SOURCES.md). Search alternate names and combinations. Link a match directly. If a source is unavailable, state that limitation.
4. Name the component that owns the outcome. Describe the trigger, required conditions, effect and competing or late action. Reuse an existing boundary when it can own the decision. Keep private details inside the owner.
5. Call out unresolved product choices that would change the behavior. Preserve the difference between requirements, assumptions and proposed decisions.

A concise design can be enough. For example, “When a draft translation returns, the editor uses [Job Binding](concepts/job-binding.md) and [Versioning](concepts/versioning.md). It can replace only the original, unchanged draft. The product owner still needs to decide whether to retain superseded translations.”

Design requires no code, simulation or framework. When implementation is requested, inspect relevant examples only after choosing the behavior. Choose reuse, adaptation, porting or independent implementation in the product context. Verify the resulting behavior using the product's own process.

## Maintaining this collection

Follow [Contributing](CONTRIBUTING.md). Use public examples and relative links. Keep external discovery links current and pin exact comparisons where possible. Do not copy private project files, introduce runtime dependencies or present external examples as endorsements.
