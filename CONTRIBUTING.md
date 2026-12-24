# Contributing to Made of Concepts

Start with a design question. Look in the [index](INDEX.md), the [recipes](recipes/README.md) and today's [source collections](SOURCES.md). A useful contribution may be a single link with a sentence explaining when to choose it.

- **Existing match.** Follow the [reuse guide](GUIDE.md). Record the fit, the decisive conflict and any local rule in the concept page. Update [reuse decisions](REUSE.md) when the outcome changes.
- **New or revised local behavior.** Follow the [required concept template](TEMPLATE.md) for the short page, full specification and review. See [Job Binding](concepts/job-binding.md).
- **New recipe.** Show the trigger, participants, owner, conditions, outcome and one conflict. Link the concepts used. See [Time-limited holds](recipes/time-limited-holds.md).
- **Implementation reference.** Link the original code at an identifiable revision. Name the language, what it shows and what it leaves out. Use an existing example when useful.

Keep [catalog.tsv](catalog.tsv) aligned with the entries. Put recipes first. Use the exact path and title, a German term, comma-separated aliases and a short purpose. Keep one row per entry. Include the definition name among the aliases if it differs from the title. Link the same full specification from the short page and index. Check the counts and links in the README after additions.

Use your own words for local explanations and publicly shareable examples. Keep one subject per file. Check links and make sure a reader can follow the example without private context. A pull request should explain which design question the change helps answer. Small documentation contributions are welcome.

## Licensing contributions

For a third-party specification, confirm redistribution rights for the exact revision. Preserve its license, copyright and applicable notices with the file. Add the source permalink to the [inventory](upstream/README.md). Keep the original unchanged and explain differences on the concept page. On updates, compare behavior and terms again. If permission is unclear, link only.

Only submit original work you have the right to license. You contribute original documentation, catalog entries, diagrams and illustrations under [CC BY 4.0](LICENSE). This includes concepts, recipes and worked design examples.

You contribute original example code under the [MIT License](https://opensource.org/license/mit). Keep the code in its own directory with a complete MIT license file naming the copyright holder and year. Link to third-party implementations under their own terms.
