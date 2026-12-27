# Notes: ch16, Chapter XVI, On the theory of probabilities

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), conventions.md, and ch14.ptx as the model
  for article markup (`section` with `<title/>`, ids `chN-art-M`).
- Pass 1: read every page image (PDF 259-268) beside the OCR. Manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch16.ptx`. Prose from the OCR, corrected against the images
  (italics, æ ligatures, accents, footnote marks). Mathematics read from zooms. Page comments
  at each printed page.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added. No figures.

## Counts

- Articles: 9 (sections ch16-art-1 to ch16-art-9).
- Displays: 1 (PDF 267). No other page has a display; the inline fractions 1/6 on PDF 262
  are set in the line, and the data table on PDF 266 is words with ditto marks.
- Footnotes: 5 (PDF 259 two, PDF 261 two, PDF 267 one).

## Judgments for the reviewer

- **PDF 261, after "with determinate frequency."**: a grey smudge, lighter than the ink and
  unlike the page's * and †. Taken as a blot and left out (comment in the source).
- **PDF 262**: the run-in heads "First Datum.—", "Second Datum.—", "Quæsitum.—" are in small
  capitals. They are kept as ordinary words of their paragraphs, not blocks. The same goes for
  "Principle 1st." (PDF 265).
- **PDF 266, "DATA." and "REQUIREMENTS."**: centred small-capital headings inside art. 8. They
  are titled `paragraphs` (ch16-data, ch16-requirements). The paragraph "Here it is seen ..."
  comes after the Requirements `paragraphs`, back in the article.
- **PDF 266, the table of conditional propositions**: a `tabular` of five columns. The ditto
  marks (printed as raised double commas) are `<rq/>`, a closing double quotation mark. The
  row of dots is rendered as dots in each cell. A reviewer may prefer some other rendering of
  the ditto marks.
- **PDF 267, Principle 8**: one quotation runs from "Principle 8." to "acquired." with the
  display inside it. A `q` cannot hold an `md`, so the marks are `<lq/>` and `<rq/>`.
- **Ellipses as printed**: "h_1, h_2, h_3, . ." and "p_1, p_2, p_3, . ." (PDF 267), and
  "A_1, A_2 . . A_n" (PDF 266), all have two dots, written `\,.\,.\,`. In the display on PDF 267
  the left side has three dots (`\ldots`) and the right side two.
- **Footnote titles**: *Port Royal* (Sainte-Beuve), Poisson's *Recherches sur la Probabilitè
  des Jugemens*, and the *Proceedings of the Royal Irish Academy* and *Philosophical Magazine*
  are `pubtitle`. Donkin's "On certain Questions relating to the Theory of Probabilities" is an
  `articletitle`. "the collection of Fragments" (Faugère) is left as plain words, because the
  sentence describes it rather than citing a title. None of these is italic in the print.
- **Line-end hyphens**: "know-/ledge" is "knowledge", as elsewhere in the entry. "long-con-/tinued"
  is "long-continued" and "co-opera-/tion" is "co-operation", since their first hyphens fall
  mid-line. "life-assurance" and "non-occurrence" are hyphenated mid-line and kept.

## Looks wrong in the original (kept as printed)

- PDF 259, footnote †: "Probabilitè", with a grave accent. Confirmed on a zoom.

## Cross-references

- "(I. 13)" (PDF 262) and "(I. 17)" (PDF 264): printed words plus `<!-- XREF: ch1, art. 13 -->`
  and `<!-- XREF: ch1, art. 17 -->`, as conventions.md asks for references into other chapters.
- "(Art. 4)" (PDF 264): `xref` to ch16-art-4 with the custom text "Art. 4".
- "the next chapter" (PDF 268) is left as plain words: it is not a label.

## Renumbered divisions

None.

## Conventions to add

- Ditto marks in a table: `<rq/>` in a `tabular` cell (PDF 266). This is offered as a book-wide
  choice.
- A quotation that encloses a display: `<lq/>` … `<rq/>` around it (PDF 267).

## Unreadable

Nothing.
