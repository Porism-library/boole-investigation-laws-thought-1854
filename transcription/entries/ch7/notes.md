# Notes: ch7, Chapter VII, "On elimination" (pp. 99-113, PDF 115-129)

## What was done

- I read the job, the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md, block-classes.md), conventions.md, the survey and the errata leaf. The errata (PDF 441) list nothing for pp. 99-113.
- I looked at all fifteen page images. Prose comes from `./scan pagetext`, checked against the images, with the line-end hyphens rejoined and the OCR repaired ("cireum-stances", "stiil", "Rure", "Norz", "nay be", "ts limited", "Solutions m", and so on). Every display was read from zooms at 300 dpi.
- Wrote `source/entries/ch7.ptx`: 18 article sections, 1 proposition, 1 principle (the Rule), 3 examples, 1 note, 1 footnote, 9 numbered equations, and a page comment at each printed page.
- `./scan validate`: clean. Every reference has its target.
- I counted the displays on each page against the file, and they agree: PDF 117: 5, 118: 7, 119: 5, 120: 6, 121: 6, 122: 4 and the table, 123: 5, 124: 1, 126: 6, 127: 6, 128: 3. A printed group of lines with "or", "and" or "whence" in the left margin is one `md`, with those words as `intertext`.

## Judgments for the reviewer

1. **Structure.** Each numbered article is a `section` with an empty title, with ids `ch7-art-N` as conventions.md asks.
2. **"Proposition I."** (PDF 117): its statement (the three italic paragraphs of art. 5) is a `proposition` block (ch7-prop-1). PreTeXt numbers it 7.1, and the printed label is in the Original comment. The demonstration runs on through arts. 5-9 as plain paragraphs, since no "Proof" is printed and the argument crosses several divisions.
3. **"EXAMPLES."** (PDF 120): this centred heading stands directly above art. 10. It is kept as the `title` of section ch7-art-10. PreTeXt cannot put a heading over a run of sections without renumbering them. In the original the heading arguably covers arts. 10-17.
4. **Ex. 1, Ex. 2** (PDF 120-121) are `example` blocks inside art. 10. **Ex. 3** (PDF 122) begins art. 12, and its block covers art. 12 only. The example goes on through arts. 13-16, but those are divisions of their own and cannot sit inside the block. PreTeXt prints the examples as "Example 7.x", not "Ex. 1-3".
5. **The Rule** (PDF 119): it is a `principle` whose title is the small-capitals heading "To eliminate any symbol from a proposed equation". Its statement keeps the printed run-in word "Rule.—".
6. **Note.** (art. 18, PDF 129): a `note` block holding both paragraphs of the article.
7. **The list of symbols** (PDF 122): a bare `tabular` with three columns. The ditto marks are typed as ",," exactly as printed.
8. **References.** References to equations are plain `xref`s and print as (7.1) and so on. "(6) Prop. I." (PDF 126) becomes xref eq-6 followed by xref prop-1. "(V. 10)" (PDF 117) becomes `<!-- XREF: ch5, art. 10 -->`, and "Chap. iv." (PDF 121) becomes `<!-- XREF: ch4, Chap. iv. -->`. Both follow conventions.md: never live links.
9. **The multiplication dot** in "(1 − w) . r" and "(1 − w) . (1 − r)" (PDF 128) is printed slightly above the baseline and is written `\cdot`.
10. "i. e." on PDF 129 is printed with a space, and "i.e." on PDF 119 without one. Both are kept as printed.

## What looks wrong in the original (kept as printed)

- PDF 128 (p. 112): the developed equation begins "w (1 − p) = 0/0 wr + …", where the sense (the development of 1 − p) would lead one to expect "1 − p =". I zoomed in, and the page clearly prints *w*. Kept as printed. The errata do not mention it.
- PDF 121 (p. 105): "1 − x = 1 − 0/y = y/y = y + 0/0 (1 − y)". The step 1 − 0/y = y/y is printed so. Kept.

## Faint marks (no effect on the meaning)

- PDF 124: the "=" that begins the second line of the development of *s* has a speck above it. Read as =, with a comment in the source.
- PDF 126: a speck between "+" and the second 0/0 in the complete solution for *s*. Ignored.
- PDF 128: a stray mark after "what is not wealth." Ignored.

## Conventions to add

- A printed group of display lines with a word in the left margin ("or", "and", "whence") is one `md`, with that word as `intertext`.
- Ditto marks in a list are typed as printed (",,").

## Renumbered divisions

None. The articles keep their printed numbers, 1-18, as 7.1-7.18.

## Unreadable

Nothing.
