# Contributing

[AGENTS.md](AGENTS.md) explains how to build the edition, how it is prepared, the principles every change holds to, and how a change is checked. This page covers the editorial work, the layout, the dependencies, and the sources. The [README](README.md) describes what the edition contains, and the introduction (`content/introduction.sfm`, published at [/read/introduction](https://oleb.bible/read/introduction)) gives the reasons for its choices.

## Editorial changes

### Reviewing the readings from Codex Alexandrinus

Each reading printed in the text is a decision in `edition/alexandrinus.json`. It records the note of Brenton's that it rests on, or, for one of the few readings he did not report, `"source_note": null` under the key of its verse with `unreported` (`EXO 9:4 unreported`), the words it replaces, how its English is derived, and Swete's evidence. The English must be Brenton's own, or supplied from the translations [sources/README.md](sources/README.md#english-for-the-readings-from-codex-alexandrinus) names, in King James English, with the source in the reason, or, in a reading he did not report, the editor's rendering of Swete's Greek, with that Greek in the reason: every change of wording, order, or punctuation is declared, and the build rejects a word that is neither his nor declared as supplied.

After changing a decision, run `make review` and read its entry in `build/review/alexandrinus.md`: the passage before and after with its neighbours, the footnote printed, and the Swete record. Check grammar, punctuation, names, numbers, and the words the note identifies.

Print a reading when Swete gives an unambiguous position and the English is supported by Brenton or the translations named in [the source catalogue](sources/README.md#english-for-the-readings-from-codex-alexandrinus). Agreement with Swete does not by itself settle the English or the point of insertion, so consult the page image whenever Swete changes the placement or the interpretation. Keep a doubtful reading as a note, with its reason and a `todo`, rather than supply an unresolved English reconstruction.

### Reviewing the Byzantine readings

The New Testament's changes are decided by the build from the Greek texts and the published witnesses, as [the reconciliation guide](docs/new-testament.md) explains; what the build cannot decide, or decides otherwise than the editor, is a reading in `edition/byzantine.json`. A reading is keyed by the unit it concerns (the verse, and the Received Text's and the Byzantine text's words there, as `MAT 5:39#1`), and gives the edits or a `nochange` ruling, `wording` listing where the words come from and `grammar` listing the kinds of difference, a reason of at most two sentences, and evidence quoted from the sources, which the build checks verbatim: a verse of the Revised Version or Boyd's ASV, or a row of Pierpont's or an apparatus, and, for a reading with `kjv-parallel` in `wording` and for no other, the King James words it follows (`kjv`), with their supplied words in brackets. A placement in `edition/byzantine-placements.json` says which unit a witness's row is about where the code cannot tell; it is objective, with one right answer. A lemma widened by hand is under `lemmas` in `edition/byzantine.json`, keyed by the note. A reading already recorded may be revised when another wording follows RP2026 and the house style better: judge the alternatives on their merits, for a reading has no preference merely because the build accepts it.

The review prints `wording` and `grammar` as `from:` and `gram:` tags.

After changing a decision, run `make review` and read the unit in `build/review/byzantine/<BOOK>.md`: the Greek of both texts at the unit and in the whole verse, the King James words before and after, the verse as printed with its notes' lemmas in bold where its words change (an unchanged verse is quoted once, before its spelling and punctuation are revised), the note as printed, every witness in its own words, the disposition with its tags and a sentence saying how it follows, and the reading if there is one. `build/review/byzantine.md` gives the figures. For a unit that changes, ask in order: is the Greek difference real at this unit, and not orthography; does the instruction bind to the pinned King James text; is the new wording what RP2026's main text says, and not the Received Text's, Hodges–Farstad's, or a marginal alternate's; is it King James English, by the house style; does the seam read; and does the note, put back, give the King James words exactly. For a unit that does not change, ask whether any witness shows the difference at the King James Version's level of literalness: `ev:tcent-reports` on a silent unit is the strongest sign that it does.

Where the Received Text and RP2026 share the Greek and the King James English mistranslates it, a reading keyed by the verse (`LUK 23:42`) gives the edits, each with the printed RP2026 Greek it renders as `greek`, a reason, and quoted evidence; it has no `wording` or `grammar` fields and makes no TR note. The build checks that the Greek is RP2026's and touches no difference from the Received Text. Its review follows the units in `build/review/byzantine/<BOOK>.md`, under the corrections of shared Greek, comparing original KJV with the corrections-only baseline. Unit comparisons show that baseline to the prepared edition, while labelled whole-verse comparisons and the textual variants, which the website publishes, retain all wording changes. The variants apply systematic spelling and punctuation to both sides before verse-specific punctuation revisions. Disagreement among the English witnesses does not by itself justify one.

Pierpont's own corrections of shared Greek, his category c, are decided under `instructions`, keyed by his row (`pierpont 276`): an `edit`, which the row's unit carries out, or a reading of yours that you name as its `carrier`, or else the build itself, reading it from his booklet, or a `nochange`, each naming the RP2026 `greek` it is about. A `former` declaration on a verse-keyed reading or on such an instruction quotes the Vulgate for the former English words, which the note then names instead of "or,". Direct instructions permit exact edits and routine sentence initials; sentence repair or uncertain casing needs an explicit reading. A rendering-check suspicion at a verse with no Greek difference awaits a JSON decision. The named carrier is an editorial judgment; the build checks its existence, that it makes an edit, and its passage, while matching or overlapping edits are only review diagnostics. A `nochange` may coexist with another correction of the same words. The review summary lists every category-c row with its decision and its note.

A reading the build would decide the same way without it is redundant, and a placement the code now makes on its own is stale: each stops the build and names itself, so that the files cannot drift. Remove it.

### Reviewing the notes

The build works out by rule which words each note is about and which of its words are italic. Where a rule goes wrong, a decision under `notes` in `edition/brenton-notes.json` or `edition/kjv-notes.json` gives the note's `lemma`, the words it is about, or its `note`, the note's own words with `{alternatives}` and `_quotations_`. Both print in italics. Alternatives replace the lemma; quotations keep their words and opening capital.

The first alternative in note order measures an inferred lemma, and each alternative echoes the context when the lemma widens. Markers must be paired, nonempty, and unnested. Repeated words are marked where they occur, so each occurrence can have its own role.

Each alternative must replace the whole lemma in its verse without breaking the surrounding grammar. Lexical explanations, analogies, and separate pieces of an abbreviated rendering remain quotations where they cannot make that substitution.

The tests flag a note whose lemma is much longer than its rendering. Read a flagged note. If the rule is wrong, give the note a `lemma`. If it is right, list the note under `shapes` in `edition/brenton-notes.json`.

### Reviewing the citations

A citation that the build can't read stops it and names the note and the words. So does a citation of something the edition doesn't print, which is usually a citation by another numbering. Read the note and the verse it means, and add a decision to `edition/citations.json`. The commonest kinds:

- `numbering` reads the citation by the King James Bible's numbering or the Hebrew's.
- `passages` and `print` say what is cited and what is printed, where the build can't tell.
- `unprinted` is for a citation of something the edition doesn't print, such as a verse that the Vatican text lacks.
- `not_a_citation` is for figures that only look like a citation.

### Reviewing the numbering

The build works out where each verse stands in the King James Bible: the Old Testament's from the table and the words, the New Testament's from the verses the Byzantine text lacks or places elsewhere, which are decisions in `edition/byzantine.json`. It uses STEP Bible's table, the words the two translations share, and the editor's readings in `edition/versification.json`. The result is worked out afresh on each build, so a change to the text carries through to the numbering.

`build/review/numbering.md` lists every run of verses and what it rests on. To correct a run, read both translations and add a reading with its reason. A chapter that a transcription numbers without words (eBible's Proverbs 30) is a `stub` in `edition/versification.json`, and a passage that stands at other numbers than the King James Bible's may be given a note saying so, as a `relocation` there; both are checked against the source and the runs.

### Revising spelling, vocabulary, and punctuation

`edition/revisions.json` holds the edition's revision of the translation. It has six sections: `names`, the proper names respelled by their bearers in the verses listed, with the verses that keep the source form; `words`; `verses`; `passages`, which revises the punctuation of a keyed note or a paragraph of front or back matter; `punctuation`, the systematic rules, each with its reason; and `ligatures`, the letters each ligature is written out as, last of all.

A word is respelled or modernized by an explicit editorial vocabulary decision wherever it is printed as a whole word: in the translation, its notes, and the front and back matter. Each decision gives its reason and preserves the surrounding wording. A word with `"scope": "scripture"` changes only in numbered verses, Psalm titles among them, and in the lemmas (`fq`) and readings (`fqa`) of notes; titles, headings, introductions, and commentary keep the source's grammar, even where they quote it. If such a word also lists `notes`, keys like `1SA 22:9`, it changes only in those notes' lemmas and readings, each of which must have it; this is for a word that is elsewhere a noun. Unscoped words are revised before scoped ones, and the longest match wins. Changes to single verses are grouped under the reason they share, and a change may add a `why` of its own. A verse's change keeps its words, revising only their punctuation and capitals, unless its group declares the kind of wording it changes: `"wording": "spelling"` for a spelling or inflection chosen by sense, or `"misprint"` for a printed English slip its cited evidence establishes; then it changes one word, or a misprint restores one missing word or sets one word for two printed, keeping the others in their order. A group may instead declare `"construction"`, correcting an Old Testament verse's inherited English syntax: its changes to the verse may move words and supply those the syntax needs, but together keep every word they replace. No verse revision changes the New Testament's words. A verse's change is made to that verse alone, as the edition numbers it; the verse must have the words once, only what differs gives way, and a note of the verse that quotes the words changes with them. Two changes may revise one verse, but not the same words of it.

As the principles say, the revision is made last, so a lemma or a `from` names "Jezekiel" if the source does, and "Thæman", whose ligature is written out after every other decision. A respelling writes its word with the letters, and does more than write out a ligature.

## Changing the layout

PTXprint's configuration is in `config/`, on top of its layout for the Berean Standard Bible (BSB):

- `layout.ini` overrides the layout settings. The title page is printed from the title and subtitle given here.
- `ptxprint-mods.sty` overrides paragraph and character styles.
- `ptxprint-mods.tex` holds the TeX changes: hyphenation, note placement, and folios.
- `protrusion.tex` lets punctuation hang slightly into the margin. It affects line breaking, so changing it can change pagination. (The word space is the font's own: the Utopia-based OLEBFont's is widened by a fifth when it is assembled.)
- `changes.txt` holds PTXprint's text substitutions.

The tests require every setting in `layout.ini` and `ptxprint-mods.sty` to change the value it overrides, so a setting that repeats the default must be removed.

Run `make test-tex` after changing the TeX files. If a difference was intended, save the new expected output of the protrusion test with `make test-tex-save` and review the diff.

The Latin typeface is OLEBFont, assembled when the image is built. Where the host has Valkyrie OT, it is Valkyrie with the superior letters and colon its `sups` feature lacks added from newpx's npxsups, and GFS Heraklit is installed for Greek; otherwise it is Utopia with the characters it lacks added from Erewhon, and GFS Didot is installed. Valkyrie is proprietary, so it is never committed: `make bootstrap` finds its faces on the host through fontconfig (`fc-list`) and copies them into `build/valkyrie/` for the image build, which assembles OLEBFont from them. Run `make bootstrap` again after installing or removing Valkyrie; an incomplete installation stops it, and `make bootstrap WITHOUT_VALKYRIE=1` builds the Utopia image a pull request gets on a host that has Valkyrie. [The fonts](docs/font-normalization.md) explains how both recipes are assembled and tested. `make font-specimen` renders a specimen to `dist/olebfont-specimen.pdf`.

## Code style

`make lint` checks the Python with Black, isort, and strict mypy, and checks the Makefile and Dockerfile. `make lint-fix` applies the formatting. The website is checked separately with `npm --prefix site run lint`: ESLint, Prettier, and vue-tsc, once `npm --prefix site ci` has installed them. `npm --prefix site run lint:fix` applies automatic fixes and checks types.

Annotate every Python function, and do not suppress type errors. Keep the shapes of the decision files in `policy_schema.py` and of USJ in `usj.py`, and keep dynamic typing and casts at the JSON and upstream-library boundaries.

The tests share one prepared edition (`edition` in `tests/conftest.py`). A test of a decision declares a changed policy with `changed(policy, name, change)` and runs the stage that reads it, on a small document of its own where it can, not on the whole edition.

## Updating dependencies

Renovate opens pull requests for the Python packages in `requirements.txt`, and for the base image and the PTXprint, usfmtc, and Utopia commits in the `Dockerfile`. The font archives in `sources/` are updated by hand, each with its hash in the `Dockerfile`. Renovate also covers the exact Node package versions in `site/package.json`; commit `site/package-lock.json` with dependency changes, then run `npm --prefix site run lint`, `npm --prefix site test`, `make site`, and `npm --prefix site run test:integration`. Unit tests need no generated files; integration tests require the scripture export and built site. Use `npm --prefix site run test:watch` while developing unit tests.

The build refuses to run in an image made from a different `Dockerfile`, `requirements.txt`, font script, or font archive, so run `make bootstrap` after changing any of them.

The base image is an Ubuntu LTS tag, and its packages come from Ubuntu's live repositories. Rebuilding the image later can bring in a newer TeX, which may change pagination. After a new Ubuntu release, run `make test` and look at the sample.

When upgrading PTXprint, check the places that depend on its internals:

- `config/protrusion.tex` and `config/ptxprint-mods.tex` wrap PTXprint's private macros for fonts, tables, and margin notes. The TeX tests run outside PTXprint, so only the build exercises them.
- `src/bible/typeset.py` refuses a PDF when PTXprint's log has its warning that the layout did not converge within the `-R` passes; PTXprint itself exits with success. `tests/test_ptxprint.py` runs the pinned `run_xetex()` to check that it still logs the warning.
- `config/changes.txt` restores the space that PTXprint's parse of every book drops between a quotation link's one reference and the agreement after it (usfmtc's canonical form unwraps an `\xt` that holds a single `\ref` and loses the space after it). `src/bible/verify.py` compares PTXprint's processed copy with what was sent word by word, so a lost space stops the build; remove the rule once usfmtc keeps the space.
- `src/bible/fill_layout.py` runs in PTXprint's pool workers, where it takes the worker's filler (`multiprint._worker_ctx`), calls `PTXFiller.solve()` itself, and reads the layout the filler ends on: `underfills`, `parlocs`, `timedout`, `cancelled`, and the initial layout in `hooks.basestate`. PTXprint returns a status and a message alone, and leaves the pages to the caller. Where that layout leaves a page short, it calls `solve(restart=True)`, which reads the adjustments the filler saved (`view.get_adjlist`) and goes on from the first short page: the filler can take a layout it cut at a chapter for the whole book, and stop before the book's end. `tests/test_fill.py` runs the pinned `solve()`, restarted too, to check it.

Then look at the sample: the notes should stand beside their verses in the margin, those that would crowd it and the front matter's footnotes at the foot of the page, and the introduction’s book-name table and the abbreviations table should be intact.

## Updating source texts

Replace a source archive only on purpose. Download the new one somewhere else first and compare it with the old one: the copyright notice, the list of books, chapter and verse labels, notes, italics, tables, and appendices. Then commit the new archive together with its hash in `src/bible/sources.py` and the new retrieval date in `sources/README.md`. The New Testament's Greek texts and witnesses are pinned the same way; the two PDFs among them are read by Poppler inside the container on every build, and the readers' counts (7,957 verses printed, 1,885 rows of the collation) say if a conversion changed.

## Submitting changes

1. Check the change as [AGENTS.md](AGENTS.md#checking-a-change) says, and look at the rendered pages.
2. Explain every intended difference there, in the commit message or pull request. Commit configuration, dependency, and source changes together.
3. Open a pull request. CI must pass before merging.

CI runs the lint, the tests, and the full build on pull requests and on pushes to `master`, builds the VitePress site on pull requests too, and publishes the site and PDF from `master`. It also lints the Markdown, which no Make target does. Only the `master` build installs Valkyrie OT, from the `FONT_URL` and `FONT_TOKEN` repository secrets, before anything else runs; a pull request, which cannot reach the secrets, is set in Utopia.
