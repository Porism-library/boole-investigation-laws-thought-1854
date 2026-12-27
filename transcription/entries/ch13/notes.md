# Notes: ch13, Chapter XIII (Clarke and Spinoza)

PDF 201-234, printed pp. 185-218. Transcribed entire, from the chapter heading to the end of the text on
PDF 234 (the rest of that page is blank; Chapter XIV begins on PDF 235).

## What was done

- Pass 1: read every page with the OCR text beside it; manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked line by line against the page images; every display read from
  zooms (300 dpi; 600 dpi for the doubtful places). All 19 articles, the three headed Clarke
  propositions, Spinoza's 8 definitions and 7 axioms, 2 footnotes, 79 displays (`md`), the
  sum of the per-page counts in the manifest. Page comments at each printed page.
- Display counts per page checked against the scan (table in the manifest).
- Pass 3: `./scan validate` clean, every reference has its target.

## Structure and markup judgments (for the reviewer)

1. **"CLARKE'S DEMONSTRATION." (PDF 204).** A centred heading covering arts. 5-15, printed just above
   "Proposition I." and art. 5. PreTeXt has no unnumbered heading among numbered sections, and making
   it a section would renumber the articles. It is a `paragraphs` (ch13-clarke) titled "Clarke's
   Demonstration" at the head of art. 5, holding Proposition I. Validates; check how it renders.
2. **Clarke's Propositions I-III** (centred headings, PDF 204, 208, 210) are `proposition` blocks with
   no title, so PreTeXt prints 13.1-13.3; the printed label is in the Original comment. The later
   propositions (iv.-x.) have no heading and are cited in prose only, so they stay plain words.
   Prop. I's enunciation is printed in quotation marks: kept as `<q>` inside the statement.
3. **Definitions and Axioms** (PDF 227-228, inside art. 16): `paragraphs` titled "Definitions" /
   "Axioms", each holding an `ol` (1., 2., ...), with ids ch13-def-N and ch13-ax-N so that Boole's
   "Def. iii.", "Ax. iv.", "Defs. 3 and 5", "Axiom vi., Part 1st" link to them (`text="custom"`). The
   two "Explanation.—" paragraphs are second paragraphs of definitions 6 and 8.
4. Inside displays, the labels "(Ax. i.)", "(Def. iii. v.)" etc. (PDF 229) are `\text{}` and cannot
   be links.
5. **Equation numbers** restart with each argument: all hand-tagged, ids per article where the run
   starts (the run of art. 12 continues to (8) in art. 13: ch13-art12-eq-8). Art. 10 has two runs:
   ch13-art10-eq-* and ch13-art10b-eq-*.
6. Lists of premises ("1st.", "1.") are separate paragraphs; the lists of symbols ("Let x = ...")
   are unmarked `ul`, as in ch12. Centred italic interpretations (PDF 207) are paragraphs in `em`.
7. Quest. 1-4 / Ans. (PDF 224-225) are plain paragraphs with the printed labels, not blocks.
8. PDF 223: the four premise equations are printed in a staggered layout (the second and fourth set
   flush right on the line below the first and third); given one to a row, aligned on "=".
9. PDF 207, 211, 219, 229: a "whence" / "or," printed in the left margin of a display line is set
   as prose between displays.
10. "following chapter" (PDF 213) is an `xref` to ch14 with the printed words. "the following
    chapter" in art. 1 (PDF 201) means this chapter, and is left as text.

## Cross-references

- (XI. 7) PDF 206 → `<!-- XREF: ch11, article 7 -->`; (VI. 16) PDF 220 → `<!-- XREF: ch6, article 16 -->`.
- (XIII. 11) PDF 232 → `xref` to ch13-art-11.
- Prop. ii. (PDF 210) → `xref` to ch13-prop-2.
- Clarke's pages (pp. 25, 26; p. 112) and Spinoza's propositions: outside the book (comments).

## Readings settled on the image

- Small-capital roman numerals in references ("Prop. ii.", "Def. vii.", "Prop. xlvii.") are written in
  lower case, as ch12 writes "Chap. vi.". One "Prop. V.;" on PDF 231 is printed with a full-size V
  and kept so.
- "à priori", "à posteriori" (PDF 203, 217, 232, 233) italic with grave accent; "phænomenon",
  "phænomenal" with æ.
- Greek on PDF 221 read at 600 dpi: πόθεν τὸ κακὸν (acute on πόθεν, graves on τὸ and κακὸν).
- PDF 226: u (abuse of liberty) is italic Latin u, not υ.
- Line-end hyphenations joined: "non-/conformist" → "nonconformist" (no other occurrence in the
  entry), "corres-/pondence", "self-/existence" kept with hyphen (the entry hyphenates "self-existent"
  mid-line).

## Faint or broken marks (kept at the sensible reading, comment in the source where useful)

- PDF 201 "I mean" (speck over m; OCR "tnean"); PDF 205 speck after "always was."; PDF 227 speck after
  "other thought."; PDF 229 specks in "to me to be" and "show in"; PDF 231 speck before "The proof".
- PDF 225: ink blot over the t of "ts(1 - r) = 0"; read t (the next line's denominator is t(1 - r)).
- PDF 226: the second V of "V(1 - V) = 0" faintly printed.
- PDF 209: speck over the first x of "2nd. x = v{...}".

## Looks wrong in the original (kept as printed)

- PDF 207: `p(1 - y) + yz + (1 - y)(1 - z) = (0);` with the 0 in brackets (zoomed).
- PDF 223: first premise `w = v{x(1 - y)(1 - q) + ...}`; equation (1) has (1 - z) in that place.
  Checked at 600 dpi: the page prints q.
- PDF 224: Quest. 1, Ans.: "If we eliminate all the symbols but z, p, q", though the question concerns
  absolute evils, t. The glyph is clearly z.
- PDF 233: "true for at least a / a large number of minds" (a repeated at the line break).

## Renumbered divisions

None (articles keep their numbers as sections 13.1-13.19).

## Conventions to add

- Small-capital roman numerals in references (Prop., Def., Ax., Cap.) written in lower case.
- Greek words in the prose: `<foreign xml:lang="grc">`, accents as printed.
- A centred heading above a run of numbered articles (here "Clarke's Demonstration") as a titled
  `paragraphs` at the head of the first article it covers.
- Spinoza's Definitions/Axioms in this chapter carry ids ch13-def-N / ch13-ax-N for other entries.
