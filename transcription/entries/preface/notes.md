# Notes: Preface (printed pp. iii–v, PDF 11–13)

## What was done
- Read the three page images. Took the prose from `./scan pagetext 11 13` and checked it sentence by sentence against the images. Zoomed on doubtful places: Cyclopædia (PDF 12), the chapter numerals (PDF 12), "aspect of truth" and "valued or too lightly" (PDF 13), and the place and date (PDF 13).
- Wrote `source/entries/preface.ptx`: the title, five paragraphs, and the place and date. There are page comments for iii (PDF 11), iv (PDF 12) and v (PDF 13).
- Pass 3: `./scan validate` is clean, and every reference has its target.

## OCR errors corrected (the page is right)
- PDF 11: the drop-cap "T" of "The" was missing in the OCR. Stray quotation glyphs ("*‘‘") were removed.
- PDF 12: "Ona" → "On a"; "xIv., and x1x." → "xiv., and xix."; "Cyclopedia" → "Cyclopædia" (the page prints æ).
- PDF 13: "or. too" → "or too" (the page shows a speck, not a full stop).

## Faint marks (kept at the sensible reading)
- PDF 13, line 5: a mark like an apostrophe after "of" in "aspect of truth". Treated as a speck and not transcribed; there is a comment in the source.
- PDF 13, line 10: a speck after "or". Not transcribed; there is a comment in the source.

## Judgments for the reviewer
- PDF 11–12: book titles printed in quotation marks are set as `<q><pubtitle>…</pubtitle></q>`, with the comma or full stop inside the quotation marks as printed. ch18 does the same. Note that this adds the italics of `pubtitle` to the printed quotation marks.
- PDF 12: "Chapters x., xiv., and xix." are printed words, each followed by `<!-- XREF: chN, Chap. … -->` (ch10, ch14, ch19). conventions.md says chapter references are not live xrefs, and that rule was followed rather than job rule 4. The numerals are printed in small capitals and written in lower case.
- PDF 12: "the concluding chapter" (ch22) has no link and no XREF comment. It is a description, not a printed label.
- PDF 13: place and date are two plain `<p>`. The small capitals of "Grenville-place, Cork" are not kept (typography); the italics of "*Nov.* 30*th*" are kept with `em`. The layout (the second line indented) is lost.
- The heading prints "PREFACE." The title is "Preface", without the period (pitfalls).

## Looks wrong in the original
- Nothing.

## Renumbered divisions
- None.

## Conventions to add
- Book titles printed in quotation marks: `<q><pubtitle>Title</pubtitle>,</q>`, with the punctuation placed as printed (ch18 already does this). Worth fixing for the whole book.

## Counts
- PDF 11: 0 displays. PDF 12: 0. PDF 13: 0. The file has 0 displays, 0 footnotes, 0 figures.
