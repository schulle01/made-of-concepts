# Writing a concept

Use this template for every new or behavior-changing **local** concept. Start with the [reuse guide](GUIDE.md). Keep a matching [upstream specification](upstream/README.md) intact. Document a local extension separately and specify the behavior it owns. A link correction or a product example alone needs no new specification.

Every concept has two parts. The short page helps people choose. The specification lets a reader predict what happens. For an exact match, point **Full specification** to the unchanged upstream file and name the adopted variant. For a local design, write the specification below.

## 1. Concept page

Copy [Versioning](concepts/versioning.md) into `concepts/<slug>.md`. Keep the first two lines of content useful in the [index](INDEX.md).

- **Title and purpose.** English name · German name, then one sentence stating the benefit.
- **Full specification.** Link directly to the definition below.
- **Principle.** Show the decisive case in everyday language.
- **Variations.** Name product choices and what would require a different rule.
- **Composition.** Who supplies each outside fact, when must it hold, and who owns the final effect? Who prevents duplicate effects and resolves uncertain outcomes? Link related concepts or a recipe.
- **Another use.** Map the same rule to a second setting. If it breaks, narrow the claim.
- **References.** Identify the closest design and decisive difference, or record the gap. Link existing implementation examples with their limits when useful.

Update the [catalog](catalog.tsv) and index per [Contributing](CONTRIBUTING.md). Use one catalog row for both files.

## 2. Full specification

Copy [Versioning.md](specifications/Versioning.md) for a working example. The outline below shows what to replace. Use one gerund as the definition name, matching `specifications/DefinitionName.md`. Keep exactly these six headings, in order, without subsections or application links.

````markdown
# DefinitionName

## Purpose

What useful capability would be lost or what failure could occur without this mechanism?

## Principle

Show a starting situation, who acts, what changes and what someone observes. Include a conflict when it explains the purpose.

## Types

```types
external Subject
  What one identity denotes and when it changes.
```

## State

```state
a set of Entries with
  a unique subject Subject

Rule: State what must remain true, including after refusal.
```

## Actions

```actions
act(subject: Subject) : returns (entry: Entry)
  where no entry exists for subject
  then
    create entry for subject
    returns entry
  where an entry already exists for subject
  then
    refuses ALREADY_PRESENT "This subject already has an entry."
```

## Queries

```queries
_get(subject: Subject) : optional (entry: Entry)
  Return the entry for subject. No row for an unknown subject.
```
````

Replace the example's names, uniqueness and duplicate policy with the actual domain rules. Leave the types or queries fence empty if unused.

## 3. Review before accepting

Run `sync-engine check-design specifications/*.md` with [MIT-SDG Sync Engine](https://github.com/mit-sdg/sync-engine) (baseline `@mit-sdg/sync-engine` 1.2.0). Pass the original paths of adopted definitions to the same command. This checks form. A reviewer must also answer these questions from the text alone.

1. **Boundary.** Which plausible wrong design does the purpose rule out? Can this concept deliver the stated benefit using only its own state and explicit inputs?
2. **State.** Who owns each fact? Declare identities, alternatives, multiplicity and enforceable uniqueness in Simple State Form. Express remaining invariants as `Rule:` lines. What is permanent, reversible or deliberately absent?
3. **Actions.** Give each domain action named inputs and results. Cover each case exactly once. A branch ends in a result or a stable refusal with the resulting state clear. Check and change contested facts together. What happens on a retry, stale input or concurrent request?
4. **Observation.** Which result or read proves the outcome? For each read specify `one`, `optional` or `many`, the unknown or empty case and a deterministic order for multiple rows.

In the pull request, record the form check and one revealing sequence per concept, including the state left behind. A second reader should be able to predict the same result. No prototype code or simulation is required.

## Five worked examples

| Start with | Decisive question |
| --- | --- |
| [Job Binding](concepts/job-binding.md) | Can switching pages redirect an answer? |
| [Versioning](concepts/versioning.md) | Does restoring old text revive a stale edit? |
| [Publication](concepts/publication.md) | Can an old confirmation replace a later success? |
| [Resumption](concepts/resumption.md) | Who can restart when the earlier effect is unknown? |
| [Reconciliation](concepts/reconciliation.md) | What if two conclusive sources disagree? |

The six-section contract follows MIT-SDG's [specification format](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/docs/user/reference/concept-specification.md), [design guidance](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/docs/user/design.md) and [Simple State Form](https://github.com/mit-sdg/sync-engine/blob/86145eb4207db15e12e2c56de9f323cadb4e23bd/packages/ssf/README.md). The short page, second use and review record are Made of Concepts conventions.
