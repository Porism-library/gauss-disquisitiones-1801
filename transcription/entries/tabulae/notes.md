# Notes: Tabulae (PDF 697–702, [669]–[674])

## What was done

- Read every page image, then every table in zooms of about 230 dpi, with one zoom at 600 dpi
  (PDF 702, the group "28169"). The OCR text is of no use for these pages. Every figure was read
  off the image.
- **Every entry was checked by computation, and all agree with the page:**
  - **Tabula I** (PDF 697–698). The powers of the stated root were worked out for each modulus
    up to 53. For 59–97 every index was checked by the additivity of indices: ind(ab) ≡ ind a +
    ind b (mod φ), using numbers such as 60, 62, 64, 65, … and ind(−1) = φ/2. For 16, 32 and 64
    the root is 5, taken with ± (art. 91): ind 3 = 3 for 16 means 3 ≡ −5³, and so on.
  - **Tabula II** (PDF 699–700). Each of the 24 × 26 cells was checked against the Legendre
    symbol (column/row). A dash marks a residue. A dash also stands on each diagonal cell, where
    the row and the column are the same prime, as printed.
  - **Tabula III** (PDF 701–702). Each period was checked by long division of g^k by p, where g
    is the root of Tabula I (for example (1) of 83 = 50/83, (3) of 79 = 57/79).
- Validation: `./scan validate` is clean, and every reference has its target.

## Judgments for the reviewer

1. **Title.** The volume prints no general heading. "Tabulae" is the Contenta's title (survey),
   and a comment says so. The table headings are printed in small capitals "TABVLA I", which I
   write in ordinary case as "Tabula I": V is the capital form of u (compare "RESIDVIS POTESTATVM"
   → "De residuis potestatum" in sectio3). PDF 697, 699, 701.
2. **Layout of Tabula I** (PDF 697–698). The printed groups of five indices ("13.17.19.23.29",
   "25. 9.31.38.46") are split into one cell per prime; the separating points and padding spaces
   are not kept. The heading row printed again at the top of PDF 698, and its second line 53 … 89,
   are kept as rows in the middle of the tabular. The second line of each modulus from 59 on is
   its own row, with empty first two cells.
3. **Tabula II as one tabular** (PDF 699–700). The spread prints two grids, each with the moduli
   at its left. A `table` allows only one `tabular`, so the PDF 700 grid follows the PDF 699
   grid inside the same tabular, with its own heading row (+41 … +97). The page comment
   `[672] (PDF 700)` sits between the two parts.
4. **Tabula II signs and marks.** The column headings print the plus as a dagger-like cross
   (conventions: +). They are written `<m>+2</m>`, and −1 as `<m>-1</m>`. Each dash is `<mdash/>`.
5. **Tabula II, last column cut off** (PDF 700, right edge). The heading shows only "+9". It is
   +97, since the primes run on from +89 and Tabula I stops at 97. Its dashes, cut through, are
   still visible in rows 3, 11, 31, 43, 47, 53, 61, 73, 79, 89 and 97. This is exactly the set
   of moduli of which 97 is a residue, with 97 itself on the diagonal.
6. **Tabula II, row 47, column +43** (PDF 700). Only a speck, no dash. 43 is not a residue of 47,
   so it is read as empty. Show-through marks in row 89, columns +3 and +7 (PDF 699), are not
   dashes either. Neither changes the reading.
7. **Tabula III, broken and lost marks** (no effect on the sense, kept at the sensible reading,
   with comments):
   - PDF 701, 17 and 23: one parenthesis of "(0)" is lost at the heavy rule.
   - PDF 702: "1).." (67, 89) and "(6 ..", "4).." (73, 81) have lost a parenthesis. All are
     written "(n)".
   - PDF 702, 71: "28169". The 1 is broken to a dotted stroke, and the period of 1/71 requires 1.
8. **Tabula III layout.** Each printed line is one row; continuation lines have an empty first
   cell. The ten-figure groups, the ".." and the ";" separators are kept as printed, as text in
   the cell.
9. **Colophon** (PDF 702). "Goslariae ex Officina E. W. G. Kircher." is printed in small
   capitals inside the frame of Tabula III, below a short rule. It is kept as a paragraph after
   the last table, in ordinary case, with "Officina" capitalized as printed (large capital O).
   The signature "Uu" at the foot of PDF 701 is left out.
10. **Article references in the titles** are `xref`s with `text="custom"`: artt. 58 and 91 to
    `sectio3-art-58` and `sectio3-art-91`, art. 99 to `sectio4-art-99`, art. 316 to
    `sectio6-art-316`. All resolve.
11. **Numbering.** PreTeXt numbers the three tables itself. The printed "Tabula I/II/III" stays
    in each title.

## Unreadable

Nothing.

## What looks wrong in the original

Nothing: all three tables agree with the computation.

## Renumbered divisions

None.

## Conventions to add

- In a table of signs, a printed dash marking a property (Tabula II) is `<mdash/>` in a `cell`.
- "TABVLA" in small capitals is written "Tabula" in ordinary case.
- A table printed across two facing pages, each with its own row labels, is one `tabular`. The
  second page's part follows the first with its own heading row, and the page comment goes
  between the two parts.

## Render risks for the build

Tabula I (17 columns) and Tabula II (14 columns) are wide. Check that they fit the PDF text
width.
