# Notes: ch4, Chapter IV (printed pp. 52-65, PDF 68-81)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, block-classes.md), conventions.md, ch2 and
  its notes and the ch1/ch2 reviews for house style.
- Pass 1: manifest in `manifest.md`.
- Pass 2: the prose comes from the OCR text, read against every page image. Every display, the
  formulas in the rules, and every doubtful mark were zoomed (zooms in `zoom/`). The chapter
  runs from the heading on PDF 68 to the end of the text on PDF 81. The signature mark "F" at the
  foot of PDF 81 is left out. There are no footnotes, figures or bibliography.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counts: 15 articles (sections ch4-art-1 ... 15), 3 propositions, 5 principles (four "Rule.—"
  and the General Rule), 2 examples, 31 displays (6 numbered, (1)-(6), ch4-eq-1 ... 6).
  Displays per page match the scan: PDF 71: 2, 72: 4, 73: 1, 74: 2, 75: 1, 76: 4, 77: 5,
  78: 4, 79: 1, 80: 6, 81: 1. PDF 68-70 have none.

## Structure judgments for the reviewer

- **Propositions I-III** (PDF 68, 70, 74) are `proposition` blocks; the discussion after each
  is plain paragraphs, since no "Proof" is printed. Proposition II's heading stands above art. 5,
  whose numeral "5." opens the italic enunciation, so the proposition is the first element of
  section ch4-art-5. Proposition III comes inside art. 9 (unnumbered text follows it up to
  art. 10).
- **"Rule.—"** (PDF 73, 75, 77, 79): each is a `principle` titled "Rule" (ch4-rule-1 ... 4).
  PreTeXt adds a heading and number the original does not print. The Rule of art. 10 opens the
  article ("10. Rule.—").
- **General Rule** (PDF 79): the centred small-capital heading is the `title` of a `principle`
  (ch4-rule-5), in sentence case like the chapter title. Its "1st." and "2ndly." clauses are two
  paragraphs, and the roman ordinals are kept as text.
- **"Ex.—"** (PDF 79, 80): `example` blocks (ch4-ex-1, 2). Each holds the quoted proposition
  and the working that follows, up to the next "Ex." or art. 15.
- **The four centred example lines of art. 8** (PDF 73: "Non-elastic metals," will be
  expressed by z(1 − y); ...) are prose lines that end in a formula, set as a `ul` with
  `marker=""` and not as a display.
- **The symbol lists** (PDF 75: w = wealth. ... r = preventive of pain.; PDF 77: Let x
  represent planets (the subject); y = ...; z = ...;) are displays aligned on "=", with the words
  in `\text`.
- PDF 71: in the first display the third line runs over ("and are not stones;" on its own
  indented line). I kept it as one `mrow`.
- PDF 74: the display whose second line is headed "or," at the left margin is one `md` with two
  aligned rows.
- PDF 75: Senior's definition of wealth is a quoted paragraph of its own, as printed, with no
  citation (none is printed). PDF 78: the line "All men (subject) are (copula) not perfect
  (predicate);" begins a paragraph, as printed. The speck before its opening quotation mark is
  noted in a comment.

## References

- "(III. 16)" (PDF 72) → printed words + `<!-- XREF: ch3, article 16 (ch3-art-16) -->`.
- "vide (6), Chap. II." (PDF 73) → printed words + `<!-- XREF: ch2, equation (6) (ch2-eq-6) -->`.
  Both follow the conventions rule that references into other chapters are not live links.
- "(2)" (PDF 76) and "(4)" (PDF 78) → `xref` to ch4-eq-2 and ch4-eq-4 with custom text.
- Equations (1)-(6) are `number="yes"` and print as 4.1-4.6 (book numbering). The printed
  labels are in the `Original` comments.

## Readings settled on zooms

- PDF 73: "&c." printed with the italic ampersand form ("§c." in the OCR) is written `&amp;c.`.
- PDF 68: "phænomena" with the æ ligature, as printed.
- The letters x, y, z, v, w are all Latin italic. There is no Greek in the chapter.
- Line-end hyphens follow the chapter's own spellings. Hyphens are kept where the word is
  hyphenated mid-line: "co-extensive" (PDF 69), "Non-elastic"/"non-elastic"/"non-metallic"
  (PDF 73-74), "single-worded" (PDF 74), "not-wise" (PDF 79), "self-denial" (PDF 80, mid-line
  in the first Ex. line).
- "i. e." and "e. g." are spaced as printed.
- OCR errors I corrected: "Rore"/"Rure"/"Rutz" (Rule), "Hither" (Either), "itis", "andsoon",
  "Ofthe", "bythe", "Ifwe", "orby", "zf" (if), "¢rue" (true), "aclass", and the garbled
  formulas.

## Looks wrong in the original (kept as printed)

- PDF 73 (p. 57): "Hard substances, except metals," by **x − y**. Since z = metals, the sense
  needs x − z. The 600-dpi zoom shows y, and the errata leaf (PDF 441) has "Page 57, line 11
  from bottom, for y read z." I kept y as printed, with a comment citing the erratum.
- PDF 80: "placed in exalted station," (singular) against "exalted stations" two lines
  earlier. It is printed so, and I kept it without a comment.
- PDF 78: the heavenly bodies are "suns, or planets, or comets", and the next paragraph says
  "fixed stars". That is the author's wording, kept.

## Renumbered divisions

None. The articles are sections with empty titles, numbered 4.1-4.15 in sequence with the
printed 1-15.

## Conventions to add

- Boole's run-in "Rule.—" (italic rule, unnumbered) is a `principle` titled "Rule". A centred
  "GENERAL RULE ..." heading is a `principle` with that heading as title (PDF 73, 79).
- "Ex.—" is an untitled `example` holding the quoted proposition and its working (PDF 79).
- Lines set apart that are prose ending in a formula (not formulas) are a `ul marker=""`
  (PDF 73).

## Unreadable

Nothing.
