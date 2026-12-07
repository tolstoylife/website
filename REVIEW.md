# Review rules for the tolstoy.life website

What `/code-review` should check in this repository besides bugs. The full conventions are in the parent repository's `AGENTS.md` and in `schema/`; this file lists the ones a change can break without the build or `.github/scripts/validate-frontmatter.mjs` noticing. `src/works/REVIEW.md` adds the rules for texts.

## Always flag

### Accuracy

- A new or changed historical claim (a date, place, person, archival reference) in a wiki page, work page or sidecar with no primary source cited. No unattributed facts and no literary interpretation.
- A conflict between sources settled by dropping one value. Every competing value stays, with the conflict noted in `notes`; the authority order (Jubilee Edition → diaries and letters → Birukoff → Chertkov → Maude) only picks the canonical one.
- A guessed or uncertain date without its `*Approximate: true` companion or a note.
- A date before 1918 without its `…OldStyle` (Julian) companion, or an Old Style value that is off by the wrong number of days (12 in the 19th century, 13 from 1 March 1900).
- A work without both `titleEn` and `titleRu`, or Russian text romanised where Cyrillic belongs. Romanisation follows Library of Congress unless the source uses another system.

### Front matter and files

- A front matter field that isn't camelCase, a date not in ISO 8601, `null` or a missing key for an empty optional field (use `""` or `[]`), or a value outside the schema's controlled vocabulary added without a schema change in the same commit.
- A new source `id` in a `fieldSources` block that isn't in `schema/sources.yaml`.
- Deep metadata (manuscripts, transcriptions, bans, `fieldSources`) written into a work's `.md` instead of its `[id].data.yaml` sidecar.
- A separate wiki article for a work. The work's file in `src/works/` is the only page for it.
- A vault file whose name isn't the human-readable title (`Anna Karenina.md`), or a text landing file without the em dash (`Anna Karenina — Text.md`). Wikilinks depend on these names.
- A wikilink whose target doesn't exist in the vault.
- A wiki or works change with no matching update to `src/sources/index.md` and an entry in `src/sources/log.md` (`## [YYYY-MM-DD] operation | Subject`, operation one of `ingest`, `query`, `lint`, `edit`).
- A visitor-facing change with no entry in `src/pages/changelog.md` when it is meant to be pushed.

### Code

- Tailwind utility classes in markup. Tailwind here only turns tokens into custom properties; styling follows CUBE CSS on Every Layout.
- A hard-coded color, size or space where a design token exists (`src/_data/designTokens/`).
- JavaScript that isn't vanilla ES modules, needs a framework, or breaks the page when it fails to load. Everything is progressive enhancement.
- A network request at build time. The site builds from committed files only.
- Output that differs between two builds of the same input (dates of "now", unsorted lists, random ids). Build artifacts are deterministic.
- A comment longer than one short unwrapped line, or one that retells how a bug was found.

### Words and names

- The words "own", "owner", "owning", "ownership" (also "its own", "your own") in comments, docs or interface text. Quotations, other people's named terms, file names and web addresses are exempt.
- A file, folder, class, id or variable named in a language other than English, or hard-wrapped prose in markdown or YAML. Reader-facing text may be in any language.

## Never flag

- Older entries in `src/sources/log.md` or the changelog written before a rule changed.

## Skip

- `dist/`, `src/_staging/` (unverified and untracked) and `node_modules/`.
