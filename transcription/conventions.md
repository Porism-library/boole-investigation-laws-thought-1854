# Transcription conventions: An investigation of the laws of thought

One reading of every glyph for the whole book, so that entries transcribed separately agree.
Started from the survey's glyph census; reviewers add rules and settle open ones here.

The places in the scan these rules were read from are pictured in the catalog: `surveys/boole-investigation-laws-thought-1854-glyphs.png`.

## Glyphs

- **v / ν**: Italic v (the indefinite class symbol, also an event symbol) has a round bottom and a curled left top. Greek ν (chs. XX-XXI, paired with μ) is heavier, with a pointed bottom, a flat left serif and a right arm that bends inward. Write: `v, \nu`. (see PDF 366, 346)
- **= over < / = over >**: Boole's not-greater-than is printed as a small = set above <, and not-less-than as = above >. They are not the modern ≤ ≥ (the bar is below) nor ≦ ≧. Write them by shape as \overset{=}{<} and \overset{=}{>}, and plain < > only where no = is printed above. Write: `\overset{=}{<}, \overset{=}{>}`. (see PDF 325, 342, 368, 311)
- **x̄ (overbar)**: A short bar over a single italic letter stands for 1 minus that letter. Write \bar{x}, with one bar per letter in a product (\bar{x}\bar{y}). Write: `\bar{x}`. (see PDF 163)
- **w / v**: Italic w and v are both logic symbols, often in the same equation. In places the w is printed imperfect, losing its middle stroke so that it looks like v; the errata (PDF 441) name three: p. 119 l. 6, p. 128 l. 8 from bottom, p. 386 l. 13 (PDF 135, 144, 402). Decide w or v from context (the symbols the article introduces and eliminates), apply the errata, and never copy a broken w as v. Write: `w, v`. (see PDF 135, 144, 402, 441)
- **φ**: The function letter is the closed, round phi with an upright stroke through a circle. Write \phi throughout, never \varphi. Write: `\phi`. (see PDF 366)

## Cross-references

- **References to articles and chapters**: Boole cites an article of the same chapter by its number, e.g. "(5)" or "(I. 4)". Make that an `<xref ref="chN-art-M" text="custom">` that keeps the printed label. A reference into another chapter ("Chap. ii.", "Vide Chap. xv.") stays as the printed words followed by `<!-- XREF: chN, Chap. ii. -->` and is never a live `xref`. (see PDF 22, 26, 32)

## Corrected misprints

- An apparent misprint is corrected in the text, with a footnote at the spot (`xml:id="…-corrected-k"`,
  shown as "corrected") that gives what the original prints (the library's transcription policy). This is
  done only where the page is clear, only one correction works, the surrounding text or mathematics forces
  it and nothing else has to change, and only when a second reviewer who is not shown the correction
  arrives at it too.
- Everything else stays as printed, with a comment: unusual or inconsistent notation, old spelling, slips
  of punctuation, and anything that may be an error of the author's mathematics rather than of the printing.
