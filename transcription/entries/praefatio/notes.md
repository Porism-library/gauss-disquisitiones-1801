# Notes: Praefatio (pp. vii–xii, PDF 17–22)

## What was done

- Pass 1: read all six page images with the Tesseract text (`./scan pagetext 17 22`) and the
  library's OCR (`transcription/library.txt`) beside them. The Tesseract reading of these pages
  is poor (foxed, speckled paper); the library's is better. Every word in the file was read
  against the page image, and each place where the two OCRs disagreed or the page showed a stray
  mark was zoomed. Manifest: `manifest.md`.
- Pass 2: `source/entries/praefatio.ptx`, eight paragraphs, page comments for pp. vii–xii.
  Latin prose only: no mathematics, no displays (0 on every page, 0 in the file), no footnotes,
  no figures. Line-end hyphens joined (all are Latin word breaks; none occurs mid-line).
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Judgments for the reviewer

- **Article numbers, PDF 21**: "artt. 37, 82" and "art. 306". The library OCR reads 57 and 506.
  Zoomed at about 490 dpi, both 3s have the flat top of the old-style 3, not the flag of the 5.
- **Small capitals** set in ordinary case, as plain text (PreTeXt has no small-capitals element):
  "Arithmeticae" (PDF 17, where it is set against the italic *Analyseos*), and "P. de Fermat,
  L. Euler, L. La Grange, A. M. Le Gendre" (PDF 18). The page prints EVLER; the capital V is read
  as u ("Euler"), as the dedicatio entry did and as "Euleri" on PDF 19 has it. Comments in the file.
- **Italics**: *Analyseos* (17), *Arithmeticae Sublimiori* (18), *Le Gendre*, the title, *Paris
  a. VI* (20, the title as `pubtitle`, the rest `em`), *octauam* (21), *ipsa*, *per se*, *principia* (22).
  The title prints "d' une" with a space after the apostrophe; kept, the apostrophe as `<rsq/>`.
- **References**: art. 108 → sectio4; art. 37 → sectio2; art. 82 → sectio3; art. 306 → sectio5,
  each written as printed with an `XREF` comment (those entries hold no article ids yet). Sect. V,
  Sect. VII and "Sectiones V, VI et VII" are `xref`s to `sectio5`/`sectio6`/`sectio7` with the printed
  numeral as custom text. "Additamentis" (twice, PDF 21) is an `xref` to `additamenta`. "Sectionem
  octauam" is marked as outside the book (never printed). "Additamentorum quibus ill. La Grange
  Euleri Algebram ditauit" (PDF 19) means Lagrange's additions to Euler's Algebra, not this book's
  Additamenta: no reference.

## Faint or broken marks (kept at the sensible reading, commented in the file)

- PDF 17: "(Algebra) ad": the closing parenthesis is a faint thin stroke (the sentence needs it).
- PDF 17: "calculandi": the second l is broken and reads like i (OCR "calcuiandi").
- PDF 17: a small mark after "integros", read as a speck, not a comma.
- PDF 18: "Arithmeticam" (line 20): the c is blotted (OCR "Arithmetieam").
- Specks over letters, read as no accent: plerumque (17), elegantia (18), locis (19), ex quo (20),
  quae, hactenus (22). PDF 21: a speck after "sed" ("sed quarum") at the baseline, not a comma.
- Specks between paragraphs (a dot above "Propositum", PDF 19) ignored.

## Looks wrong in the original

Nothing confirmed as a misprint. ("labores ... sparsi", PDF 20, is printed so; kept.)

## Renumbered divisions

None.

## Conventions to add

- Small capitals in the prose (a word set in small capitals for emphasis, names of authors) are
  written in ordinary case without markup, capital V read as u where it is a vowel.
- References to a Sectio by its numeral ("Sect. V") are `<xref ref="sectio5" text="custom">V</xref>`.
