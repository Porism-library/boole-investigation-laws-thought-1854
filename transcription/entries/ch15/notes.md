# Notes: Chapter XV (ch15), printed pp. 226-242, PDF 242-258

## What was done
- Pass 1: read every page image (PDF 242-258) beside the OCR; manifest in `manifest.md`. The chapter
  starts at the head of PDF 242 and ends on PDF 258 (lower half blank); ch16 starts on PDF 259.
- Pass 2: wrote `source/entries/ch15.ptx`. Prose from the OCR checked against the images; all
  mathematics read from zooms (300 dpi; 600 dpi where a prime was in doubt). Page comments at each
  printed page. No macros added, no figures.
- Pass 3: `./scan validate` is clean; every reference has its target.

## Structure
- Articles 1-11 are `section`s with empty titles, `ch15-art-1` ... `ch15-art-11`.
- "Proposition I." (PDF 248) is a `proposition` with title `I` (standing rule for Roman-numbered
  blocks); its statement is the italic line "To deduce the general rules of Syllogism." The rest of
  art. 6-7 is plain paragraphs (no "Proof" printed).
- Small-capital run-in heads "Condition of Inference.—", "Rule of Inference.—" (PDF 250), "First
  Condition of Inference.—", "Rule of Inference.—" (PDF 251), "Second Condition of Inference.—",
  "Rule of Inference.—" (PDF 252) are `paragraphs` with those titles. The em dash after each head is
  dropped (PreTeXt supplies its own punctuation). On PDF 250 the text after the head is roman; on
  PDF 251-252 it is italic, kept as `<em>`.

## Displays and labels
- The labels repeat: (1) labels the table of eight forms (PDF 244) and again the first premiss
  `vx = v'y` (PDF 248). So every labelled display is hand-tagged (`\tag{1}`, `\tag{2}`, `\tag{3}`,
  `\tag{4}`, `\tag{5}`, `\tag{I.}` ... `\tag{VI.}`) and nothing is numbered by PreTeXt.
- The validator refused `mrow`s inside an `md` that carries an `xml:id`, so each id sits on the tagged
  `mrow` (`ch15-eq-1` on row 5 of the table, where the printed (1) stands; `ch15-eq-I` etc. on the last
  row of each display). References are `xref text="custom"` to these.
- References resolved within the entry: "(1)" in art. 5 and art. 6 ("tabulated in (1)", "given in
  (1)") → the table `ch15-eq-1`; every later "(1)", "(2)" (art. 6, 7, 8, 9) → the premisses
  `ch15-eq-premiss-1`, `-2`, which is what the sense requires. Reviewer: check "the system (1), (2)"
  on PDF 254 (art. 9) is meant as the premiss pair, not the table — I read it so.
- "see the next article" (PDF 243) → `xref` to `ch15-art-3`, custom text.
- Display counts per page agree with the page (centred lines of words — "All X's are Y's", the
  syllogism examples, the hypothetical syllogisms, "y = vx, representing, ..." — are `md` with
  `\text`). Exceptions, by judgment: the table of the four categorical forms (PDF 243) and the
  "1st./2nd./3rd." table on PDF 246 are `tabular`s; in the latter the three formulas
  (`y(1-x)=0`, `1-y = 0/0 x + (1-x)`, `x = y + 0/0 (1-y)`) are `<m>` in table cells, because each is
  set beside a wrapped paragraph of interpretation, which an `md` cannot hold.
- Long displays (I.), (II.), (IV.), (V.), (VI.) are broken into rows where the page breaks them.
  `[`/`]` written `\bigl[`/`\bigr]`.

## Cross-references to other entries (XREF comments)
- "(VIII. 7)" PDF 247 → `<!-- XREF: ch8, art. 7 -->`
- "(III. 15)" PDF 256 → `<!-- XREF: ch3, art. 15 -->`
- "Chap. ii.", "Chap. iii.", "Chap. viii." PDF 254 → printed words + XREF comments, per
  conventions.md (never live xrefs). The OCR read "Chap. vit."; the page has "viii" (zoomed).

## Looks wrong in the original (kept as printed)
- PDF 247: `y = vz;` has no prime on the v, though the next line by substitution is `x = vv'z`
  (600-dpi zoom: no prime). Kept, with a comment.
- PDF 251: "Hence we deduce the following law of inference in the case of like middle terms" — the
  case being treated is that of unlike middle terms (300-dpi zoom: "like"). Kept, with a comment.

## Judgments for the reviewer
- Ditto marks in the table on PDF 243 are printed as ",,"; kept as ",," (centred in the column).
- The heading "TYPE." over the last column of that table is kept as a first row.
- "dictum of Aristotle :" (PDF 242): the space before the colon is typography, dropped.
- Book titles as `pubtitle` though roman on the page: Formal Logic (PDF 243), Outlines of the Laws of
  Thought (fn, PDF 243), System of Logic (PDF 255), Elements of Logic (fn, PDF 255), Logik (fn, PDF
  255, kept inside its quotation marks with the full stop inside, as printed), Nouveaux Essais sur
  l'entendement humain and Theodicée (fn, PDF 256). "Introduction to Kant's" is left as plain text.
- Small-capital roman numerals "Chap. ii.", "Liv. iv." are written in lower case.
- Hyphenated line ends were joined (comparison, considerations, individually, ...); "class-in-/
  terpretations" (PDF 253) kept as "class-interpretations"; "time-honoured", "co-extensive",
  "pre-eminence", "self-evident" are hyphenated mid-line. "not- Y's" with a space after the hyphen
  is written "not-Y's".
- Apostrophes are typed U+0027 (PreTeXt warns on U+2019).
- The hypothetical syllogisms on PDF 257 are aligned on a common left edge; the page indents the
  "But"/"Therefore" lines under the first line's middle. Typographic.
- v/w: every v and w in (I.)-(VI.) read on 300-dpi zooms; no imperfect w found in this chapter.

## Renumbered divisions
None (articles keep their numbers as sections 15.1-15.11).

## Conventions to add
- Hand-labelled multi-row displays: the `xml:id` goes on the tagged `mrow`, not on the `md`.
- Centred lines of words that the text treats as displayed propositions ("All X's are Z's.") are
  `md` with `\text{}`, letters in math.
- Small-capital run-in heads ("Condition of Inference.—") are `paragraphs` with that title.
