# Notes: ch21, Chapter XXI (printed pp. 376-398, PDF 392-414)

## What was done

- Pass 1: read the skill, `scans.md`, `pitfalls.md`, `identifiers.md`, the book's
  `conventions.md`, the survey and the reviews of earlier chapters; read every page image
  with the OCR text beside it. Manifest in `manifest.md`.
- Pass 2: `source/entries/ch21.ptx`. Prose from the OCR checked against the page images
  (italics, hyphenation, OCR slips such as "suck" → "such", "memher" → "member", "Ist." → "1st.").
  Every display read from the page image, the dense ones zoomed (300-600 dpi), coordinates from
  `./scan lines`. Structure follows ch17: 14 articles as `section` with `<title/>`, four
  `proposition`s, proofs as plain paragraphs (no "Proof" printed), equations hand-tagged with
  `\tag{n}` because the numbering restarts (arts. 3-4: (1)-(6); art. 7: (1)-(3); Prop. II:
  (1)-(22); Prop. III: (1)-(7); Prop. IV: (1)-(2)). Each tagged `mrow` has an id
  `ch21-eq-<run>-<n>` and each citation of it is an `xref text="custom"`.
- Pass 3: `./scan validate`: clean, every reference has its target. I counted the displays on
  each page against the file, and the counts match.
- No figures, no footnotes, no macros added.

## Cross-references

- Within the chapter: Prop. i. / Prop. iii. → `ch21-prop-1` / `ch21-prop-3`; "Art. 3" → `ch21-art-3`;
  equation numbers → the tagged rows.
- Into other chapters (XREF comments, per conventions): (XVII. 17) twice (PDF 401, 405) →
  `ch17, article 17`; (XVIII. 4) (PDF 398) → `ch18, article 4`; Chap. xix. (PDF 401) →
  `ch19, Chap. xix.`; (XVII. Prop. i.) (PDF 412) → `ch17, Proposition I`. This last one is printed
  inside a display, so its XREF comment comes right after the `md` and not right after the label.

## Errata (PDF 441) that touch this chapter

As ch14 did, I transcribed what is printed and recorded each erratum in a comment where it applies:
- p. 385 l. 6 (PDF 401): "Prob. x_m" (errata: read x_n): kept x_m.
- p. 386 l. 13 (PDF 402): w imperfect, like v, in "into w̄, x̄_1, ...": written `\bar{w}`, as
  the conventions require for a broken w.
- p. 388 l. 16 (PDF 404): "X_1 t_1 t̄_2 .. t_{m-1}" (errata: read t̄_{m-1}): kept unbarred.
- p. 389 l. 7 from bottom (PDF 405): (14) "t_1 .. t_{m-1}" (errata: read t̄_1 .. t̄_{m-1}): kept unbarred.
- p. 391 l. 5 (PDF 407): "namely," (errata: omit): kept.

## What looks wrong in the original (kept as printed)

- PDF 400: "x = E/0" has no subscript 1 (checked at 600 dpi), though (1)-(3) all have x_1.
- PDF 400: "E and E′ being function of" (singular).
- PDF 402: "constitutents" (checked on the image).
- PDF 407: "the system (17) and (18) may be replaced" where (15) and (16) seem meant. There is no
  erratum for it.
- PDF 412: the expression for X_i reads n(n-1)..(n-r+1)/1.2..r {x^r + (1-x)^{n-r}} (the "+"
  checked at 600 dpi), and the two terms of (xX_i) have no factors (1-x). Neither agrees with (4)
  of art. 4.
- PDF 413: "the guilt of the accused member" (person seems meant).
- PDF 396/397: (5) prints two dots "X_7 + X_8 .. + X_12" and (6) prints three
  "X_8 + X_9 ... + X_12". Both are kept as printed (`\ldotp\ldotp` and `\ldots`).

## Judgments for the reviewer

1. PDF 403, eq. (3), "X_1 X_{m-1}", and PDF 404, the first term of "XX_m t̄_1 .. t̄_{m-1} + ...":
   the subscript 1 of "m-1" has a faint top and at 150 dpi looks like an italic "i". At 600 dpi
   the glyph is upright with a foot serif, as the 1s are, so I read it as 1. A comment marks each
   place.
2. PDF 402, first display: the bar over the last t_{m-1} is short and faint. I read it as
   \bar{t}_{m-1}, because the constituent needs it and there is a mark (comment in the file).
3. PDF 404, the first display, "X_m t̄_1 . t̄_{m-1}.": only one dot is printed between the two
   factors. I wrote the usual two dots and left a comment.
4. PDF 402: "accused person." has a speck above the full stop that makes it look like a colon.
   I read it as a full stop (comment).
5. PDF 393: the two definitions "kx = probability that ..." and "(1-k)(1-x) = probability ..." are
   hanging-indented lines. I set them as one `md` with aligned rows, broken where the page breaks
   them, and I removed the line-end hyphen in "inno-cent".
6. Long displays (8), (9), (11), (20) (PDF 404-407) keep their printed line breaks, inside
   `aligned`/`gathered` in one tagged `mrow`, as ch17 does for its multi-line tagged displays.
7. PDF 395: the indented "1st. ... / 2nd. ..." inside a sentence is a `ul marker=""` (as in
   ch12-ch14). The ordinal items of arts. 2 and 14, printed as separate paragraphs, are `p`s.
8. "i^th" (PDF 399, 408) is written `i^{th}`, with an italic superscript as printed.

## Renumbered divisions

None. The propositions take PreTeXt's chapter numbers (21.1-21.4), and the printed numbers are in
the `Original` comments.

## Conventions to add

- Two-dot leaders as `\ldotp\ldotp` (following ch17), three printed dots as `\ldots`, four as
  `\ldotp\ldotp\ldotp\ldotp`, each as the page prints it.
- Errata of the book's own errata leaf: transcribe as printed, and put the erratum in a comment
  where it applies (as ch14 did). The broken-w rule in the conventions is the only exception.
