# Manifest: Sectio quinta (sectio5)

Entry: *Sectio quinta. De formis aequationibusque indeterminatis secundi gradus*,
printed pages 165–539, PDF pages 193–567 of the 1801 Leipzig edition (scan
disquisitionesa00gaus). File `source/entries/sectio5.ptx`, root `<chapter xml:id="sectio5">`.
Entry before: sectio4 (PDF 120–192); entry after: sectio6 (PDF 568–619).

## 1. Front matter

None inside the entry. The heading on PDF 193 prints "SECTIO QUINTA." over the title
"DE FORMIS AEQUATIONIBUSQUE INDETERMINATIS SECUNDI GRADUS."; the chapter title is that
title as printed (in the book's own capitalization of the text), and the "Sectio quinta"
label is kept in the `<!-- Original: -->` comment above the chapter.

## 2. Divisions

- One `<section xml:id="sectio5-art-N"><title/>` per article, N = 153 … 307 (155 articles),
  in page order. Article numbers are printed at the start of the article's first paragraph;
  the section numbering of the book (chapter-prefixed) does not reproduce them, so every
  section carries `<!-- Original: art. N -->` and references are `xref text="custom"`.
- Inner headings printed in the scan but not numbered (kept as comments / paragraphs, not
  as divisions, since the book's numbering is by article only):
  - art. 222 end: unnumbered asterisked paragraph introducing the "Disquisitiones
    ulteriores", kept at the end of art. 222, id `sectio5-disquisitiones-ulteriores`.
  - art. 266: start of the "Digressio continens tractatum de formis ternariis" —
    marked by a comment only.
  - Rows of asterisks at the ends of arts. 212, 215, 222, 285: the paragraph after them is
    kept at the end of the preceding article.
- Renumbered divisions: none.

## 3. Numbered items

Pattern (rather than a full list; every block has its own `<!-- Original: ... -->` comment
in the source):

- Italic unheaded statements → `proposition` (or `theorem` where the page says
  THEOREMA, `lemma` where LEMMA); PROBLEMA → `problem` with `statement` and `solution`;
  "Dem." → `proof` (inside a solution: an `<em>Dem.</em>` paragraph); "Sol." → `solution`.
  Ids `sectio5-theorem-N`, `sectio5-problem-N[-word]`, `sectio5-lemma-N`, etc.
  Examples in the last part: theorem 294, problem 286 (`sectio5-problem-286-duplicatione`),
  problems 288, 298, 299, theorem 305.
- Art. 279: a LEMMA followed by "Sol." paragraphs; a lemma cannot hold a solution, so the
  "Sol." text follows the lemma as paragraphs with a run-in `<em>Sol.</em>`.
- Hand-labelled equations [1], [2], …: `\tag*{[n]}` on an `mrow` with id
  `sectio5-eq-ART-n` (arts. 162, 164, 172, 191, 193, 200, 207, 210, 214, 217, 218, 235).
- Labelled formulas and substitutions: `sectio5-formula-162-I`, `sectio5-subst-164-S`,
  `sectio5-system-236-I` … `-IV`, `sectio5-subst-268-S`, `-S1`, `-S2`, `-S3`,
  `sectio5-subst-272-S`, `sectio5-subst-282-S`.
- Footnotes: `fn` at the place of the asterisk; the footnote of art. 171 has id
  `sectio5-fn-171` (referred to from art. 183). Footnotes in the last part (PDF 501–562):
  arts. 285, 291, 292, 303, 305, 307; earlier ones each carry an `<!-- Original: footnote -->`
  comment in the source.
- Tables (`tabular`, no id, since the schema allows none here): arts. 176, 188, 231, 232,
  246 (two), 273, 303 (list of classifications), 306 (index table for det. −356),
  307 (the two examples, det. −161 and −546).

## 4. Numbering scheme

The book uses chapter-prefixed numbering; Gauss's article numbers are given in comments
and through `xref text="custom"`. No `numbering` change made by this entry.

## 5. Macros and notation

- Added to `source/main.ptx`: `\tform{a}{b}{c}{d}{e}{f}` — the ternary form
  (a, b, c / d, e, f) printed as two rows in parentheses.
- Ordo "O." written `\mathrm{O}` (distinct from Ω).
- Fraktur letters printed as such are `\mathfrak` (𝔄, 𝔅, ℭ, 𝔞, 𝔟, 𝔠, 𝔊, ℌ, 𝔨, 𝔤, 𝔫, 𝔮 …);
  small capital Ω is `\Omega`; curled β is `\beta`.
- Ranges printed with two pairs of points ("91 :: 95", "V''' :: V^VI") are given as "::".

## 6. Bibliography

None (references to Legendre, Euler, Lagrange are inline; journal titles in `pubtitle`).

## 7. Figures and tables

No figures. Tables as in §3.

## 8. Render risks

- Fraktur capitals and lowercase (`\mathfrak`).
- Wide `matrix` displays for substitutions and the `\tform` macro (MathJax `matrix`).
- `\tag*{[n]}` labels.

## 9. Unreadable

- PDF 396 (art. 243): broken glyph in "statuitur = B"; B supplied.
- PDF 528 (art. 294): label in "aequationis ( ) haberi" not inked; (Ω) supplied.
- PDF 538 (art. 298): label in "aequationem ( ) resolui" not inked; (ω) supplied.

## 10. What looks wrong in the original (kept as printed)

See `notes.md`, which lists each with its PDF page.

## 11. Judgments

See `notes.md`.

## 12. Advice for the authors

Not applicable (historical text).
