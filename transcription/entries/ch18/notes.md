# Notes: ch18, Chapter XVIII, Elementary illustrations of the general method in probabilities

Printed pages 276-294, PDF 292-310. The chapter takes all of these pages: it starts under its
heading at the top of PDF 292 and ends at the foot of PDF 310. Chapter XIX starts on PDF 311.

## What was done

- Pass 1: read every page image beside `./scan pagetext 292 310`. The manifest is in
  `manifest.md`.
- Pass 2: prose from the OCR, checked line by line against the page images. Every display
  read from 300-900 dpi zooms (`zoom/`). On PDF 305-308 every bar was read on a zoom, since
  the barred letters there (x̄, s̄, t̄, ū) decide the mathematics.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page against the scan: 3, 7, 6, 6, 8, 2, 7, 4, 5, 6, 7, 2, 10, 9,
  5, 9, 7, 4, 1 (PDF 292-310). The file has the same counts.

## Structure

- Articles 1-10 are `section`s with empty titles (`ch18-art-1` ... `-10`), as in ch12/ch14.
- Each "Ex. N.—" is an `example` (`ch18-ex-1` ... `-7`) holding **only the problem's
  statement**. The working follows as ordinary paragraphs of the article. Reasons: Ex. 4
  continues into article 6 and Ex. 7 into article 10, and Ex. 7 has centred headings inside
  its solution, which an `example` cannot hold. ch12 put the whole working inside the
  `example`. A reviewer may want one practice for the whole book (see "Conventions to add").
- Ex. 7's centred small-capital headings "Solution of the first / second / third case" are
  titled `paragraphs` (`ch18-ex7-case-1` ... `-3`) inside article 9.
- Equation numbers start again in each example, so every label is a hand `\tag{N}`, with ids
  `ch18-exN-eq-M`. In a display of several lines the `\tag` is on the line the page prints it
  beside (Ex. 3 (2), Ex. 4 (1), Ex. 7 (2), (3), (6), (7), (11), (12), (13), (14), (16)).
- Short lists printed as centred lines (Ex. 1 "Let x represent ...", Ex. 4 the symbols, Ex. 5
  the syllogism) are `ul marker=""`, as in ch14.
- Cross-chapter references follow the conventions: printed words plus `<!-- XREF -->`, no live
  xref: XVII. 17 (twice), XVII. 18, X. 6, VIII. 7, VIII. 8, VIII. 3, IX. Prop. i., ii., iii.
- "Prop. ii." etc. are printed in small capitals. They are written in lowercase ("Prop. ii."),
  as ch14 writes "Prop. iii.".

## Renumbered divisions

None. Articles 1-10 come out as 18.1-18.10, and the examples as Example 18.1-18.7.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 301: `Prob. xy / c' = pq + a(1 - q)`. The problem seeks Prob. xz / c' (Prob. xz /
  Prob. z on PDF 300), so xy looks like a misprint for xz.
- PDF 302: `z(1 - t) = 0;` and PDF 303: `Prob. z = cp,`. The symbol being worked out is w
  (xy = w, (3)), so z looks like a misprint for w both times. Both z's are clear on a 600-dpi
  zoom.
- PDF 300: "in that category denoted by z". From the data the category is the one whose
  probability is 1 - r, i.e. w, so this may be a misprint for w. Kept as z.
- PDF 307, first display: `(y + ȳz̄) t̄`. Setting x = 1 in (5) gives (y + ȳz), with no bar on
  z, but the page clearly prints a bar on z too (900-dpi zoom).
- PDF 308: "let λ stand for stu + s + t + 1". (10) has stu + s + t + u + 1 = λ, so the u is
  missing here.
- PDF 309: "which root of the above equation ought to taken": "be" is missing.
- PDF 297: "Exposition de la Theorie des Chances": no accent on Theorie.

## Faint marks (kept at their sensible reading, with a comment in the source)

- PDF 296: a speck like an accent over the s of "(1 - x)ys" in the line V = ...: ignored.
- PDF 298: "then our data are,." has a dot after the comma: a speck, ignored.
- PDF 301: the first c' of "Prob. w = c'pq + ac'(1 - q)" is smudged. Read as c', like the
  second c' on that line, which is clear.
- PDF 309: "réader" in the OCR is a speck over the e. The word is "reader".

## For the reviewer to check

1. **PDF 293, General Rule, `Prob. y = (A + cC)/V`.** There is a faint, thin stroke at the
   upper right of the C that could be a prime (C'). It is thinner than the clear primes on
   c' (PDF 299) and E' (PDF 306), and the next sentence defines only C ("C = (1 - u)(1 - x)").
   I transcribed C, with a comment. Since C' would change the formula, please look at it.
2. **Prose: "Ex. N.—" text.** As in ch12, the run-in "Ex. N.—" is not printed, because the
   `example` heading stands for it. The printed label is in the `Original` comment.
3. **Ditto marks, PDF 298.** The symbols list prints ",," under "to the visitation of" on
   the y line. It is kept as ",," text.
4. **PDF 308 (11).** The words "Similarly," and "and" stand at the left of the last two
   lines of the display. They are kept inside the display as `\text{}` on those lines, so
   the whole display stays one display, as printed.
5. **Display layout.** Displays of several lines are aligned with `\amp` where the page lines
   them up on "=", and otherwise centred (`gather`). This is typography only.

## Conventions to add

- "Prob." in mathematics is written `\text{Prob.}\,` (e.g. `\text{Prob.}\, xy = q`).
- The coefficients 1/0 and 0/0 are written `\frac{1}{0}`, `\frac{0}{0}`.
- An "Ex. N.—" whose working runs on past its article (or has headings inside it): the
  `example` holds the statement only and the working follows as paragraphs. The book should
  choose between this and ch12's practice (the whole working inside the `example`).
- Small-capital Roman numerals in references ("IX. Prop. II.") are written in lowercase
  ("Prop. ii."), following ch14.
- Ditto marks in a list are kept as ",,".
