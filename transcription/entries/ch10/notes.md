# Notes: ch10, Chapter X, "Of the conditions of a perfect method"

Printed pages 150-158, PDF 166-174. The chapter opens under the running head of PDF 166 and
ends partway down PDF 174, which is otherwise blank; ch11 begins on PDF 175.

## What was done

- Pass 1: read the nine page images beside the OCR (`./scan pagetext 166 174`); manifest in
  `manifest.md`.
- Pass 2: prose from the OCR, checked line by line against the images; every formula read
  from 300-dpi zooms (600 and 1200 dpi for the doubtful places below). Line-end hyphens
  joined in line with the chapter's own spellings: "coefficients" (printed whole mid-line on
  PDF 167), "constituents", "method", "equivalent", "independent", "without".
  OCR errors fixed against the image: "vii." for "viii." (PDF 166), "Ist" for "1st",
  "‘This"/"‘There" for "This"/"There", "sitigle" for "single", "containmg", "willbe", and the
  like.
- Pass 3: `./scan validate`: clean, every reference has its target.
- Displays per page (the scan and the file agree): 166: 0, 167: 2, 168: 6, 169: 3, 170: 3,
  171: 4, 172: 3, 173: 4, 174: 0; 25 in all.

## Structure

- Articles 1-9 are `section`s with empty titles, `ch10-art-N`, as in ch1.
- Propositions I, II, III are `proposition` blocks (`ch10-prop-1` to `-3`). PreTeXt numbers
  them 10.1, 10.2, 10.3; the printed label is in the `Original` comment. Propositions I and
  III are printed with their heading above the article number (3., 7.) that opens the
  statement. Here they sit inside sections 3 and 7, so the section number comes before the
  heading. Proposition II has no article number and sits at the end of article 5.
- No "Proof" is printed, so each argument is plain paragraphs after its block.
- Equations: the chapter numbers (1)-(6) in article 3, then starts again at (1), (2) under
  Proposition II and again under Proposition III. So all are hand-labelled with `\tag`
  (`ch10-eq-3-N`, `ch10-eq-p2-N`, `ch10-eq-p3-N`), and the references to them are custom
  `xref`s with the printed label.

## Judgments for the reviewer

1. **PDF 171, `t = E'/(E' - E)`** (the only one that changes the mathematics). The
   denominator's second E has a raised mark at the height of a prime. Seen at 300 and
   1200 dpi, it is shaped like a comma (round head, curved tail), not like the straight
   wedge primes on the other E's. The sentence needs a comma at that point, and the four
   cases just below all print the denominator as `E' - E`. I have transcribed `E'-E,`, with
   a comment in the source. If the reviewer reads the mark as a prime, the printed formula
   is `E'/(E'-E')`, a misprint to be kept as printed.
2. **PDF 167, the italic paragraph "Hence the object of this Proposition may always be
   accomplished …"**. It is printed in italics with no heading, and I kept it as a paragraph
   in `<em>`, not as a block. A `corollary` would take a number from the counter the
   propositions use, and Proposition II would then print as 10.3. It reads as the working
   rule that completes the problem-type Proposition I.
3. **PDF 171, Proposition II (1)** is printed `Et + E'(1 - t),` with no "= 0"; kept as
   printed (it is an expansion, not an equation).
4. **PDF 168, the three primary forms** `X = vY`, `X = Y`, `vX = vY` are aligned at "=". The
   middle one has extra space where the v would be; this is typography and is not
   reproduced.
5. **PDF 171, the four cases** are a four-line display, aligned after the ordinal
   ("1st." ...), which is set as `\text{}`.

## Faint marks (kept at their sensible reading, with a source comment)

- PDF 167: a mark between "in" and "the" ("in-the" in the OCR) is a speck; "in the".
- PDF 169: a speck after "v," in "v, v', v''"; not transcribed.
- PDF 169: in "1 - t, 1 - z" the second minus is worn and slightly wavy; read as a minus.
- PDF 173: a speck in "If A = 0" and a stray mark above the t of "(1 - t)" in the display;
  not transcribed.

## What looks wrong in the original

Nothing confirmed. (See judgment 1 for the one doubtful formula.)

## References to other entries (printed words + XREF comment, per conventions.md)

- "Chapter viii." (PDF 166, 168) → `ch8, Chapter VIII`
- "Chap. v. Prop. 4" (PDF 167) → `ch5, Proposition IV` (I assume ch5 prints the heading as
  "Proposition IV.", the way this chapter does)
- "Prop. 2, Chap. vi." (PDF 167) → `ch6, Proposition II` (same assumption)
- "(VIII. 4)" (PDF 168) → `ch8, article 4`
- "(IX. 1)" (PDF 168) → `ch9, article 1`
- "Chap. ix. Prop. 3" (PDF 172) → `ch9, Proposition III` (same assumption)
- "(XIV.)" (PDF 173) → `ch14, Chapter XIV`

## Renumbered divisions

None.

## Conventions to add

- Propositions printed "Proposition I." etc. are `proposition` blocks using PreTeXt's
  chapter-prefixed number, with the printed label in the `Original` comment.
- A chapter whose equation numbers start again inside it is hand-labelled with `\tag`
  throughout, with ids of the form `chN-eq-<art or pK>-M`.
- "&c." in mathematics is written `\text{\&c.}`.
- An italic statement with no heading that follows a proposition's argument (a rule or
  corollary) stays an italic paragraph (`em`), so that it takes no number from the
  propositions' counter. (Proposed; see judgment 2.)
