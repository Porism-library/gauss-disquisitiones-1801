# Notes: sectio7 (Sectio septima. De aequationibus circuli sectiones definientibus)

Printed pp. 592–665, PDF 620–693, arts. 335–366.

## What was done

- **Pass 1.** Every page image from PDF 620 to 693 was read. The OCR is very poor on this
  section (formulas, old-style figures), so the prose was read from the images. Formulas were
  read on zooms at 240–300 dpi, and single signs and exponents at up to 600 dpi. Manifest in
  `manifest.md`.
- **Pass 2.** The entry is in `source/entries/sectio7.ptx`:
  - Each article is a `section` with `<title/>` and id `sectio7-art-N`.
  - Page comments mark each printed page (592–665).
  - References inside the entry ("art. praec.", "art. sq.", "ex. praec.", "ex. sq.", "art. 345"
    and so on) are `xref`s to the article or example meant.
  - References to other entries carry `<!-- XREF: ... -->`: art. 310 (sectio6), 42 (sectio2),
    79 (sectio3), 62 (sectio3), 108, 109, 124 (sectio4), 262 (sectio5), 323, 324 (sectio6),
    38 (sectio2). "sect. III", "sect. V" are `xref`s to the chapter.
  - The Errata (PDF 703–704) for pp. 599–654 were checked. Each correction is recorded in a
    source comment at its place. None was applied.
- **Pass 3.** `./scan validate`: clean, every reference has its target.

## Counts

- 32 sections (arts. 335–366).
- 5 theorems with 5 proofs, 1 problem with a solution, 8 examples (two titled), 7 footnotes,
  6 tabulars, 22 displays (`md`).
- Displays per page: 623: 4; 635: 1; 637: 1; 652: 2; 655: 1; 656: 1; 658: 1; 659: 1; 669: 1;
  675: 1; 676: 1; 682: 2; 683: 1; 684: 1; 688: 1; 689: 1; 690: 1. The tables on 651, 653, 655,
  660 and 666 are `tabular`s.

## Renumbered divisions

- Articles 335–366 become sections 7.1–7.32 (the book-wide scheme). Ids `sectio7-art-335` …
  `sectio7-art-366`.

## Errata for these pages (all kept as printed, with a comment)

- p. 599 (PDF 627): Fraktur 𝔓, 𝔔 should be P, Q.
- p. 607 (PDF 635): λg should be λh.
- p. 608 (PDF 636): the second b(f, k) is to be deleted; d(f, g) should be d(f, 1).
- p. 616 (PDF 644): "praec." (twice) should be 347. The links go to art. 349 as printed.
- p. 619 (PDF 647): a^{ti} should be α^{ti}.
- p. 630 (PDF 658): ½√(4 + (4, 13)) should be ½√(4 + (4, 13) − 2(4, 3)).
- p. 632 (PDF 660): 0,3612516662 should be 0,3612416662.
- p. 638 (PDF 666): for n = 13 the terms 4x⁴, 4xx of Y should have +.
- p. 646 (PDF 674): "α, β, γ" to be inserted after "positiuis".
- p. 647 (PDF 675): R'' should be R².
- p. 653 (PDF 681): "=, [1]" should be "= [λ],".
- p. 654 (PDF 682): the numerator of cotang ω should be i(RR + 1).

## Looks wrong in the original (confirmed on zooms, kept as printed)

- PDF 626, art. 340: "qnando".
- PDF 635, art. 345, cor. I: the bracket after the third term is not closed.
- PDF 636, art. 345: "productnm".
- PDF 644, art. 350: "(λ, g^{αβ−1})" in the last term, λ for γ.
- PDF 648, art. 352: "quemtitates", "innenta".
- PDF 650, art. 352: "praetereaquae".
- PDF 652, art. 353: the root "1,2218761623" is printed without a minus sign, though (6, 1) =
  −1,2218761623 is what the following values require.
- PDF 653, art. 353: no sign between 7q⁵ and 14q³ in (2, 7).
- PDF 657, art. 354: "aggragatis"; "½√(8, 3) − ½√(…)" for the second root (a radical sign
  before (8, 3)).
- PDF 658, art. 354: "disignatis".
- PDF 659, art. 354: "aut potius ½√(2, 1) ± i√(4 − (2, 1)²)" (radical before (2, 1)).
- PDF 663, art. 356: "A = (m + 1) + (m, g)" for (m, 1).
- PDF 666, art. 357: "adices"; R = x⁸ + 4x⁵ + … (4x⁶ meant).
- PDF 668, art. 358: "n − 1′" for n − h′.
- PDF 669, art. 358: "(mg³)" without the comma.
- PDF 676, art. 360: "rbitrarium". PDF 677: "perin".
- PDF 682, art. 362: "signo signo" at the line break; tang ω = i(1 − RR + R⁴ − R⁵ …) (R⁶ meant).
- PDF 684, art. 363: "aegulorum".
- PDF 686, art. 364: "euolnta".
- PDF 687, art. 364: "φω, φ?, φ𝔞ω" (a duplicated root with a worn letter; read φω).
- PDF 688, art. 364: "15/16 x" without exponent (x⁴ meant); "(x − φ3)(x ω − φ5ω)", the ω
  displaced.
- PDF 689, art. 364: "9ω" without φ; "(½ − 9/64 8, 1)" without the opening bracket.
- PDF 690, art. 365: cos(P/17) = … − ⅛√(17 + …): the sign before ⅛ is a clear minus.

## Judgments for the reviewer

- **PDF 653**: the exponents of q in (2, 8) = q⁸ − 8q⁶ + … and the first of (2, 9) = q⁹ are
  broken in the print; supplied from the sequence of the formulas (UNREADABLE comment kept).
- **PDF 689**: the numerator of the middle coefficient of the sum of eighth powers is "2" plus
  a broken figure; supplied as 27, which the sum of sin⁸ over the period forces (UNREADABLE
  comment kept).
- **PDF 689**: the exponent of the second term of y' looks like a 5 (flag top), that of y like
  a 6; x⁶ is meant in both. y is written x⁶, y' x⁵ as the shapes read. Please check.
- **PDF 691**: the exponent in "3·2^μ" etc. has a descender on the left stroke; read μ.
- **PDF 623**: the last sign of (I) shows a single bar; read =.
- **PDF 626**: the index of the last coefficient "A^ν" is a small raised letter, read ν.
- **PDF 687**: Y, Y', Y'' are set in a swash italic capital on this page; written Y.
- The art. 345 corollaries, art. 352 paragraphs etc. are kept as paragraphs of the article; the
  closing paragraph after the three asterisks (PDF 660) stays in art. 354, where it is printed.
- The schemata on PDF 652 and 655 are set as displays with nested `array`s, braces as printed
  (the innermost on 655 are round brackets).
- Small capitals on PDF 691–692 ("omnique rigore … reduci posse") and "gradatim" (PDF 630) and
  "affectarum reductionem ad puras" (PDF 673) are written in ordinary case, V read as u.
- "Demonstr. noua etc. p. 22" (PDF 673) is a `pubtitle` with an XREF comment saying it is outside
  the book.

## Conventions to add

- Ordinal superscripts (p^{ti}, m^{tum}, 27^{plex}) are written `^{\mathrm{ti}}` etc.
- Decimal commas are written `1{,}2218761623`.
- tang, cotang, cosec are written with `\operatorname`.
