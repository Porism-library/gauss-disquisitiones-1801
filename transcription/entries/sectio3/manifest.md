# Manifest: Sectio tertia. De residuis potestatum (entry `sectio3`)

Printed pages 41–91, PDF pages 69–119 (printed page + 28 = PDF page throughout).
Root element `chapter xml:id="sectio3"`, file `source/entries/sectio3.ptx`.

## 1. Front matter

None.  The section opens on PDF 69 under the heading "SECTIO TERTIA / DE / RESIDVIS
POTESTATVM.", between rules; title stored as "De residuis potestatum" (as the placeholder
had it).  No byline.  The section ends on PDF 119 with a rule; Sectio quarta begins on PDF 120.

## 2. Divisions

Articles 45–93, each a `section` with an empty `title` (the book's pattern, as in `sectio1`),
`xml:id="sectio3-art-N"`, preceded by `<!-- Original: art. N -->`.

| printed | xml:id | PDF |
|---|---|---|
| 45–50 | sectio3-art-45 … -50 | 69–74 |
| (51, number not printed) | sectio3-art-51 | 74–75 |
| 52–66 | sectio3-art-52 … -66 | 75–91 |
| 67 | sectio3-art-67 | 91–92 |
| 67 (printed a second time) | sectio3-art-67b | 92–93 |
| 68–84 | sectio3-art-68 … -84 | 94–109 |
| (85, number not printed) | sectio3-art-85 | 110 |
| 86–93 | sectio3-art-86 … -93 | 110–119 |

50 sections in all.

## 3. Numbered and unnumbered items

| original | PDF | class | xml:id |
|---|---|---|---|
| Theorema., art. 45 (+ Demonstr.) | 69 | theorem + proof | sectio3-theorem-terminus-unitati-congruus |
| Ex., art. 45 | 69–70 | example | sectio3-example-art-45 |
| Theorema., art. 49 (+ Demonstr., detached) | 71–73 | theorem, proof | sectio3-theorem-exponens-pars-aliquota |
| italic statement, art. 51 (+ Demonstr.) | 74–75 | proposition + proof | sectio3-prop-polynomii-potestas |
| italic statements, art. 58 (two) | 82 | proposition | sectio3-prop-index-producti, sectio3-prop-index-potestatis |
| italic statement, art. 59 | 83 | proposition | sectio3-prop-index-fractionis |
| Exemplum, art. 60 | 85 | example | sectio3-example-art-60 |
| Ex., art. 61 | 86 | example | sectio3-example-art-61 |
| Ex., art. 63 | 87–88 | example | sectio3-example-art-63 |
| Exempla, art. 68 | 94 | example | sectio3-example-art-68 |
| italic statement, art. 75 (+ Ex., Demonstr.) | 101–102 | proposition, example, proof | sectio3-prop-productum-periodi, sectio3-example-art-75 |
| Ex. gr., art. 77 | 104 | example | sectio3-example-art-77 |
| italic statement, art. 79 (+ Dem.) | 105 | proposition + proof | sectio3-prop-summa-periodi |
| italic statement, art. 80 (+ Demonstr.) | 105–106 | proposition + proof | sectio3-prop-productum-radicum |
| italic statement, art. 81 (+ Ex., Demonstr.) | 106–108 | proposition, example, proof | sectio3-prop-summa-radicum, sectio3-example-art-81 |
| italic statement, art. 83 | 108 | proposition | sectio3-prop-exponens-modulus-compositus |
| Theorema., art. 86 | 110–111 | theorem | sectio3-theorem-binomii-potestas |
| italic statement, art. 90 (+ Ex. gr.) | 115 | proposition, example | sectio3-prop-modulus-binarii, sectio3-example-art-90 |

Italic theorems printed run into a sentence (art. 50 Fermat, art. 64, art. 78, art. 85) are
kept as `em` in the paragraph, not as blocks (as `sectio1` art. 8 does).

Displays (no numbers): PDF 70 (two lines), 83, 102, 112 (one single line, one of four lines,
one single line), 113 (one line).  Footnotes: PDF 74, 95, 99, 100, 106 (five).
Tables: PDF 76 (distribution for p = 19), 81 (indices mod 19), 101 (two periods mod 73).
No figures.

## 4. Numbering

The book's publication file numbers divisions to level 2; the articles appear as sections
3.1–3.50, the printed article number kept in the `Original` comment.  No equation numbers.

## 5. Macros

None added.  Fraktur lower case (`\mathfrak{a}`, `\mathfrak{b}`, `\mathfrak{c}`) in the footnote
of art. 81 (PDF 106), as in the conventions.

## 6. Bibliography

None as such; citations of Fermat, Euler, Lambert, Waring, La Grange are in the text, with
`pubtitle` / `articletitle`.

## 7. Figures and tables

No figures.  Four small tables, set as `tabular` (see 3).

## 8. Render risks

`\mathfrak` lower case in a footnote; `\varepsilon`; ordinal endings as `^{\text{ta}}`.

## 9. Unreadable (supplied, with `UNREADABLE` comments)

- PDF 88: denominator δ of k(p−1)/δ not printed.
- PDF 93: the 1 of "p − 1" in the first fraction broken away.
- PDF 95: ν after "numeri m vero ≡" lost (a comma-like mark).
- PDF 96, 98: ε printed as a dot-like mark.

## 10. What looks wrong in the original (kept as printed)

See notes.md, "Kept as printed".

## 11. Judgments

See notes.md.
