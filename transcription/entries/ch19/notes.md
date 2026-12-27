# Notes: ch19, Chapter XIX, "Of statistical conditions" (PDF 311-335, printed 295-319)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md), `transcription/conventions.md`
  and ch10, ch12, ch14 for the book's house style (articles as untitled `section`s, Propositions
  as `proposition` blocks, "Rule.—" as titled `paragraphs`, restarting equation labels as `\tag`).
- Pass 1: manifest in `manifest.md`.
- Pass 2: prose from `./scan pagetext`, checked line by line against 300-dpi zooms of every
  page. Mathematics read from zooms, at 600 dpi for the barred constituents (PDF 323, 324),
  equations (3)-(5), (8), (9) and every doubtful glyph. Page comments mark each printed page.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page against the scan; every page matches (PDF 330 has none set
  apart, since its fractions run in the text).

## Macros added

- `\newcommand{\twodots}{\mathinner{\ldotp\ldotp}}` in `source/main.ptx`, for Boole's
  two-dot ellipsis ". ." inside formulas (`x_1 x_2 \twodots x_n`, `p_1 + p_2 \twodots + p_n`).

## Conventions to add

- **Two-dot ellipsis.** Boole prints ". ." (two spaced dots), not three, in sequences and
  sums. Written `\twodots` in mathematics. Between two separate `m` elements in prose there
  were no cases left; every one was taken into one formula.
- **`\overset{=}{<}` in XML** must be written `\overset{=}{\lt}` (and `{\gt}`). The
  conventions file shows it with a bare `<`, which is not well-formed XML.
- **Restarting equation labels** (each article starts again at (1)) are hand-labelled with
  `\tag{n}` on the `mrow`, ids `chN-eq-ART-n`, as ch10 and ch12 do.
- **"Principle i." / "Principle ii."** are the 1st and 2nd principles of art. 4. They are
  cited in small-capital lower-case numerals, written "Principle i." as the book writes
  "Prop. iii., Chap. x.", and they are `xref`s to `ch19-principle-1`/`-2`.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 313: in "Thus, n(1-x)(1-y) = n(1-x-y+xy)", the second line "n(1) - n(x) - n(y) + n(xy)."
  has no sign of equality before it.
- PDF 313: "= n(1) - nx - ny + 2nxy)." has a closing parenthesis with no opening partner.
- PDF 314: "the least of the two values n(x) and (y)." The second value lacks its n.
- PDF 317: of the four sums, the third is printed "n(y) + n(1-y) = n(1) + n(y) - n(x)". The
  sum meant is n(y) + n(1-x) (read at 600 dpi).
- PDF 319: "nor are there are any constituents" ("are" twice).
- PDF 325: the third aggregate term is printed "sq(1-t)" with a clear italic q (600 dpi). The
  condition derived from it, n(s) + n(y) + n(1-t) - 2n(1), answers to sy(1-t).
- PDF 328: equation (5) prints "(x_r + x̄₁ . . + x̄ₙ)" with a plus sign that (3) and (4) lack.
- PDF 330: "the constituents x₁x₂ . . xₙ and and x̄₁x̄₂ . . x̄ₙ" ("and" twice).
- PDF 330: "s₁ = 1, . . sᵢ = 1, sᵢ₊₁ = 0, sₙ = 0" has no ". ." before sₙ = 0. Kept as printed,
  with no comment in the source.
- PDF 331: the second line of (9) is "= 1 - s̄₁ s₂ . . sₙ = λ", with a bar over s₁ only (600 dpi).
  The denominator of (8) bars every s.
- PDF 334: "d²V/dλ² = p₁p₂(1 - p₃λ)(1 - pₙλ) + &c." has no ". ." between the factors. Kept as printed.
- PDF 335: "the introductory chapter (I. 16)" with no full stop after the parenthesis.
- PDF 322: "a combination which, as shown in various examples of the Logic we are permitted to
  make, than we otherwise should obtain." The sentence is garbled as printed, and it is kept.

## Faint marks, kept at their sensible reading

- PDF 332: the subscript in "s₂ = p₂λ" is faint and looks a little like a 3. Read as 2 (comment in source).
- PDF 335: the 1 in "p₂(1 - λ)" in the last display is blotted. Read as 1 (comment in source).
- PDF 324: specks over s in "st x̄ y" (second row of z) and after "y" in the same term. Not marks.

## Judgments for the reviewer

- **Problem blocks.** The "Problem.—" of art. 4 (PDF 314) and art. 14 (PDF 327) are `problem`
  blocks whose statement is the problem's text. In art. 14 the statement is taken as the four
  paragraphs ending "... or φ." (PDF 327). Art. 11 (PDF 322-323) prints an unheaded statement
  ("Given the probabilities ... required ...") followed by "Solution.—". It is a `problem` with
  `statement` and `solution`, and the solution holds only the paragraph that "Solution.—" opens.
  The following paragraphs ("In the application of these principles ...") stay in the article.
  PreTeXt prints the headings "Problem 19.x" and "Solution", where the scan prints no number.
- **Italic results without a heading** (PDF 313 "And generally any such statistical relations
  ..."; PDF 321 "In like manner ..." and "A system of minor limits ..."; PDF 329 "Wherefore
  ..."; PDF 330 "The coefficient of the constituent ..." and "Hence the coefficient ...") are
  kept as italic paragraphs (`em`), following ch10. They are not blocks. On PDF 329 the italic stops
  after "of w," and "may be represented by" is roman, as printed.
- **Rules.** The "Rule.—" of art. 6 (PDF 317) and art. 10 (PDF 322) are titled `paragraphs`, as
  in ch12. The rule text is in `em`, and its displays are roman.
- **The two principles** of art. 4 ("1st. ...", "2nd. ...") are paragraphs with ids, so that
  "Principle i./ii." can link to them.
- **Footnote 1** (PDF 315): its mark is printed at the end of the display "Minor limit of n(xy)
  = n(x) + n(y) - n(1).*". PreTeXt allows no footnote inside a display, so the `fn` follows the
  display in the same paragraph. The three lines of De Morgan's syllogism, set on lines of their
  own in the footnote, run on as sentences, because a footnote holds no lines or lists.
- **Display layout.** On PDF 317, the six major limits printed in two columns are one `md` of
  three rows with two aligned columns. On PDF 332, the four lines "Minor limit, ... / Or, ... /
  Or, ... / Whence ..." are one `md` of four rows. The display containing the brace of 1/0
  terms (PDF 324) uses `\left\{\begin{aligned}...\end{aligned}\right.` inside an `mrow`; please
  check that it renders.
- **Cross-references.** I wrote "Ex. 7" and "Ex. 7, Case iii." in ch18 as XREF comments. I made
  "the last chapter" (art. 11) an xref to ch18 and "the next chapter" (art. 12) an xref to ch20.
  "Prop. 2, Chap. x." is `<!-- XREF: ch10, Proposition II -->`, "Prop. i. Chap. ix." is
  `<!-- XREF: ch9, Proposition I -->`, and "(I. 16)" is `<!-- XREF: ch1, article 16 -->`. "Prop. 2",
  "Prop. 3", "Prop. I." within the chapter are xrefs to ch19-prop-2/3/1.
- **Latin/Greek.** λ (PDF 324, 331-335) is unambiguous Greek. Every w in this chapter is the
  italic logic symbol w. There is no ν here.
- **quæsita** is italic on PDF 332 and roman on PDF 327 and 335, as printed.

## Renumbered divisions

None. The articles keep their printed numbers 1-14 as sections.
