# Notes: Chapter IX, On certain methods of abbreviation

Entry `ch9`, printed pages 130-149, PDF 146-165. File: `source/entries/ch9.ptx`.

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md, block-classes.md,
  numbering.md), `transcription/conventions.md`, `survey.yml` and the errata leaf (PDF 441).
  The errata list nothing for pp. 130-149.
- Pass 1: looked at every page image (PDF 146-165) and wrote `manifest.md`.
- Pass 2: prose from `./scan pagetext`, checked line by line against the page images. All
  mathematics read from zooms at 300-1000 dpi (in `zoom/`), especially the overbars of Ex. 5
  (PDF 163-164). Greek read at 600-800 dpi.
- Pass 3: `./scan validate`: clean, and every reference has its target.
- I counted the displays on each page against the file. They agree on every page: 3 on
  PDF 147, 4 on 148, 3 on 149, 1 list over 150-151, 6 more on 151, 10 on 152, 7 on 154,
  5 on 155, 2 on 156, 7 on 157, 5 on 158, 6 on 159, 4 on 160, 6 on 161, 9 on 163, 7 on 164.

## Structure (judgments for the reviewer)

- Articles 1-11 are `section`s with an empty `<title/>` (scans.md), ids `ch9-art-N`. Section
  numbers 9.1-9.11 are the printed article numbers, so no division is renumbered.
- "Proposition I./II./III." (centred headings above articles 2, 3, 4) are `proposition`s
  inside the article's section. PreTeXt prints them as 9.1-9.3; the printed Roman numerals
  are in `Original` comments. The arguments after them have no printed "Proof", so they are
  plain paragraphs.
- "Ex. 1." to "Ex. 5." are `example`s (PreTeXt numbers 9.4, 9.5, 9.8, 9.9, 9.10). Each
  example's end is a judgment. Ex. 1 runs to the end of article 6, including Boole's
  comment on Aristotle (PDF 153). Ex. 2 runs to "independent relation (7)" (PDF 156). Ex. 4
  runs to the three reduced equations (PDF 161). Ex. 5 runs to the "2nd." conclusion
  (PDF 165). The paragraph "In none of the above examples…" (PDF 162) and the last sentence,
  "I have not attempted to verify these conclusions" (PDF 165), stand outside the examples.
- "General Problem." (PDF 156) is a `problem` with title "General Problem" and only a
  `statement` (its italic "Given…"/"Required…" lines, set in `em`, since example-class
  blocks are not italicised). The solution that follows is plain paragraphs, because no
  "Solution" is printed.
- Article 9's italic heading statement is a paragraph in `em`. "Rule.—" is kept as words
  of the paragraph: PreTeXt has no Rule block, and `principle` or `algorithm` would print a
  heading the original doesn't have. "Note.—" is a `note` block (PreTeXt prints
  "Note 9.7").
- "Premises." (PDF 150, a centred small-capital heading inside Ex. 1) is a plain paragraph
  with a comment. The premisses are an `ol` with `marker="1."`.
- The lists of symbol meanings ("v = virtue." etc., PDF 150-151, 154, 160) are aligned
  `md`s with `\text{}`. "where", "Or,", "with", "or," and "Assume", printed at the left of a
  display line, are words before the display (PDF 159, 161, 160).
- The "1st. … 2nd. … 3rd and 4th." coefficient lines (PDF 155), the interpretations
  (PDF 156, 165) and the data of Ex. 5 (PDF 162) are paragraphs with their printed labels.
- Ex. 2 (3) (PDF 154): one label centred against two lines. It is written as one `mrow`
  holding `\begin{gathered}…\end{gathered}\tag{3}`.
- Greek is `<foreign xml:lang="grc">`, not in `em` (Greek type of the period is cursive by
  design): πάθος, δύναμις, ἕξις, τὸ μέσον ... πρὸς ἡμᾶς (PDF 150); αἰώνια δίκαια and the
  footnote τὴν ὑπὲρ ἡμᾶς ἀρετὴν ἡρωϊκήν τινα καὶ θείαν (PDF 153).

## Cross-references

- Inside the entry: Prop. 1/2/3, Prop. I./II., "Propositions 1 and 2" → `ch9-prop-N`;
  "(IX. 9)" (PDF 161) → `ch9-art-9`; "Example 2" (PDF 158) → `ch9-ex-2`; every equation
  reference → its `mrow`, with `text="custom"`.
- To other entries (comments, per conventions): "(VI. 5)" PDF 147 → ch6, article 5;
  "(VIII. 1)" PDF 153 → ch8, article 1; "Chap. vii." PDF 154 → ch7; "(5), Chap. viii."
  PDF 163 → ch8. **Not settled**: whether this (5) is article 5 or an equation (5) of
  Chap. VIII. The comment says so, and a reviewer of ch8 should point it.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 149 (p. 133), Prop. III: "iu which" and "makiny" (for "in", "making").
- PDF 150 (p. 134): "much more reason have to we to say".
- PDF 151 (p. 135), Ex. 1 equation (1): the brace opened after `v` is never closed (it is
  closed in the same expression on PDF 152).
- PDF 152 (p. 136), last line: "f which the interpretation is" (the "o" of "of" is missing,
  leaving a gap).
- PDF 158 (p. 142), first line: "the development of y" (the argument calls for V), and
  "in the development φ(x, y) are 0" with no "of".
- PDF 163 (p. 147): in "z(1 - vyw̄ - vȳw) + wz̄ + zw̄", the first z has no bar, though x = 0
  in the term x̄z̄ of (4) gives z̄. Checked at 1000 dpi: the speck above is over the "1", not
  over the z.

## Marks kept at their sensible reading (no question for a person)

- PDF 164 (p. 148): the last letter of the second line of the development of x, and of
  (6), is printed as a barred v. It is the imperfect w that conventions.md describes (v has
  been eliminated, and every other term has w), so it is written `\bar{w}`, with a comment.
  This place is **not in the errata**. A reviewer may wish to add it to the conventions'
  list of imperfect w's.
- PDF 156 (p. 140): a blot after "wealth" in "what is not wealth and not limited in
  supply". No sign can be read in it; transcribed without punctuation, with a comment.
- PDF 165 (p. 149): a reader has struck through the italic A in "the property A is
  present" in pencil and written B in the margin. The print has A, and A is transcribed. A
  comment records the pencil mark.

## Hyphenation

"co-/efficients" (PDF 156) is joined as "coefficients", the entry's own spelling. Other
line-end hyphens are joined, except "soft-bodied", "earth-worm" and "ring-structure", which
the entry prints hyphenated mid-line.

## Renumbered divisions

None. Articles keep their numbers as sections 9.1-9.11. Blocks take PreTeXt's numbers, as
the book rule says: Proposition I-III → 9.1-9.3, Ex. 1-5 → Example 9.4, 9.5, 9.8, 9.9, 9.10.

## Conventions to add

- Equations in chapters whose numbering restarts (per example or proposition) are
  hand-labelled with `\tag{N}` on the `mrow`, and cited by `xref text="custom"`. Ids are
  `chN-<block>-eq-M` (e.g. `ch9-ex1-eq-4`).
- Articles are `section`s with `<title/>`, ids `chN-art-M`. Propositions are `proposition`
  blocks inside the article that follows the heading. "Ex. N." is an `example`. "Note." is
  a `note`. "Rule." stays as words of the paragraph.
- Greek words and quotations in text and footnotes: `<foreign xml:lang="grc">`, not `em`.
- Symbol-meaning lists ("v = virtue."): an aligned `md` with `\text{…}`.

## Not done here

No HTML or PDF build (left to the worker and reviewer), as the job specifies.
