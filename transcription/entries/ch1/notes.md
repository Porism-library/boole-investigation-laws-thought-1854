# Notes: ch1, Chapter I. Nature and design of this work

PDF 17-39, printed pages 1-23. Transcribed into `source/entries/ch1.ptx`; `./scan validate`
is clean and every reference has its target.

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md), the conventions file
  and the survey.
- Looked at every page image (PDF 17-39) beside the OCR text, and corrected the prose from
  the images, chiefly: the drop cap ("sm design" → "The design"), ligature words the OCR
  dropped (phænomena, quæsitum, quæsita), "à priori" (OCR "d priori", "@ priori"), joined
  words ("ofa", "Itis", "ina", "asin"), stray quote marks and apostrophes (the f's kern,
  "of’ social", "itself'a"), "J shall", "or we" (= "For we"), "Aind", "Logie", "oie"
  (= "Logic"), "P—" for "?—", "Qndly"/"Ist"/"I1st" for "2ndly"/"1st".
- Italics checked on the page images and zooms; each italic word is `<em>`. Words checked
  roman by zoom: "elements" (PDF 24, line 2).
- Twenty articles as `section`s with empty titles (`ch1-art-1` ... `ch1-art-20`), with
  `<!-- Original: article N. -->` before each. Page comments at every page start.
- Two footnotes (`ch1-fn-1`, `ch1-fn-2`); footnote 1's book title is a `pubtitle`.
- No displays on any page of this chapter (counted: 0 on every page; the file has none).
  No figures, no macros added, `main.ptx` untouched.

## References

- Internal: "(5)" (PDF 23) → `ch1-art-5`; "(I. 4)" (PDF 32) → `ch1-art-4` (printed "(I.4)"
  with no visible space; text written "I. 4" like the others); "(I. 12)" (PDF 33),
  "(I. 15)" (PDF 33), "(I. 16)" (PDF 35) → the articles, `xref text="custom"`.
- Other entries, whole chapters, as `xref` to the chapter id with the printed words:
  "Chap. ii." (PDF 22) → ch2, "Chap. xv." (PDF 26) → ch15, "Chap. xxi." (PDF 36) → ch21,
  "Chap. xxii." (PDF 37) → ch22.

## Kept as printed (confirmed on zooms)

- p. 10 (PDF 26), first line: "and so on, I say that ..." — a comma after "on" (600 dpi).
- p. 14 (PDF 30): "as the observations are indefinitely continued, Lastly, ..." — a comma
  before the capital (600 dpi). Probably a printer's slip for a full stop; kept.

## Faint marks (sensible reading kept, not questions)

- PDF 21: "attention.," — a speck after the full stop; transcribed "attention."
- PDF 23: a speck after "work." at the end of art. 7's first paragraph; left out (comment).
- PDF 18 "in some" (speck between the words); PDF 34 "Hence" (speck over the e);
  PDF 35 "mere" (speck): read as the words.

## Judgments for the reviewer

- The book's title printed above the chapter heading on PDF 17 ("AN INVESTIGATION OF THE
  LAWS OF THOUGHT.") is not transcribed in the chapter; it is recorded in a comment.
- Chapter title kept in the sentence case of the placeholder; the page prints it in capitals.
- Line-end hyphens: "co-|incidences" (PDF 32) is written "coincidences" (the chapter has no
  mid-line instance of the word). Mid-line hyphens kept: "co-ordinate" (PDF 29),
  "re-statement" (PDF 33, 36), "re-act" (PDF 36), "free-agency" (PDF 36).
  "know-|ledge" (PDF 21, 32) → "knowledge", "prefe-|rence" → "preference",
  "pro-|blem" → "problem", following the chapter's unbroken spellings.
- The enumerations "1st.", "2ndly." stay as words inside the paragraphs (art. 8's two
  heads begin paragraphs, as printed).
- "i. e." kept with its space, as printed. The space the page sets before ":", ";", "?"
  is typography and is not kept.
- Inline letters A, B, C, X, n and the limiting values 0 and 1 are set as `<m>`.

## Conventions to add

- Chapter references printed with small-capital roman numerals ("Chap. xv.") are written
  in lower-case roman ("Chap. xv.") as the `xref` text to the chapter id.
- "à priori" with the grave accent (as printed throughout); "a posteriori" has none (PDF 22).

## Renumbered divisions

Articles 1-20 are printed "1." to "20."; PreTeXt numbers them 1.1-1.20
(`ch1-art-1` ... `ch1-art-20`). Other chapters cite them as "(I. 4)", "(I. 12)" and so on.
