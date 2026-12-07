# Review rules for works and texts

Extra checks for changes under `src/works/`, on top of the root `REVIEW.md`.

## Always flag

- Any change inside a TEXT zone (after `<!-- TEXT — source text, do not modify -->`) other than adding or correcting a `[[wikilink]]`. The source text is never edited, reworded or "tidied".
- A wikilink added to a text whose target doesn't exist.
- A chapter whose `chapterUri` changed. URIs stay stable across renumbering, because annotations follow the URI.
- A footnote in a text by Tolstoy that doesn't begin with its italic label: `<em>Tolstoy’s note.</em>`, `<em>Translator’s note.</em>` / `<em>Translators’ note.</em>`, an edition's editors (`<em><abbr title="…">PSS</abbr> editors’ note.</em>`), `<em>tolstoy.life note.</em>`, or `<em>Note in the 1904 edition.</em>` while the writer is unknown. The same English labels are used in every language version, and word glosses are labelled too.
- A footnote whose wording after the label changed.
- A printed tag that only repeats the label (such as "(Trans.)" or "—Ed.") dropped without a line in that edition's `alignment-notes.md`.
- A Russian version whose PSS labels (*Примечание Толстого.*, *Перевод редакции ПСС.*) were changed from how they are printed.
- Work metadata that an ebook's `content.opf` reads, changed without a source, or an `id` slug changed. The `id` is the key everywhere, including the `tl` toolset.

## Never flag

- Missing footnote labels on wiki, overview and research pages: every note there belongs to tolstoy.life.
- Old spellings, punctuation and capitals in a TEXT zone. They are as printed.
