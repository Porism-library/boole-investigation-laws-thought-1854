# Notes: Errata (PDF 441)

## What was done
- Read the OCR of PDF 441 and the page image, then read every line in zooms (487–1000 dpi;
  `zoom/z1`–`z23`). All mathematics comes from the zooms.
- Wrote `source/entries/errata.ptx`: the title "Errata", a page comment, and the 37
  corrections as one bare `tabular` with three columns (page, line, correction). The
  printed dashes (standing for "Page" and "line") and ditto marks (,, = same page) are kept.
- `./scan validate`: clean, every reference has its target.
- Display count: the page has no displays, and the file has none.

## Judgments for the reviewer
- **Markup as a table** (PDF 441). The printed list lines up in columns, so I set it as a
  `tabular` and kept the dash and ditto placeholders as printed. Another way would be a
  list that writes out each page number; I did not do that because it changes the text.
- **Ditto mark** written `<rq/>` (”), which is the nearest glyph to the printed ,,.
- **p. 322 row**: "bottom line," is printed where the line column would be; the line cell
  is left empty and "bottom line," starts the correction cell.
- **p. 330 row: ν′, not v′** (PDF 441, zoom z16). The glyph has a pointed bottom and a flat left
  serif, and no curl. That matches the convention's Greek ν. It differs from the italic v
  printed in "like v." on the p. 119 line (z17). Chapter XX uses ν.
- **"for" in roman type** in the rows for pp. 262, 270, 274 and 330 (the other rows have
  italic *for*). Kept as printed: plain text, not `<em>`.
- **p. 373, "for 1 read 0^m"**: the 1 is an upright numeral and the m is a raised index (z22).
  Transcribed `1` and `0^m`.
- **p. 364**: `91^{\circ}\, 4187` and `91^{\circ}{\cdot}4187` (the correction adds the
  decimal point).

## Faint marks (kept at their sensible reading, each with a comment in the file)
- p. 128 row, 8 from bottom: the line ends in a damaged mark that looks like a comma. It
  is read as the full stop that ends every other line.
- p. 291 row: a speck above the first *y* is not part of the type. The correction is
  `y + \bar{y}\bar{z}` → `y + \bar{y}z`, read on z11.
- p. 315 row: the closing full stop is faint and sits close against the subscript n.
- A pencil tick in the left margin beside the p. 373 row is a reader's mark and is not
  transcribed.

## OCR errors corrected (not misprints)
The OCR lost most of the bars and primes, and misread several symbols: "rw+.2x" for
`x\bar{w} + \bar{x}w`; "»" for v; "3, s2.. $n" for `\bar{s}_1 s_2 .. s_n`; "0”" for `0^m`;
"¢" for t; "&" for \bar{s}. Every reading was taken from the zooms.

## Looks wrong in the original
Nothing found.

## Cross-references
Each row's page number has an `<!-- XREF: chN, [art. M,] page P (PDF Q), line ... -->`
comment (PDF = printed page + 16). The article is named only where the OCR of the target
page showed its article number (pp. 57, 128–129, 221, 231, 261–262, 297, 309), or
"probably" where the next article starts lower on the same page (pp. 93, 119–120, 274,
308). For pp. 270, 282, 291, 313–315 and 322–391, no article number appears on the page,
so the comment names only the chapter, page and line. A reviewer or the linking script
may want to fill those in from the chapter files.

One OCR quirk: the running head of PDF 237 reads "CHAP. Xv." but the page
(p. 221, "Example of analysis") belongs to ch14 as the page map says.

## Renumbered divisions
None.

## Conventions to add
- Ditto marks in tabular lists: `<rq/>`.
