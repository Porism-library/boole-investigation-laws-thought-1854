# Notes: ch12, Chapter XII (printed pp. 177-184, PDF 193-200)

## What was done

- Pass 1: read all eight page images with the OCR text; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch12.ptx`. Prose from the OCR, checked line by line against the
  page images; mathematics from the images, with zooms of the displays on PDF 197 and 199, the
  Latin quotation on PDF 196, the opening of Ex. 1 on PDF 195, and the Rule on PDF 194.
  Style follows ch10 (articles as `section` with `<title/>`, hand `\tag`s for equation numbers that
  restart, references to other chapters as printed words plus an `XREF` comment after the parenthesis).
- Pass 3: `./scan validate` is clean, and every reference has its target. No macros added, no figures.

## Counts

7 articles; 2 `example`s; 1 `paragraphs` (Rule); 20 displays (PDF 195: 5, 196: 4, 197: 2, 199: 6,
200: 3; the system (1)-(6) on PDF 199 is one `md` of six rows); 14 tagged rows: Ex. 1 (1)-(3),
Ex. 2 (1)-(11); 1 footnote.

## Looks wrong in the original (kept as printed)

- PDF 194, Rule, "2ndly": "coffiecients" (checked on a zoom; "coefficients" is spelled correctly in "1st." just above).

## Judgments for the reviewer

- PDF 194-195, the Rule: PreTeXt has no rule block. I used a `paragraphs` titled "Rule", which prints
  the run-in "Rule." heading. The italic text is `em`, and the references, printed in roman, are kept
  outside the `em`. The final italic paragraph ("If it only be desired ...") is part of the Rule.
- PDF 195-197, Ex. 1: the `example` holds article 4 only. Article 5 goes on with the same example
  (equation (3) continues its numbering) but sits in its own section as plain text, because a block
  cannot cross two articles. The two examples are numbered 12.1 and 12.2 by PreTeXt, matching "Ex. 1" and "Ex. 2".
- PDF 197-200, Ex. 2: the example block ends with "We thus reach by a different route the same
  conclusion."; the general remark "Though as an exhibition ..." follows outside it.
- PDF 198: the premises "1st." to "6th." are paragraphs that keep their printed ordinals. The
  symbol key (y, z, s, t, w) is an unmarked `ul` inside the paragraph "Let x represent ...".
- PDF 200: the five interpretations, printed centred in italics, one to a line, are an unmarked `ul` of `em` items.
- PDF 195: "(XII. 3)" points to this chapter's article 3; it is an `xref` to `ch12-art-3` that keeps the printed label.
- PDF 196: in the Latin, "Caniculâ" and "causâ" carry circumflexes and "æstuans", "Chaldæos" and
  "cæterosque" are printed with the æ ligature. The pause is printed as four spaced periods after
  "jocularem!", and I kept all four. The quoted line on PDF 195 prints "Canicula" without an accent.
- Faint marks left out, none affecting the sense: a speck before "mari" (PDF 196), a speck after "yx = 0."
  (PDF 195), and stray dots beside the displays on PDF 197 and 199.
- Titles as `pubtitle`: *De Fato* (both times), *Republic*, and Locke's *Essay on the Human
  Understanding* (footnote). "On Trifling Propositions" is printed in quotation marks as a chapter
  heading and is kept as `q`.
- The letters x, y, z, s, t, w and v were read on zooms. No Latin/Greek ambiguity arises, and the w's on
  PDF 199 are clearly w.

## Cross-references left for the linking script

ch11 art. 7 (twice), 11, 13-14; ch5 art. 6; ch6 Prop. II, art. 6, 7, 10; ch7 art. 5, 15;
ch8 art. 7; ch9 art. 9; ch3 art. 15. The footnote cites Locke, which is outside the book.

## Renumbered divisions

None.

## Conventions to add

- A run-in "Rule.—" spanning several italic paragraphs becomes a `paragraphs` titled "Rule", with
  the italic as `em` (proposed).
- A run-in "Ex. N.—" becomes an `example`; where the example runs on into the next article, the block
  stays inside the first article (proposed).
