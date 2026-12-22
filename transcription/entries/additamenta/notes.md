# Notes: additamenta (Additamenta)

Printed pp. 666-668, PDF 694-696. The entry runs from the heading "ADDITAMENTA." on PDF 694 to the
rule at the foot of PDF 696. The Tabulae begin on PDF 697.

## What was done

- Pass 1: I read the three pages with the OCR text beside them and wrote `manifest.md`.
- Pass 2: I wrote `source/entries/additamenta.ptx`. I checked every line of prose on zooms at
  237-243 dpi, and the formulas, numbers and doubtful marks at 375-600 dpi. To identify the
  letters of the fraction on PDF 696, I compared them with art. 256 IV itself (p. 394, PDF 422).
- Pass 3: `./scan validate` is clean, and every reference has its target. No macros were added to
  `main.ptx`.

## Counts

6 paragraphs, 1 footnote, 0 displays, 0 figures, no divisions. Every formula on PDF 694-696 is
set in the line. The fraction on PDF 696 is printed inline, with the line spaced out to hold it,
so it is an `<m>` and not a display. I checked this on each page image.

## Looks wrong in the original (kept as printed)

- PDF 695, footnote *): it ends "in tria quadrata," with a comma, not a period. Confirmed on a
  zoom.
- These spellings are confirmed on the image and are not OCR errors: "Algebre" (no accent,
  PDF 694), "theorie" (no accent, PDF 694), "forme trinaire" (PDF 695).

## Judgments for the reviewer

1. **Structure** (PDF 694-696). Each note is a plain `<p>` that opens with its italic run-in head
   as `<em>Ad art.</em> 28.`. The heads are not block names, and their numbers are printed in roman
   type, so I did not use `paragraphs` titles. A reviewer may prefer titled `paragraphs`.
2. **Row of three asterisks** (PDF 696). It stands before the paragraph "In regulam art. 256 IV
   …". PreTeXt has no element for it, so it is recorded only in a comment.
3. **"17<sup>mi</sup>"** (PDF 694). The superscript "mi" is written `<m>17^{\text{mi}}</m>`, which
   keeps it raised.
4. **Range sign** (PDF 695). "288⸗293" and "p. 321⸗400" print a sign like a double oblique hyphen.
   I wrote it as `<ndash/>`.
5. **"Add. à l'Algebre d' Euler"** (PDF 694). It is printed in roman type, but it is the title of a
   book (Lagrange's Additions to Euler's Algebra), so I used `<pubtitle>`, as the standing rule asks.
   "d'" ends a line and "Euler" begins the next, so they are joined as "d'Euler". The two italic
   titles, *Problêmes plaisans …* and *Essai d'une theorie des nombres*, are also `<pubtitle>`.
6. **Letter-spaced words in the footnote** (PDF 695). "f o r m e  t r i n a i r e  d' u n
   n o m b r e" is letter-spaced in the footnote's type, so it is `<em>`.
7. **Specks** that do not change the meaning (each has a comment in the source):
   - PDF 694: a faint mark after "dicitur)", perhaps a comma. I read it as nothing.
   - PDF 696: two faint specks after γ in "esse = γ = 2,3458847616". I read them as nothing. It is
     not a prime: the specks are mid-height and grey.
8. **Number** (PDF 696, 600 dpi). It reads 2,3458847616. The first digit after the comma is a
   flat-topped 3, and the following 5 has a flag top. The decimal comma is kept.
9. **Greek letters** (PDF 696). ν in "ν = 0" and "ν > 0" is the small, raised Greek face, like γ
   on the same page, and not the italic v of "vt". So it is written `\nu`. The o after = and > is
   0, following the conventions.
10. **The fraction** (PDF 696). It is A𝔫𝔞𝔟𝔠… / 2𝔄𝔅ℭ…. A is the italic swash capital, the same as
    in "A = 2^ν 𝔄^α …" on PDF 422. 𝔫𝔞𝔟𝔠 and 𝔄𝔅ℭ are Fraktur, as on PDF 422 ("= A𝔫𝔞𝔟𝔠…").
11. **Page references to other works.** Several page numbers refer to works by other authors, not
    to this book, so there is no XREF for them:
    - "p. 525" is in Lagrange's Additions.
    - "p. 214 sqq.", "p. 12 sqq.", "p. 221", "p. 321–400" and "p. 371 annot." are in Legendre's
      *Essai*. "in hoc opere … p. 12 sqq." means Legendre's work, just named. A reviewer may want
      to confirm this reading of "p. 12".

    The references to this book are written as printed, each followed by an XREF comment:
    - p. 504 (PDF 532)
    - p. 394 (PDF 422)
    - p. 395 (PDF 423)
12. **Article references.** Every "art." reference points into another entry, so each is printed
    text followed by an `<!-- XREF -->` comment. The target ids are assumed to follow sectio1's
    pattern (`sectioN-art-M`): art. 28 is in sectio2, art. 151 in sectio4, and arts. 256, 288-293,
    296, 297, 302, 304, 306 in sectio5. Parts "VIII", "X" (of art. 306) and "IV" (of art. 256) are
    the numbered paragraphs of those articles.

## Renumbered divisions

None.

## Conventions to add

- **Superscript ordinal endings in prose** ("17<sup>mi</sup>"): `<m>17^{\text{mi}}</m>`.
- **Range sign** ⸗ between numbers (art. and page ranges): `<ndash/>`.
- **ν** (small raised Greek face) against italic v: `\nu` (see PDF 696).
