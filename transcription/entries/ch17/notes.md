# Notes: ch17, Chapter XVII (printed pp. 253-275, PDF 269-291)

## What was done

- Pass 1: read all 23 page images with the OCR text; manifest in `manifest.md`. The chapter
  begins at the top of PDF 269 and ends at the top of PDF 291 (the rest of that page is blank;
  ch18 begins on PDF 292).
- Pass 2: wrote `source/entries/ch17.ptx`. Prose from the OCR, checked against the page images;
  mathematics from the images, with zooms of the displays on PDF 269, 270, 276, 277, 278, 280, 283,
  286, 289, 290, and of the italic passages on PDF 272, 274, 277, 279. Style follows ch10/ch12
  (articles as `section` with `<title/>`, references to other chapters as printed words with an
  `XREF` comment, hand `\tag`s for equation numbers that restart).
- Pass 3: `./scan validate` is clean, and every reference has its target. No macros added, no figures.

## Counts

20 articles; 6 `principle`s; 1 `definition`; 4 `proposition`s; 1 `paragraphs` (General Rule);
1 bare `tabular` (PDF 275); 57 displays (`md`), matching the page counts: PDF 269: 2, 270: 1,
273: 3, 274: 2, 276: 4, 277: 3, 278: 5, 279: 2, 280: 4, 281: 6, 282: 3, 283: 5, 284: 3, 285: 2,
286: 5, 289: 4, 290: 3. Tagged rows: Prop. II (1); art. 12 (1); Prop. IV (1)-(12); General Rule (1)-(3).

## Looks wrong in the original (kept as printed, each checked on a zoom)

- PDF 277: "changing in V_x the symbols x, y, z, &c., into p, q, r, &c." — the sense wants p', q', r'.
- PDF 279: statement of Prop. III, "a logical function of the event whose probabilities are given" ("event", singular).
- PDF 280: of the two equations for E and E', the first has ".." before "+ 1 - W", the second has none.
- PDF 286: "c = Prob. Cw / Prob. c": the denominator's c is lower case, the same glyph as the c on the left (sense: C).
- PDF 286: "Probability of Xy = cp", lower-case y; the next page (PDF 287) says "The expressions XY and WZ".
- PDF 290: "the partial series t_2, t_2 .. t_m": the first subscript is a 2 (sense: t_1).

## Judgments for the reviewer

- Principles I-VI (PDF 269-273) are printed as paragraphs opening with a bare Roman numeral. Per the
  standing rule they are `principle` blocks; PreTeXt prints "Principle 17.n", and since the definition
  and the propositions share the counter, the numbers are Principle I-IV = 17.1-17.4,
  Definition = 17.5, Principle V = 17.6, Principle VI = 17.7, Propositions I-IV = 17.8-17.11.
  The printed numerals are in the `Original` comments, and every reference keeps its printed label
  ("Principle 2nd", "Principle II.", "Principles iv. and v.", "Prop. i.") as `xref text="custom"`.
- PDF 269: Principle I's printed paragraph runs on into its justification ("For the cases which are
  favourable ..."). I put the statement in the block and the justification in a paragraph after it.
  The other principles' arguments are separate paragraphs in print and stay so.
- PDF 271: "Definition.—" (small capitals) is a `definition` block, without a `term`, since the word
  "independent" is not set off in print.
- Propositions II-IV: the centred heading stands above the article number (10, 11, 14), which opens the
  italic statement; each proposition is the first thing in its article's section. Prop. I's heading
  comes after art. 7's first sentence. The discussion after each proposition is plain paragraphs (no
  "Proof" printed). Prop. I's two parts "1st." and "2ndly." are two paragraphs of the statement;
  PreTeXt sets the labels in italics with the rest, where the print has them roman.
- PDF 285-287: "General Rule." (centred, small capitals) is a `paragraphs` titled "General Rule" that runs to
  the end of art. 17; "Case I.—" and "Case II.—" are kept as words opening a paragraph, with the case
  titles in `em` as printed.
- PDF 275: the table of events and probabilities has no number and no caption, so it is a bare `tabular`
  with a header row "Events." / (empty) / "Probabilities." (small capitals in print). The trailing
  commas and full stops in the cells are as printed.
- Multi-line displays with one label (art. 12 (1), Prop. IV (1) and (4)) are one `mrow` holding an
  `aligned` environment with one `\tag`. The row of dots in art. 12 (1) is written as spaced `\cdot`s.
  (4) is printed with a right brace, set as `\left.\begin{aligned}...\end{aligned}\right\}`.
- Displays whose lines run together (PDF 269 the two "= probability that ..." lines; 276 "1st."/"2nd.";
  282 (5)/(6); 283 (9)/(10); 284 the two limits; 286 rule (1)/(2) and the two "Probability of" lines;
  290 the two-line sum) are each one `md`; the line counts per page above count each such group once.
- Dots: Boole's spaced two dots ".." are `\ldotp\ldotp`; the three dots in "m_1 + m_2 . . ." (PDF 270,
  inside the fraction) are `\ldots`; the four dots before φ_n on PDF 289 are written `\ldots`.
- "quæsitum" (PDF 279 italic, PDF 286 roman) and "cæteris paribus" (PDF 289, italic): the roman one
  is clearly æ on a 600-dpi zoom; the italic ligatures could be read as œ, and I kept æ for both,
  as the roman occurrence and the Latin spelling have it.
- Mid-word page breaks ("defini-/tion", "pos-/sible", "frac-/tion", "prin-/ciple", "repre-/sented",
  "sym-/bols") carry the page comment inside the word, which prints nothing.
- Line-end hyphens repaired throughout; no word in the chapter needed a hyphen kept.
- Letters: v does not occur as a symbol; the w's (PDF 279-287) and the u in (12) and rule (3) are clear
  on zooms ("wherein u represents Prob. w"). No Latin/Greek question arises; φ is `\phi`.
- Faint marks left out, none affecting the sense: a speck over "definition" (PDF 269), a stray dot
  after "independent" etc. and in the margins of PDF 270-290, and a mark on the 1 of "nt_1 = 1" (PDF 290).

## Cross-references left for the linking script

ch16 art. 2 (PDF 269); ch5 art. 11 (PDF 275) and Prop. III (PDF 281); ch6 art. 13 (PDF 274) and
art. 12 (PDF 281); ch8 art. 8 (PDF 280); ch7 art. 9 (PDF 280); ch9 Prop. III (PDF 280) and
Props. I, II (PDF 281); ch1 art. 12 (PDF 287). All references inside the chapter (principles,
propositions, equations) are live `xref`s.

## Renumbered divisions

None. (The principles and propositions are blocks numbered by PreTeXt, as above; every reference to
them in this chapter is a live `xref` with the printed label.)

## Conventions to add

- Spaced two dots ".." in mathematics (x, y, z, ..) as `\ldotp\ldotp`; three or more printed dots as `\ldots` (proposed).
- Boole's unlabelled-heading numbered principles ("I.", "II.", ... in ch17) as `principle` blocks (proposed).
- "&c." inside mathematics as `\text{\&c.}`, "Prob." as `\text{Prob.}` (as ch10 already does for "&c.").
