# Notes: Dedication (PDF 7)

## What was done
- I read the OCR text of PDF 7 (and PDF 9, the second scan of the same leaf) and checked it
  against the page image. I zoomed into the name line to check its punctuation.
- I put the six printed lines in `source/entries/dedication.ptx`, one `p` to each line, with a
  page comment. There is no mathematics, there are no figures, and I added no macros.
- `./scan validate`: clean, and every reference has its target.

## Judgments for the reviewer
- **Title** (PDF 7): the page prints no heading. I kept the placeholder's title "Dedication",
  which comes from the survey, and added a comment saying so.
- **Case** (PDF 7): every line is printed in capitals, centred and letter-spaced. I treated this
  as display typography and wrote the words in ordinary case ("To John Ryall, LL.D., ...").
  Change it back to capitals if the book prefers that.
- **Line structure** (PDF 7): each printed line is its own paragraph, because PreTeXt has no
  line break inside a `p`. The text is one sentence.
- **"LL. D."** (PDF 7): it is letter-spaced like the rest of the line, so the space after "LL."
  looks like spacing and nothing more. I wrote "LL.D.," as the title page (PDF 5) prints it.
- **Page comment**: the leaf has no printed number and the page map does not number it, so the
  comment says `page [unnumbered] (PDF 7)`.

## Faint marks
- PDF 7: there are specks to the right of the name line and in the margins. They are not text,
  and I ignored them.

## What looks wrong in the original
Nothing.

## Conventions to add
- Display capitals (dedication, and possibly title-like front matter) are written in ordinary case.

## Renumbered divisions
None.
