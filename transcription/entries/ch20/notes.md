# Notes: ch20, Chapter XX (Problems relating to the connexion of causes and effects)

PDF 336-391, printed pp. 320-375. Transcribed entire, from the chapter heading (PDF 336) to the
last line of art. 26 (PDF 391). Chapter XXI begins on PDF 392.

## What was done

- Pass 1: read the OCR text of every page and each page image; manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked against 300-dpi zooms of every page (two zooms a page,
  top and bottom); every display read from the zooms, with 600-900 dpi zooms wherever an
  overbar, a subscript, a prime or a misprint had to be settled. 26 articles, 10 problems,
  1 theorem, 11 footnotes, 2 titled `paragraphs` (First Case, Second Case), 1 blockquote.
  Page comments at each printed page.
- Pass 3: `./scan validate` clean; every reference has its target. (Three degree signs were
  changed to `<degree/>` at the validator's request.)
- The Errata (PDF 441) were read for this chapter's pages; each erratum that falls here is
  recorded in a comment at its place and below. None was applied (the conventions apply the
  errata only for the broken w, and there is none in this chapter).

## Structure and markup judgments (for the reviewer)

1. **Problems I-X** (run-in "PROBLEM I.—", small capitals) are `problem` blocks holding the
   statement only; PreTeXt prints "Problem 20.1" etc. The printed label is in the Original
   comment. The solutions follow as plain paragraphs, since they run across articles.
   Problem V (PDF 351) and Problem VI (PDF 352) are not at the head of an article.
   **Problem 7** (PDF 362) is printed with an arabic 7 among Roman numerals; kept in the comment.
2. **Problem X** (PDF 374): its statement is italic in the original, so it is in `em` (a
   `problem` is not set italic by PreTeXt). The other problem statements are roman.
3. **Art. 21 theorem** (PDF 382): "The calculated probability of any phænomenon y ... would
   present itself." is printed italic with no heading after "we have the following theorem:"; it
   is a `theorem` (PreTeXt adds "Theorem 20.11"), its statement left upright in the source.
4. **The Rule** of Problem 7 (PDF 367) is three italic paragraphs with no heading ("in the form
   of a rule, as follows:"); kept as paragraphs in `em`, not a block. Referred to later as "the
   Rule" (PDF 369), left as text.
5. **First Case / Second Case** (PDF 374, 377), small-capital run-in heads: titled `paragraphs`.
6. **Donkin's verification** (PDF 378-379) is printed as paragraphs opening and closing with
   quotation marks, with displays inside. A `q` cannot hold displays, so it is a `blockquote`;
   the printed quotation marks are therefore not shown. Please check this choice.
7. Two verbal results set beside a brace with a formula (PDF 370) are displays built with
   `\left.\begin{array}{l}\text{...}\end{array}\right\}`; the words "con-/spire" are joined.
8. "Probability that if the event A₁ occur, E will occur = p₁." (PDF 369), set on its own line,
   is a display with `\text`.
9. Footnote 1 (PDF 337) has a second paragraph with a small display of four ratios; footnote 2
   (PDF 352) has four paragraphs (the quotation's two each opening with quotation marks). A
   footnote holds one paragraph and no display, so both are run together (ratios inline, the
   quotation as one `q`).
10. **Footnote † on PDF 384** ("See an interesting paper by Prof. Forbes ... Mill's Logic,
    chap. xviii."): the page prints no dagger in the text (zoomed at 600 and 900 dpi; only a
    speck at the end of the line "vigorous protests"). The note is attached after "vigorous
    protests", which its matter fits (Forbes's paper protested against such reasoning). A
    reviewer may prefer another place.
11. Footnote * on PDF 386 is marked after the display (m + 1)/(m + 2); the `fn` follows the
    display.
12. Displays with several printed lines and one label: the `xml:id` and `\tag` are on the line
    against which the label is printed, or the last line where it is centred.
13. Words printed in the left margin of a display ("Or", "whence", "since", "wherein", "and",
    "Then since") are prose between displays, as in ch13.
14. Eq. (1) of Problem IV (PDF 350): the last line "+ terms whose coefficients are 1/0." is
    printed centred after the full stop of the line above; kept as a third line.
15. PDF 390: the OCR shows a "(5)" by the display p(p−1)..(p−r+1 (1/2)^p; the page prints no
    label there (checked on the page image).

## Cross-references

- Into other chapters (printed words + `<!-- XREF -->`, per conventions): Chap. xi. (PDF 336,
  ch11); (VIII. 7) (PDF 338, ch8 art. 7); (XVII. 17) (PDF 339, ch17 art. 17); (XIX. 12)
  (PDF 340, 358, ch19 art. 12); Chap. XVI. (PDF 351, ch16); Prop. i. Chap. ix. (PDF 363, ch9
  Prop. 1); Prop. ii. Chap. IX. (PDF 366, ch9 Prop. 2); Chap. XVII. Prop. iv. (PDF 368, ch17
  Prop. IV); Chapter XIX. (PDF 376) and Chap. xix. (PDF 391), ch19.
- Within the chapter, `xref`: Problem I. (PDF 352, 355), Problem i. (PDF 361), Problem 9
  (PDF 385), Art. 23 (PDF 391), and every equation number.
- The small-capital Roman numerals in "Chap. xi.", "Prop. i.", "Chap. ix.", "Prop. ii.",
  "Prop. iv.", "Problem i.", "Chap. xix.", "chap. xviii." are written in lower case (as
  ch12/ch13); full-size capitals ("Chap. IX.", "Chap. XVII.", "Chap. XVI.") are kept.

## Errata (PDF 441) that fall in this chapter (kept as printed, comment at each place)

- p. 322 bottom line (PDF 338, eq. (6)): "read the second term as s̄t̄xȳ". The page prints two
  bars over s and none over t (zoomed 600 dpi); transcribed `0\bar{s}tx\bar{y}`.
- p. 330 l. 6 (PDF 346): "for ν′ read n′" — printed (n + 1)(ν′ + 1).
- p. 331, 5 from bottom (PDF 347, eq. (10)): "for p′m read h′m" — printed h(p′m − l).
- p. 334 l. 16 (PDF 350): "supply the letter s" — printed x̄y¯tz, a bar over nothing;
  transcribed `\bar{x}y\bar{\phantom{s}}tz` (render risk: check the bar shows).
- p. 351, 10 from bottom (PDF 367): "for v₁ read x₁" — printed v̄₁ in the second rule paragraph.
- p. 364 l. 21 (PDF 380): "for 91° 4187 read 91°·4187".
- p. 373 l. 7 (PDF 389, eq. (2)): "for p=r read p − r" — exponent printed p = r.
- p. 373, 3, 5 and 6 from bottom (PDF 389): "for 1 read 0^m" — the leading 1 in the three
  expansions t^m = 1 + ..., D^m(...) = {1 + ...}, = (1 + ...).

## Looks wrong in the original (kept as printed; each zoomed to confirm it is the page's)

- PDF 338: "ȳ for 1 = y" (for 1 − y), zoomed 600 dpi.
- PDF 344: "Let xy = s" (for xz = s); a reader has pencilled z over the y.
- PDF 347: "h = (lh′ + h(h′m − l) ± √[...])/2hh′" — the first member printed h (for u).
- PDF 348: "(a − 1) b − 1)" — opening bracket missing.
- PDF 348: "the expression is unaltered This" — no full stop.
- PDF 351: radical printed short over "(1 − p)" in √(1 − p)(1 − q); set over both factors, as
  the symmetry with √(pq) requires (rule for short radicals).
- PDF 358: "must / must" repeated across the line break.
- PDF 359: "(μ − a₁)(μ − a₁)/μ .. (μ − aₙ)/μ" — second factor printed a₁ (for a₂).
- PDF 365: "t₁ .. t̄ₙ" and "t̄₁ .. tₙ" in V (each missing one bar); "x₁ .. x̄ₙ" (first x
  unbarred); "nᵣ = cᵣ(1 − pᵣ)/(μ − cᵣ(1 − pᵣ))" (μ for ν).
- PDF 362: "The cases A₁, A₂, .. Aₙ" (for causes).
- PDF 378: "× a" at the end of Donkin's second term (for × x).
- PDF 379: "on replacing n by its value (p − a)/(1 − a)" (for x); numerator "m(p − a)" against
  denominator "m(p − la)".
- PDF 381: "the high and, and as some think".
- PDF 387: "fonnd" (turned u), zoomed 800 dpi.
- PDF 389: "φ(D) ε_{nθ}" (subscript for superscript).
- PDF 390: "(p − r + 1" without closing bracket.

## Faint or broken marks (sensible reading kept, no question raised)

- PDF 338: a reader's pencil stroke through the "=" of ∴ z = (s + t)/(...); not transcribed.
- PDF 346: pencil mark under ν′; PDF 344 pencil z (see above).
- PDF 350: speck over the x of "x̄yz̄s̄t̄" read as its bar.
- PDF 351: broken e in "wherein".
- PDF 380: ink blot over the a of "measures".

## Glyph readings settled on the image

- μ and ν throughout Problems III, VI, 7 are Greek (ν with pointed bottom), against Latin v in
  "t = vx₁" (PDF 374) and "φ = v" (PDF 366), per the conventions.
- PDF 365: the denominator of nᵣ is μ (descender visible at 700 dpi), not ν.
- Overbars in the developments (PDF 338-339, 343-345, 350-351, 355) read at 540-700 dpi; each
  coefficient checked against the logical value of the function where the bar was faint.
- PDF 359: a₁ (not a broken 2) in the first fraction.

## Renumbered divisions

None. Articles keep their numbers as sections 20.1-20.26; problems are numbered by PreTeXt
(20.1-20.10) with the printed label in the Original comment.

## Conventions to add

- "Prob." inside mathematics: `\text{Prob. }x`.
- Boole's two-dot ellipsis ".." as `\ldots`; "1 . 2 .. r" as `1 \,.\, 2 \ldots r`.
- ε (base of the natural logarithms, PDF 389-390) as `\varepsilon`.
- Problem statements ("PROBLEM I.—") as `problem` blocks holding the statement only.
- A run-in "First Case.—" style head (small capitals) as a titled `paragraphs`.
- A quotation that encloses displays as a `blockquote`.
- Errata recorded in comments, not applied (except the broken w, per conventions).
