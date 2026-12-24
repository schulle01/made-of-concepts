# Bookmark · Lesezeichen

Return quickly to an item without changing the item itself.

[Full specification](../specifications/Bookmarking.md)

**Principle.** Sam bookmarks an article at a paragraph. Its public score stays unchanged. After the publisher restricts access, following the shortcut reports the change. Removing it leaves the article intact.

**Variations.** Choose personal or shared collections and how to display unavailable targets. This variant keeps one shortcut per owner and item. Saving several positions requires a different uniqueness rule.

**Composition.** [Authorization](authorization.md) checks the visitor at each visit. The item owner resolves the reference and position then. Bookmark owns the shortcut and rejects a repeated save key with different details. After an uncertain removal, check the exact mark rather than deleting a replacement.

**Another use.** A listener saves a minute in a recording. If the recording disappears, the player reports that the saved point is unavailable.

**References.** [Favorite](https://forum.essenceofsoftware.com/t/favorite-media-in-which-a-user-saves-item-for-later-review/30) also supports private recall. A shortcut here conveys neither a vote nor continuing access. See [reuse decisions](../REUSE.md).

[All concepts](../INDEX.md) · [Guide](../GUIDE.md) · [Find related work](../SOURCES.md)
