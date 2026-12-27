# Notes: Chapter V (ch5), printed pp. 66-79, PDF 82-95

## What was done

- Pass 1: read all 14 page images with the OCR beside them; manifest in `manifest.md`.
  The chapter starts at the head of PDF 82 and ends at the foot of PDF 95 (Chapter VI
  starts at the head of PDF 96), so it shares no page with a neighbour.
- Pass 2: wrote `source/entries/ch5.ptx`. Prose from the OCR, checked against the page
  images; every italic word taken from the image. Mathematics read from the page images
  and zooms (`zoom/p84a`, `p85a`, `p87a`, `p88a`, `p88fn`, `p88fn2`, `p89b`, `p89fn1`,
  `p89fn2`, `p90a`, `p90b`, `p91a`-`p91d`, `p92a`, `p93d`, `p94a`, `p95a`).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added, no figures.

## Structure

- Articles 1-15 are `section`s with empty titles, `ch5-art-1` ... `ch5-art-15`.
- Articles 8 and 9 open with an italic run-in "Definition.—": marked up as `definition`
  (`ch5-def-1`, `ch5-def-2`), as ch2 does. In art. 8 the whole first paragraph is taken
  as the definition; "Thus the form f(x)..." is ordinary text after it (PDF 87).
- Proposition I (PDF 88): centred heading, and the article number "10." opens the italic
  enunciation, as in ch3. Propositions II, III, IV (PDF 89, 94, 95) have no article
  number; II sits in art. 10, III in art. 14, IV in art. 15. No "Proof" is printed, so
  the arguments are plain paragraphs. PreTeXt numbers them 5.x; the Roman numerals are in
  the `Original` comments.
- Art. 4's "1st, ... 2nd, ... 3rd, ..." and art. 11's "1st. ... 2ndly. ..." and the
  proof's "1st. / 2ndly. / 3rdly." are kept as paragraphs beginning with the printed
  words, not lists (a list would renumber them).

## Displays and equation numbers

- Per page (body): PDF 87: 1; 88: 4 (one labelled (1)); 89: 3 (one labelled (2));
  90: 5 ((3), (4), (5) and two unlabelled); 91: 1 (four lines); 92: 4 (one the table);
  93: 4; 94: 6 (one inside Proposition III's enunciation); 95: 6 (one inside
  Proposition IV's enunciation). The file has the same, all as `md`.
- (1)-(4) are `md number="yes"` (`ch5-eq-1` ... `ch5-eq-4`); (5) is a two-line display
  whose second line carries the number (`ch5-eq-5` on that `mrow`). References "(1)",
  "(2)", "(3) and (4)", "(5)" are `xref text="custom"` with the printed label.
- **Forced deviation, footnote PDF 88-89:** the footnote holds five displays (Taylor's
  theorem labelled (1), then one labelled (2), two unlabelled, and one of two lines). No
  `md` is allowed in `fn`, so they are set inline as `<m>`, the labels "(1)", "(2)" as
  text, and the footnote's own references "making in (1)", "and (2) becomes" are plain
  text (as ch3 did). A comment in the file says so. These (1), (2) are the footnote's, not
  the text's equations (1), (2).
- The table on PDF 92 ("When x = 1 and y = 1 the given function = 0." with ditto marks)
  is an `md` of four `mrow`s aligned at the first x; spacing by `\quad`. The ditto marks
  are printed as raised commas and are written `\text{”}`. In the fourth line the first
  ditto is worn and looks like ";," (faint mark, kept as a ditto).

## Cross-references

- "(II. 3)", "(II. 15)", "(II. 6)" (PDF 84, 85, 87): live `xref`s with the printed label to
  `ch2-art-3`, `ch2-art-15`, `ch2-art-6`, as ch3 did; the targets exist in ch2's file.
- "(V. 4)", "(V. 6)", "(V. 12)" (PDF 84, 87, 95): `xref`s to `ch5-art-4`, `-6`, `-12`.
- "the next chapter" (PDF 86, 90, 93) is left as plain words, as ch3 left "the preceding
  chapter".

## What looks wrong in the original (kept as printed)

- PDF 91: "and (1 − x), (1 − y), multiplied by the coefficients": a comma between the two
  factors of the fourth term (elsewhere "(1 − x)(1 − y)"). Confirmed on a zoom (`p91d`);
  a comment marks it.
- PDF 84: "The necessity that the fixed result should be in such a form": "fixed" (where
  "final" would be expected) is what the page prints (`p84a`). No comment in the file,
  since it is a word, not a sign.

## Judgments for the reviewer

- PDF 85: "√ − 1" is printed with a short radical and no overline; written `\sqrt{-1}`,
  the only reading that makes sense, with a comment.
- PDF 88-89 footnote: Boole's "1 . 2", "1 . 2 . 3" (products) are written `1 \cdot 2`,
  `1 \cdot 2 \cdot 3`.
- PDF 88: "f(0) will represent a/a": printed so (`p88a`).
- PDF 95: "t₁² = t₁" is written `{t_1}^2`, the square placed after the subscript as printed.
- PDF 95: "Let t₁, t₂ . . . tₙ" and "V = t₁ + t₂ . . . + tₙ": spaced dots as `\ldots`.
- PDF 82: the drop capital "THE" of art. 1 is transcribed "The".
- Hyphens at line ends are joined: "un-interpretable" (PDF 82) as "uninterpretable", which
  the chapter prints mid-line (PDF 83); "know-ledge" as "knowledge"; "free-dom",
  "dua-lity", "uninterpre-table", "con-stituent", "em-ployed", "lo-gical", "equa-tion"
  likewise.

## Conventions to add

- Ditto marks in a display: `\text{”}`.
- The dot of a product of numerals ("1 . 2 . 3"): `1 \cdot 2 \cdot 3`.
- Displays inside a footnote: set inline as `<m>` with the printed label as text (ch3 and
  ch5 both do this).

## Renumbered divisions

None.
