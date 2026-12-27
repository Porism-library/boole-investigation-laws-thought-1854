# Notes: Chapter III (ch3), printed pp. 39-51, PDF 55-67

## What was done

- Pass 1: read all 13 page images with the OCR beside them; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch3.ptx`. Prose from the OCR, checked line by line against
  the page images, with every italic word taken from the image. Mathematics read from
  the page images and from zooms (`zoom/p63d1`, `p63d2`, `p65d`, `p66fn`, `p66fn2`). The
  Greek footnote was read from 600-dpi zooms (`zoom/greekL`, `greekR`).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added, no figures.

## Structure

- Articles 1-16 are `section`s with empty titles, `ch3-art-1` ... `ch3-art-16`.
- Propositions I and II (PDF 58, 63) are headed by a centred "Proposition I./II.", and
  the article number (4., 13.) opens the italic enunciation. Each is a `proposition`
  inside its article's section. Propositions III and IV (PDF 64, 65) have no article
  number and sit inside articles 14 and 15. No "Proof" is printed, so the arguments after
  them are plain paragraphs, as in ch2.
- PreTeXt numbers the propositions 3.1-3.4. The printed Roman numerals are in the
  `Original` comments.

## Displays and equation numbers

- Per page: PDF 63 has 2 displays (one labelled (1), one unlabelled). PDF 65 has 2 (one
  unlabelled, one labelled (1)). PDF 66 has 1, two lines labelled (2), (3), in a footnote.
  The file has the 4 displays in the body as `md`.
- The printed numbering restarts: (1) on PDF 63 and (1) again on PDF 65. As ch2 does, the
  numbered displays have `number="yes"` (`ch3-eq-1`, `ch3-eq-2`, so PreTeXt shows 3.1 and
  3.2). References keep the printed "(1)" as `xref text="custom"` to whichever (1) they
  mean: PDF 63 "the law (1)" points to `ch3-eq-1`; PDF 65, 66 and 67 "equation (1)" point to
  `ch3-eq-2`.
- **Forced deviation, PDF 66:** the footnote's display of two lines, (2) and (3), cannot
  be an `md`, because the schema allows no `md` inside `fn` (validation refused it). The
  two lines are set inline as `<m>` with the labels "(2)", "(3)" as text, and a comment
  says so. The footnote's reference "the forms (2), (3)" is plain text with a comment,
  because there is no element there that could hold an id. A reviewer may want a book-wide
  rule for displays in footnotes.
- Also in that footnote: it has two paragraphs ("In saying that ..."). A `fn` holds no
  `p`, so they are run together, with a comment marking the break.

## Cross-references

- "(II. 9)", "(II. 15)", "(II. 13)", "(II. 6)" (PDF 62, 65) are live `xref`s with the
  printed label to `ch2-art-9`, `ch2-art-15`, `ch2-art-13`, `ch2-art-6`. That follows the
  conventions' "(I. 4)" pattern, and all four targets are in ch2's file.
- "(1) Chap. ii.", "((2) Chap. ii.)", "(3) Chap. ii." (PDF 61) are left as printed, each
  followed by `<!-- XREF: ch2, (1) -->` etc. This follows the conventions' rule for
  "Chap. ii." references. The targets are ch2's equations (1), (2), (3): `ch2-eq-1`,
  `-2`, `-3`.
- "(Prop. iii.)" (PDF 65) is an `xref` with custom text to `ch3-prop-3`. The parentheses
  are outside the link.
- "the preceding chapter" (PDF 60) and "a future chapter of this work" (PDF 64) are left
  as plain words, since neither names a particular entry.

## Judgments for the reviewer

- PDF 65 footnote, Greek: read as Τὸ γὰρ αὐτὸ ἅμα ὑπάρχειν τε καὶ μὴ ὑπάρχειν ἀδύνατον
  τῷ αὐτῷ καὶ κατὰ τὸ αὐτό... Αὕτη δὴ πασῶν ἐστὶ βεβαιοτάτη τῶν ἀρχῶν... Διὸ πάντες οἱ
  ἀποδεικνύντες εἰς ταύτην ἀνάγουσιν ἐσχάτην δόξαν· φύσει γὰρ ἀρχὴ καὶ τῶν ἄλλων
  ἀξιωμάτων αὕτη πάντων. At 600 dpi the breathing on the υ of Αὕτη and of the last αὕτη
  is a small worn mark that could be rough or smooth. It is read as rough (αὕτη), which is
  the demonstrative the sense needs. "ἀποδεικ-νύντες" is joined across the line end. The
  source is "*Metaphysica*, iii." in small capitals, then "3.", set as `pubtitle` outside
  the `foreign`.
- PDF 65: the quotation's "thing. . . This" and "principles. . . Wherefore" print a
  spaced group of three points, set as `<ellipsis/>`. The Greek's "αὐτό. . ." and "ἀρχῶν. . ."
  are set the same way.
- PDF 61: "Chap. ii." prints the numeral in small capitals. It is transcribed as lowercase
  "ii.", the form the conventions use.
- PDF 63: in the enunciation of Proposition II, "0" and "1" are roman in the italic text.
  They are written as `<m>0</m>`, `<m>1</m>`.
- PDF 60 "conception of “*men*,”": the word men is italic inside the quotation marks, and
  is kept as `<q><em>men</em>,</q>`.
- Faint marks that do not change the sense (not raised as questions): a speck before
  "4." (PDF 58), and a stray mark after "white." (PDF 60, "which are white.’"). Both are
  ignored as specks.
- Hyphenation: "co-extensive" (PDF 58) is hyphenated mid-line and is kept. Every
  hyphen at a line end is joined ("phæno-menal", "de-finite", "fa-culties", ...).
  "referrible" (PDF 59) is as printed.

## OCR errors corrected (the page prints the right word)

"Logie" → Logic; "eperele-tions" → speculations; "ofa", "of'a" → of a; "term,Nothing" →
term Nothing; "not'only" → not only; "ts a conse-quence" → is a consequence; "zt is
impossible" → it is; "d posteriori" → à posteriori; "Chap. 1."/"Chap. 11." → Chap. ii.

## Looks wrong in the original

Nothing confirmed. "the equation (1) thus express" (PDF 65) is as printed (subjunctive
or a misprint for "expresses"). It is kept, with no comment.

## Renumbered divisions

None. The articles keep their numbers, as `section`s with empty titles.

## Conventions to add

- Displays inside footnotes: PreTeXt allows no `md` in `fn`. This chapter sets such a
  display inline, with its printed labels as text (PDF 66). The book needs one rule
  for it.
- Spaced points ". . ." in quotations are written `<ellipsis/>`.
