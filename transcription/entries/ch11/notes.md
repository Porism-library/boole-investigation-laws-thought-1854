# Notes: ch11, Chapter XI (printed pp. 159-176, PDF 175-192)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), conventions.md, ch1 and its review for the house style.
- Pass 1: looked at every page image (PDF 175-192) beside the OCR text and wrote manifest.md. Checked the errata leaf (PDF 441): it has no entry for pp. 159-176.
- Pass 2: wrote `source/entries/ch11.ptx`. The prose comes from the OCR, checked against the images. The mathematics comes from the images, zoomed where it is dense (PDF 186, 188, 189). The Greek footnote is read at 600 dpi.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays: 19 `md` in the file, matching the count per page (PDF 181: 2, 182: 2, 185: 3, 186: 3, 188: 5, 189: 4).
- No macros were added. There are no figures.

## Structure and judgments for the reviewer

1. **Articles 1-16** are `section`s with empty titles, `ch11-art-N`, as in ch1.
2. **Proposition I, II, III** (PDF 178, 180, 183): each centred heading is printed *above* the article number. Its italic enunciation opens the article ("5. *To investigate ...*"). Each enunciation is a `proposition` block (ch11-prop-1/2/3) at the head of its article, so PreTeXt prints the section number first and then "Proposition 11.N". The order differs from the page, and the printed numerals are in the Original comments.
3. **Principle** (art. 14, PDF 189): the run-in small-capital "Principle.—" plus the italic statement became a `principle` block (unnumbered in print; PreTeXt numbers it).
4. **Direct / Reverse Interpretation** (PDF 190): run-in small-capital labels followed by italic text. Each became a titled `paragraphs`, and its text is in `em`.
5. **Cases 1st.-5th.** (art. 11-12, PDF 185-187): italic run-in enunciations, kept as paragraphs "1st. *To express ...*" with ids ch11-case-N. The 3rd case's italic text runs across the page turn PDF 185→186.
6. **Equation (7)** (PDF 186): two lines with one label set centred between them. The display has two `mrow`s and the number is on the second (`ch11-eq-7`).
7. **Equation references**: "this law (3)" (art. 8) is `<xref text="custom">(3)</xref>`, which keeps the printed label as ch1 does for articles. PreTeXt numbers the equation 11.3.
8. **"(4), Chap. ii." and "(2) Chap. ii."** (PDF 182): printed words plus XREF comments to ch2's equations (4) and (2) and to Chap. ii. "Chap. iv." (PDF 175) has an XREF to ch4. "(I. 12)" (PDF 183) has an XREF to ch1 art. 12 (`ch1-art-12`). None of these is a live link, per conventions.md.
9. **Footnote** (PDF 191): it prints two paragraphs, and they are run together because `fn` holds no `p` (there is a comment in the file). *De Cælo* and *Mathematical Analysis of Logic* (PDF 192, printed in roman) are `pubtitle`.
10. **Greek** (PDF 191) is in `foreign xml:lang="el"`. The elision in τὸ δ᾽ is written U+1FBD (koronis/psili) instead of U+2019, which validation flags. Readings to check against the image:
    - "ἐφ ἓν": no apostrophe is visible after ἐφ, so I wrote none. ἓν has rough breathing and a grave accent.
    - "τριά" (printed so, where the usual text has τρία) and "Κάθαπερ" (acute on the first α): kept as printed.
    - "ἀγιστείας" has a smooth breathing as far as 600 dpi shows; the usual spelling is ἁγιστείας.
    - "πάντῃ" has a visible iota subscript.
11. **Hyphenation**: "subject-matter" (line end, PDF 177) keeps its hyphen as a compound. "co-extensive" (PDF 182) is printed with a hyphen mid-line, and "coextensive" (PDF 178) without one: both are kept as printed.
12. "i. e." is written "i.e."; "&amp;c." is kept.

## Looks wrong in the original (kept as printed)

- PDF 188, 3rd equation: the antecedent is written x(1−y) + y(1−x), where the 1st has x(1−y) + (1−x)y. These are equivalent, so it is not an error, just an inconsistency in order.
- The Greek accents noted above (τριά, Κάθαπερ, ἀγιστείας) differ from standard texts of *De Caelo*. They are kept as printed.

## Faint marks (not questions)

- PDF 175 "knowledge" and PDF 187 "proposition Y" carry specks, which are not transcribed. PDF 176 "aside;" has a speck before the semicolon.

## Unreadable

None.

## Renumbered divisions

None.

## Conventions to add

- Centred "Proposition N." headings followed by an italic enunciation that opens an article: a `proposition` block at the head of that article (see judgment 2).
- References to printed equation numbers within the chapter: `xref text="custom"` with the printed label.
- Greek elision: U+1FBD.
