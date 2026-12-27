# Notes: ch2, Chapter II (printed pp. 24-38, PDF 40-54)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), conventions.md, the survey, ch1 and the
  reviews of ch1/ch10 for house style.
- Pass 1: manifest in `manifest.md`. The errata leaf (PDF 441) has nothing for pp. 24-38.
- Pass 2: the prose comes from the OCR text, read against every page image. Every display,
  the Greek word, the proposition, and every doubtful mark were zoomed (zooms in `zoom/`).
  The chapter runs from the heading on PDF 40 to the foot of PDF 54 and has no footnotes or
  figures.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counts: 16 articles (sections ch2-art-1 ... 16), 1 definition, 1 proposition, 17 displays
  (8 numbered, (1)-(8)). The displays per page match the scan: PDF 45: 2, 47: 4, 49: 2,
  50: 2, 51: 2, 52: 4, 53: 1.

## Structure judgments for the reviewer

- **Class headings** (PDF 43, 48, 50): "CLASS I.", "CLASS II.", "CLASS III." are centred
  headings set just above the article numbers 5, 11 and 12. Each is a `paragraphs` titled
  "Class I/II/III" (ids ch2-class-1/2/3) inside its article's section, holding the article's
  italic opening sentence and the rest of that article. They are not separate divisions,
  because that would break the article numbering. The class headings print no full stop.
- **Definition** (PDF 41): the run-in italic "Definition.—" is a `definition` (ch2-def-1).
  PreTeXt adds a number the original does not print.
- **Proposition I.** (PDF 43) is a `proposition` (ch2-prop-1). Its enumerated elements
  "1st.", "2nd.", "3rd." are separate paragraphs of the statement. The original sets the
  ordinals in roman inside the italic enunciation; PreTeXt sets the whole statement in italic.
- The italic paragraph at the end of art. 7 ("We are permitted, therefore, ...", PDF 45-46)
  has no heading and is kept as an `em` paragraph, not a block. The same goes for the italic
  clause in art. 11 ("that the literal symbols ... are distributive in their operation", PDF 50).
- The two "general axioms" of art. 13 (PDF 52, "1st. ...", "2nd. ...") are roman paragraphs
  under the text's own word "axioms", not `axiom` blocks.
- The three lines of Milton (PDF 46) are a `blockquote` of three paragraphs, each in `q`,
  with the italics as printed.

## References

- "(II. 3)" (PDF 47) → xref ch2-art-3; "(II. 9)" (PDF 53) → xref ch2-art-9 (custom text).
- Equation references (1), (2), (4), (6), (7) → xrefs to ch2-eq-N, with custom text.
- "Class I." (PDF 51, small-capital numeral) → xref to ch2-class-1 with the text "Class I".
- "the next chapter" (PDF 42) is kept as printed with `<!-- XREF: ch3, ... -->`, following
  the conventions rule against live links into other chapters.

## Readings settled on zooms

- Greek word on PDF 44: βαθυδίνης (acute on ι), written as Unicode text in
  `<foreign xml:lang="grc">`. The PDF build needs a font with Greek.
- PDF 49: "by − minus": the printed sign is a minus, written `<m>-</m>`.
- PDF 50: a speck over the "e" of "except" (line 4) looks like an accent. I read it as
  "except", with a comment in the source.
- PDF 43, 45, 50, 53: "&c." printed with the italic ampersand form ("§c." in the OCR) is
  written `&amp;c.`.
- "à posteriori" (PDF 40) is italic with a grave accent, as printed.
- Line-end hyphens were resolved from the chapter's own spellings: "definition", "property",
  "represented", "equivalent", "reference", "Algebra". "co-ordinate" (PDF 40), "first-born",
  "many-worded" and "deep-eddying" are hyphenated mid-line in the print and keep the hyphen.

## Looks wrong in the original

Nothing. The OCR errors I corrected were "itis", "beemployed", "ofa", "Weare", "Tf",
"Letus", "Asiaties" and "Logie", the garbled formulas, "Czsar"/"Cesar" for "Cæsar", and
"sete rl"/"ps 9" (the words "transposition" and "multiplied", which are clear on the image).

## Renumbered divisions

None. The articles are sections with empty titles, as in the other chapters.

## Conventions to add

- Boole's centred class headings ("CLASS I.") over an article are a titled `paragraphs` inside
  the article's section (PDF 43). Suggest this for any other chapter with such headings.
- Greek words in the text are `<foreign xml:lang="grc">` in Unicode (PDF 44).

## Unreadable

Nothing.
