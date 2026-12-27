# Notes: Chapter VIII, On the reduction of systems of propositions

PDF 130-145 (printed pp. 114-129). The chapter has the whole of each page: it begins at the
heading on PDF 130 and ends at the foot of PDF 145; ch9 begins on PDF 146.

## What was done

- Pass 1: read the OCR of PDF 130-145 against each page image; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch8.ptx`. Prose comes from the OCR, checked line by line against
  the page images. Every display was read from zooms at 300-450 dpi (`zoom/`), with special care
  for the overbars on PDF 135, 136, 144 and 145. Fourteen articles as `section`s with
  `<title/>`. Propositions I-V as `proposition`s, the Corollary (PDF 137) as `corollary`,
  Ex. 1 and Ex. 2 as `example`s holding the statement only (the solutions follow as plain
  paragraphs, as in ch12 and ch18), and the Rule (art. 8) and the Note (art. 9) as titled
  `paragraphs`, as in ch12's Rule.
- Equation numbers start again in arts. 2, 3, 4, 7, 10 and 14, so every label is a hand `\tag`
  on an `mrow` with an id `ch8-eq-ART-N`, and each reference to one is an `xref text="custom"`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count, page by page, checked against the scan. They agree except on PDF 139, where
  the block "X - 2XY + Y = 0, / or X(1 - Y) + Y(1 - X) = 0. (2)" is split into two displays
  at the "or". The same goes for every left-margin "whence," or "or," (PDF 131, 132, 135,
  136): the word becomes prose between two displays.
- No new macros. No figures.

## Errata (PDF 441) on these pages

The book's errata list seven corrections on pp. 119-129. As in ch4, each is **kept as printed**
with a comment quoting the erratum, except the "imperfect w" items. There, as the conventions
say, the broken glyph is written as w.

| page / line | PDF | printed | erratum | transcribed |
|---|---|---|---|---|
| 119, l. 6 | 135 | eq. (3) x̄ȳ = (broken w)̄ z̄ | w imperfect, like v | w̄z̄ |
| 119, l. 10 | 135 | c′(x̄ȳ − w̄x̄) | read w̄z̄ | as printed, comment |
| 120, l. 1 | 136 | last term (0/0) ȳz | read z̄ | as printed, comment |
| 128, l. 4 fr. bottom | 144 | first factor … + w̄ȳ | read x̄ | as printed, comment |
| 128, l. 6 fr. bottom | 144 | yz(xw̄ + x) | read xw̄ + x̄w | as printed, comment |
| 128, l. 8 fr. bottom | 144 | eq. (4) first w̄z̄, broken w | w imperfect, like v | w̄z̄ |
| 129, l. 2 | 145 | eq. (5) xyz + xȳz | read x̄ȳz | as printed, comment |

## Looks wrong in the original (kept as printed)

- PDF 138, Prop. IV: the expansion is written V₁x + V₀(1 − x) and "V₁ and V₀", but the result
  is "V₁ V₂ = 0" and the text goes on with "V₁ and V₂". This is not in the errata. Kept, with a comment.
- PDF 132: "in the full development V₁ wherein t …" has no "of", unlike the parallel phrase
  "full development of V₂". Kept.

## Judgments for the reviewer

- PDF 134, the list "Represent the property A by x; / ,, the property B by y; …": a
  `ul marker=""`, with the ditto marks written ",," (as ch15 and ch18 do).
- PDF 141, "s = similar." etc.: a display with `\text`, aligned at "=" (as ch19 does).
- PDF 137-138, the Corollary: the statement is the first sentence, with its display. "Such
  equations are, indeed, …" follows as a plain paragraph.
- PDF 140, the Rule: italic prose is `<em>`. The three transformations are a display, with "into"
  as `\textit{ into }`. "1 − X = 0" stays outside the `<em>`, since it is roman on the page.
- Chapter references follow the conventions: "Chap. vi.", "Chap. iv.", "Chapter iv." are
  printed words with `<!-- XREF -->` comments. (II. 15), (V. 6) and (IV. 15) are live `xref`s to
  `ch2-art-15`, `ch5-art-6` and `ch4-art-15`. "Prop. 3, Chap. v." and "Chap. v. Prop. 4" link to
  `ch5-prop-3` and `ch5-prop-4`. In the Note (PDF 140), "(3) Prop. 3" links to `ch4-eq-3` and
  `ch4-prop-3`, checked against ch4's text (w = st(p + r)). Prop. 2, Chap. vi., (VI. 5) and
  (VII. 15) are XREF comments, since ch6 and ch7 are not yet transcribed.
- PDF 135: in "c x̄yz" (the w = 1 expression and the first factor of (4)), the bar is over the
  x alone, as the zoom shows.
- Hyphenated line ends were joined to the chapter's own spellings ("coefficients", "premiss",
  "premises").

## Renumbered divisions

None. The articles are sections 8.1-8.14, matching the printed article numbers.

## Conventions to add

- **Errata**: keep the printed reading, with a comment quoting the erratum (PDF 441). The
  exception is an "imperfect w", which is written w as the conventions already say. ch4 and ch8
  both do this.
- **Ditto marks** in a list of lines: ",," as printed (ch15, ch18 and ch8; ch16 differs).
