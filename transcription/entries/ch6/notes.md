# Notes: ch6, Chapter VI

"Of the general interpretation of logical equations, and the resulting analysis of
propositions. Also, of the condition of interpretability of logical functions": printed
pages 80-98, PDF 96-114. The heading stands under the running head of PDF 96. The chapter
ends partway down PDF 114, which is otherwise blank, and ch7 begins on PDF 115.

## What was done

- Pass 1: read the 19 page images beside the OCR (`./scan pagetext 96 114`). The manifest
  is in `manifest.md`.
- Pass 2: prose comes from the OCR, checked against the page images. Every formula was read
  from the image, with zooms for the dense displays (PDF 100, 103, 104, 106, 107, 110-113).
  Line-end hyphens are joined ("constituents", "coefficients", "represents",
  "independent", "Conjoint", "vanishing", and so on). None of the split words is printed
  hyphenated mid-line anywhere in the chapter.
  OCR errors corrected against the image include: "it has" for the drop-capital "It has",
  "Sterirdvtion" for "interpretation" (PDF 96), "‘That"/"‘This"/"‘The" for
  "That"/"This"/"The", "aftirmation", "ifregard", "Turorem" (small-capital THEOREM), "98."
  for the page number 90 (PDF 106), the tag "(4)" for "(7)" (PDF 111), and "(V1.6)" for
  "(VI. 6)". The OCR also lost display (2) on PDF 107 entirely; it was read from the image.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays per page (the scan and the file agree): 96: 1, 97: 1, 98: 0, 99: 4, 100: 5,
  101: 3, 102: 2, 103: 4, 104: 1, 105: 4, 106: 3, 107: 8, 108: 2, 109: 5, 110: 5, 111: 5,
  112: 5, 113: 2, 114: 0; 64 in all.

## Structure

- Articles 1-18 are `section`s with empty titles (`ch6-art-N`), as in the other chapters.
- Propositions I, II, III are `proposition` blocks (`ch6-prop-1` to `-3`). PreTeXt numbers
  them 6.1, 6.2, 6.3, and the printed label is in the `Original` comment. Propositions I
  and III have their heading above the article number (2., 10.) that opens the statement.
  Proposition II has no article number; it sits inside art. 5, after the paragraph under
  "Form I." No "Proof" is printed, so each argument is plain paragraphs.
- "Theorem.—" (art. 11, PDF 106) is a `theorem` (`ch6-thm-1`), and "Corollary.—" (art. 13,
  PDF 108) is a `corollary` (`ch6-cor-1`). Both are unnumbered in print; PreTeXt numbers them
  6.4 and 6.5.
- "Rule.—" (PDF 99) is a `paragraphs` titled Rule with the italic text in `em`, as in ch12.
- "Ex. 1.—" to "Ex. 4.—" are `example` blocks (`ch6-ex-1` to `-4`), as in ch18. Each holds
  its whole working: Ex. 3 runs to the end of art. 15, and Ex. 4 to the end of art. 17.
- The centred headings "Form I.", "Form II.", "Form III." (PDF 98, 101, 102) are
  `paragraphs` titled "Form I" and so on (`ch6-form-1` to `-3`), opening arts. 5, 7 and 8,
  as ch2 does for its "Class I." headings. Form I holds only the first paragraph of art. 5,
  because the proposition that follows cannot sit inside a `paragraphs`.
- Equations: (1) in art. 5; (1), (2) again in art. 9; (1), (2) again in art. 11, running
  on as (3), (4) in art. 12 and (5)-(11) in art. 15. Because the numbering restarts, every
  label is written by hand with `\tag` (ids `ch6-eq-<art>-<label>`), and each reference is
  a custom `xref` with the printed label.

## Judgments for the reviewer

1. **PDF 113, "Assuming the same definition as in Example 2"**: confirmed on a zoom. The
   definition of responsible beings is in Ex. 3, so this is the author's slip, kept as
   printed. The `xref` goes to `ch6-ex-2`, as printed; the reviewer may prefer to point it
   at `ch6-ex-3` or to drop the link.
2. **PDF 106, the theorem's statement** prints a full stop after "do not satisfy the law."
   before the display `a(1-a) = 0,`. Kept as printed, with a comment.
3. **PDF 110, "the term whose coefficients is −1/0"**: kept as printed, with a comment.
4. **PDF 111 and PDF 100, the lists of symbol meanings** are aligned displays with `\text`.
   PDF 111's ditto marks under "stand for" are written `,,` as printed, and its last entry
   wraps onto a second row as on the page.
5. **"Or," (PDF 107) and "or," (PDF 112)** stand at the left margin on the display's line.
   They are prose words between displays, like "Therefore" (PDF 103) and "therefore,"
   (PDF 110).
6. **PDF 113, the long chain** for `1 - y` is one display with one row per printed line,
   aligned at "=". The closing "with xzw = 0, x(1-z)(1-w) = 0." is its last row.
7. **PDF 111, the development of `y`** is printed on two lines, with the `0/0` term pushed
   right on the second; it is set as two rows.
8. The inline fraction `E'/(E'-E)` on PDF 104 is printed full size in the line, so it is
   `\dfrac`. The other inline fractions (0/0, 1/0, −1/0, 1/2) are small, so they are `\frac`.
9. **Display (7)-(8) and display (9)** are split at the page turn (PDF 111/112) so that the
   page comment can sit between them.

## Faint marks (kept at their sensible reading, with a source comment)

- PDF 103: a speck before "class" in the quoted problem of art. 9.
- PDF 109: a speck after "Prop. 4,".
- PDF 111: a stray mark over the w of the second term `xz(1-w)`.
- PDF 112: a speck after the second "voluntarily" in the Direct Conclusion. The OCR read it
  as a comma, but on the zoom it is a dot below the line, not a comma.
- PDF 114: a speck over the second e of "whatever". It is not an accent.

## What looks wrong in the original (kept as printed)

- PDF 113: "Example 2" for the definition of Ex. 3 (judgment 1).
- PDF 106: "the law." with a full stop inside the theorem's statement (judgment 2).
- PDF 110: "coefficients is" (judgment 3).

## References to other entries (printed words + XREF comment, per conventions.md)

- "(II. 15)" (PDF 96) → `ch2, article 15`
- "(V. 6)" (PDF 96) → `ch5, article 6`
- "(II. 14)" (PDF 104) → `ch2, article 14`
- "Chap. ii." (PDF 105) → `ch2, Chap. ii.`
- "Prop. 4, Chap. v." (PDF 109) → `ch5, Proposition IV` (the same target ch10 uses)

Within the entry: "(Prop. 3)" (PDF 103) → `ch6-prop-3`, and "(VI. 6)" (PDF 109) →
`ch6-art-6`, both custom `xref`s keeping the printed text.

Other chapters already point here: ch10 and ch12 → "Proposition II" (now `ch6-prop-2`);
ch12 → articles 6, 7, 10; ch13 → article 16; ch17 → articles 12, 13. All of these now
exist as `ch6-art-N`.

## Renumbered divisions

None.

## Conventions to add

- Centred headings that group articles without being articles (ch6's "Form I." to "Form
  III.") are a titled `paragraphs` opening the first article they head, as ch2 does for
  "Class I.".
- Run-in "Theorem.—" and "Corollary.—" with no number are `theorem` and `corollary` blocks.
  They then take PreTeXt's chapter-prefixed numbers.
