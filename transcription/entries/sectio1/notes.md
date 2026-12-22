# Notes: sectio1 (Sectio prima. De numerorum congruentia in genere)

Printed pp. 1-7, PDF 29-35, arts. 1-12. The job file says "printed pages 1-7". The
placeholder and the `main.ptx` comment before the `xi:include` say "1-4", which is wrong:
art. 12 ends on p. 7 (PDF 35). Only macros may be changed in `main.ptx`, so that comment is
left for the worker.

## What was done

- Pass 1: read all seven pages and wrote `manifest.md`. The text comes from both OCR
  readings (Tesseract, through `./scan pagetext`, and the library's `library.txt`), which
  are poor on this foxed page (survey: PDF 29 is a weak page). Every line was read on zooms
  at 237-300 dpi, and doubtful marks at 450-600 dpi.
- Pass 2: wrote `source/entries/sectio1.ptx`. Each article is a `section` with an empty
  `<title/>` and the id `sectio1-art-N`. Page comments mark where printed pages 1-7 begin.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Errata (PDF 703) were checked for pp. 1-7. Their corrections are recorded below and not
  applied.

## Counts

12 sections, 1 theorem, 9 propositions, 2 footnotes, 4 internal `xref`s (art. praec. ×3 and
propos. art. praec.). There are 0 displays: every formula on PDF 29-35 is set in the line.
This was checked on each page image.

## Looks wrong in the original (kept as printed)

- PDF 30, art. 3: "Si enim (A − a)/m integer". The Errata say "P. 2. l. 9 a calce pro
  (A−a)/m l. (a−A)/m". Kept as (A − a)/m.
- PDF 32, art. 8: "Ex artic. praec. Ab ≡ ab". The Errata say "P. 4. l. 20 pro Ab l. AB".
  Kept as Ab.
- The Errata also say "P. 6. l. 19 factores 100 et c quos iungere oportuisset separati
  sunt", which is only a line-break spacing matter. The transcription writes 100c together.
- PDF 31, art. 4: "signi repectu" (for respectu). Confirmed on a zoom.
- PDF 35, art. 12: "substiuuntur" (for substituuntur). Confirmed at 540 dpi.
- PDF 34, art. 11: "in sect. VIII fusius pertractabitur". The book has seven sections:
  Gauss's eighth section was never printed. It is written as printed in `<em>`, with a
  `<!-- XREF -->` comment saying that there is no target.

## Judgments for the reviewer

1. **General heading** (PDF 29). "DISQVISITIONES ARITHMETICAE" above "Sectio Prima" is kept
   only in a comment, since it is the work's title and not part of the chapter title.
2. **Unheaded italic statements** (arts. 5-9, PDF 31-33) are `proposition` blocks, by the
   standing rule. The text itself calls them "propos." (art. 7) and "theorema" (art. 9),
   so PreTeXt prints a "Proposition" heading that the original lacks. Art. 3's "Theor." is
   a `theorem`. None of the arguments has a "Dem." heading, so they are plain paragraphs,
   not `proof`s.
3. **Art. 7** (PDF 32): "Namque AB ≡ Ab ≡ ba." runs on in the same line as the italic
   statement. It is set as a paragraph after the proposition.
4. **Art. 8** (PDF 32): "habetur hoc theorema: *Si A ≡ a et k integer positiuus, erit
   A^k ≡ a^k.*" is run into the sentence. It is kept inside the paragraph as `<em>` and not
   made a block. A reviewer may prefer a `proposition`.
5. **Exponents** (PDF 32-33, arts. 8, 9): a, b, c, k in exponents are printed as small
   upright letters. They are written as plain `x^{a}` (the same quantities as italic a, b,
   c in the text), for clarity.
6. **"A = B = C etc., a = b = c etc."** (PDF 32, art. 7): the zoom shows two bars. It is an
   equality ("ponendo"), so it is written =.
7. **"= k"** (PDF 30, art. 3) and **"multoque minus = 0, aut = 2"** (PDF 33, art. 11): set
   as =, following the conventions and the sense (an equation, contrasted with ≡).
8. **"modulum 3 vero nonresiduum"** (PDF 30) and **"diuisore 3"** (PDF 34): the glyphs are
   flat-topped 3s, and both readings agree with the arithmetic.
9. **Art. 10 values** (PDF 33): 1, 4, 3, 4, 3, 1, 4 were checked against x³ − 8x + 6
   mod 5, and they agree.
10. **The "<" in art. 4** (PDF 31): it has a curled foot and is plain <, as the
    conventions say.

## Faint marks (kept at the sensible reading, with a comment in the source)

- PDF 29, art. 1: after "metitur" and "valent" there is a comma with a faint dot above. It
  is read as a comma; it might be a semicolon.
- PDF 29, art. 1: "numerorum b. c," shows a point after b. It is read as "b, c".
- PDF 29, footnote: "i. e." is printed worn ("i; e;"-like).
- PDF 30, footnote: the first letter of "imitari" is blotted.
- PDF 30, footnote: "comment." has a faint point after it, kept.

## Long s

The footnotes (small type) use ſ, kept where printed: "manifeſto", "abſolutê", "ſine",
"eſt", "ſumendus" (PDF 29), and "cauſsam" (PDF 30). "semper", "signo", "signum" etc. have a
round s on the zoom. The main text uses no ſ.

## Renumbered divisions

The articles are sections, so PreTeXt numbers them 1.1-1.12 where the page prints
"1." ... "12.". This is the book-wide scheme of `publication.ptx`; ids `sectio1-art-1` ...
`sectio1-art-12`.

## Conventions to add

- **(mod. m)**: written as text after the math, `<m>-16 \equiv 9</m> (mod. 5)`, and not
  `\pmod`, which drops the printed full stop.
- **"etc." inside a formula**: `\text{ etc.}`.
- **Small upright exponent letters** (x^a, A^k): written as plain math italics.
- **Unheaded italic statements**: `proposition`; "Theor." → `theorem`.

## Unreadable

Nothing.
