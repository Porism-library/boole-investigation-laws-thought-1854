# Notes: ch22, Chapter XXII, On the nature of science, and the constitution of the intellect

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), conventions.md, survey.yml, and ch16 (its
  .ptx, manifest and notes) as the model for article markup.
- Pass 1: read every page image (PDF 415-440) beside the OCR. Manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch22.ptx`. Prose from the OCR, corrected against the images
  (italics, æ ligatures the OCR dropped in every "phænomen-", accents, footnote marks,
  OCR errors such as "propasitions", "problenis", "Ifthe", "ofthat", "noblerfaith").
  All Greek, French and Italian footnotes read from 300- to 1200-dpi zooms. Page comments at
  each printed page.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added. No figures. The Errata (PDF 441) list nothing on pp. 399-424.

## Counts

- Articles: 11 (ch22-art-1 to ch22-art-11).
- Displays: none on any page (the chapter has no mathematics).
- Footnotes: 21 (PDF 417: 1; 422: 2; 427: 3; 428: 3; 429: 4; 430: 1; 431: 4; 432: 2; 436: 1).

## Judgments for the reviewer

- **Greek footnotes (PDF 427-431)** are `<foreign xml:lang="grc">` in Unicode polytonic Greek
  (ch11 used `el`, ch13 `grc`; I chose `grc`, ancient Greek). Readings kept as printed where
  the zoom is clear, even where they differ from the usual text:
  - PDF 427 †: "και πλῆρες" (no accent), "κινησίν".
  - PDF 427 ‡: "ζώοις", "τῆ", "εἰκῆ" printed without iota subscript (the font does print
    subscripts elsewhere, e.g. "αὐτῷ", "ἑαυτῷ" in the note above).
  - PDF 428 †: "δολίη", "ὅππη" without iota subscript; "ἔτ ἐὼν" with no apostrophe after ἔτ.
  - PDF 429 ‡: "τὰναντία" (a grave on the alpha, not a coronis), "τῆ", "καί τὰ φαῦλα".
  - PDF 431 *: "ὑπερκοσμιόις", "παντῶν", "ἀιτίῳ" (breathing on the alpha).
- **Breathings.** At the scan's resolution a smooth and a rough breathing cannot be told
  apart reliably. Where the shape was doubtful I gave the usual form: "ἁψάμενον" (PDF 427,
  looks smooth on the zoom), "ἁπάσης" and "ὁδῷ" (PDF 428), "ἁρμονίη" (PDF 429). A reviewer with
  a better scan may want to check these; none changes the sense.
- **"ἓν"** (PDF 427, 428) read as rough breathing with a grave accent.
- **Verse in footnotes (PDF 428, 431).** The Timon footnote sets five lines of Greek verse, a
  prose line and six lines of English verse on lines of their own; the Hildebert footnote sets
  a line of Milton and its source on lines of their own. A `fn` holds no `p` or `line`, so the
  lines are run together, each starting with its printed first word (comment in the source).
- **Footnote of two paragraphs (PDF 417)**: run together in one `fn` (comment in the source).
- **PDF 423, "Where-ever"**: printed "Where-" / "ever" at a line end. The letters make
  "Whereever", not the entry's "wherever" (PDF 415, 426), so I kept the hyphen: "Where-ever".
  A reviewer may prefer "Whereever" or "Wherever".
- **PDF 431, "laws,-the"**: a short raised stroke after the comma, read as a broken em dash.
- **Specks taken as blots, not punctuation**: PDF 415 (before "or fulfils", after "purpose"),
  PDF 428 (under "ἓν"), PDF 432 (after "Ophite"), PDF 422 (before "la raison").
- **Reader's pencil marks** (not the book's): PDF 423 (bracket round "We know ... cause."),
  PDF 433 (underline under "form" and a marginal mark), PDF 424 and 440 (strokes at the margin).
  On PDF 433 "form a world" is printed; the reader's mark may suggest a correction, but the
  print says "form".
- **PDF 440, "Much of this error"** begins at the margin with no indent, so it continues the
  paragraph.
- **"THE END."** (PDF 440) is kept as a last paragraph of art. 11, "The End.", with a comment;
  it is the volume's close, printed before the Errata.
- **Titles**: `pubtitle` for the English Language, Universal Grammar (PDF 417, roman in print),
  Philosophy of the Inductive Sciences, Essai sur les fondements de nos Connaissances,
  Metaphysics/Met./Metaphysica, Origenis Philosophumena/Orig. Phil., De Iside et Osiride,
  Timæus, De Divinis Nominibus, De Mystica Theologia, Sacred Latin Poetry, Par. Lost,
  Monolog., Del Bello e del Buono. Italic authors' names in citations ("Diog. Laert.",
  "Arist.", "Heraclitus", "Plutarch", "Dion. Areop.", "Ib.") are `em`. "Monologium,
  Prosologium, and De Veritate" (PDF 431) are roman and left as plain words, like the Latin
  phrase "De Uno, Vero, Bono" (PDF 431).
- **Foreign phrases** in italics in the text ("per enumerationem simplicem", "ad infinitum",
  "sui generis") are `foreign xml:lang="la"`; quoted French, Italian and Latin in footnotes
  are `foreign` inside `q`. "plenum", "ego", "non-ego" are `em`.
- **Line-end hyphens** joined following the entry's spelling: "knowledge", "faculties",
  "whatsoever", "correspondence", "Education". "co-ordinate", "ever-strengthening",
  "re-union", "fellow-citizen", "well-known", "truth-illumin'd" are printed with the hyphen
  mid-line and kept.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 421: "bnt partially true".
- PDF 422: "s'enchaînent on ne s'enchaînent" ("on" for "ou"); "d'eminent".
- PDF 431: "Prosologium".
- PDF 432: "in fine in fine"; "all" (no apostrophe) before "unità".
- Greek readings listed above.

## Cross-references

Following conventions.md, references to other chapters are printed words plus a comment:

- "(XX. 22)" (PDF 415): `<!-- XREF: ch20, art. 22 -->`.
- "Chap. v." (PDF 417): `<!-- XREF: ch5, Chap. v. -->`.
- "(IV. XI.)", "(XI.)", "(II. III.)" (PDF 417): each numeral followed by its own comment
  (`ch4, Chap. IV.`, `ch11, Chap. XI.`, `ch2, Chap. II.`, `ch3, Chap. III.`). These are
  references to whole chapters.
- "(III. 13)" (PDF 427): `<!-- XREF: ch3, art. 13 -->`.
- "the previous section" (PDF 433), "the last note" (PDF 431) are left as plain words.

## Renumbered divisions

None.

## Conventions to add

- Greek quotations: `<foreign xml:lang="grc">` (ch11 used `el`; the book should pick one).
- Verse inside a footnote: lines run together, with a comment recording the lineation.

## Unreadable

Nothing.
