# Manifest: ch12, Chapter XII

Printed pages 177-184, PDF pages 193-200. The chapter begins at the head of PDF 193 and ends at the
foot of PDF 200 (footnote); Chapter XIII begins on PDF 201. No byline.

## Front matter

Heading: "CHAPTER XII." and title "OF THE METHODS AND PROCESSES TO BE ADOPTED IN THE TREATMENT OF
SECONDARY PROPOSITIONS." (small capitals; transcribed in the survey's sentence case, already in the
placeholder).

## Divisions

Numbered articles 1-7, untitled, as in ch10: `section` with `<title/>`.

| printed | id | PDF |
|---|---|---|
| 1. | ch12-art-1 | 193 |
| 2. | ch12-art-2 | 193 |
| 3. | ch12-art-3 | 194 |
| 4. | ch12-art-4 | 195 |
| 5. | ch12-art-5 | 196 |
| 6. | ch12-art-6 | 197 |
| 7. | ch12-art-7 | 200 |

## Numbered and unnumbered items

| original | class | id | PDF |
|---|---|---|---|
| Rule.— (art. 3, several italic paragraphs) | `paragraphs` titled Rule | ch12-rule | 194-195 |
| Ex. 1.— (art. 4) | `example` (PreTeXt number 12.1) | ch12-ex-1 | 195-196 |
| Ex. 2.— (art. 6) | `example` (PreTeXt number 12.2) | ch12-ex-2 | 197-200 |
| (1), (2) of Ex. 1 | display, `\tag` | ch12-ex1-eq-1, -2 | 195 |
| (3) of Ex. 1 (art. 5) | display, `\tag` | ch12-ex1-eq-3 | 196 |
| (1)-(6) of Ex. 2 | one display, 6 rows, `\tag` | ch12-ex2-eq-1 ... -6 | 199 |
| (7)-(11) of Ex. 2 | displays, `\tag` | ch12-ex2-eq-7 ... -11 | 199 |
| footnote * (Locke) | `fn` | ch12-fn-1 | 200 |

Equation numbers restart in each example, so all are hand-tagged (as ch10 does).

Displays per page: 193: 0; 194: 0; 195: 5; 196: 4; 197: 2; 198: 0; 199: 6; 200: 3.

## Macros

None needed.

## Bibliography

None. Footnote cites Locke's Essay (outside the book). Prose cites Cicero, De Fato, and Plato's
Republic (`pubtitle`).

## Figures and tables

None.

## Render risks

None (æ and â in the Latin quotation are ordinary Unicode).

## Unreadable

Nothing.

## Looks wrong in the original

- PDF 194, Rule 2ndly: "coffiecients" (confirmed on zoom; "coefficients" in 1stly just above).

## Judgments

- Rule (PDF 194-195): no PreTeXt block for a rule; a `paragraphs` titled "Rule" gives the run-in
  "Rule." heading. Italic text as `em`, the roman references outside the `em`.
- Ex. 1 runs on into art. 5 (same equations, (3) continues the numbering). The `example` block holds
  art. 4 only; art. 5 is plain text in its own section.
- Ex. 2's example block ends with "We thus reach by a different route the same conclusion." The
  following general remark stays outside.
- Lists of premises (1st.-6th.) and of symbols (y, z, ...) are paragraphs / an unmarked list;
  the centred italic interpretations on PDF 200 are an unmarked list of `em` items.
