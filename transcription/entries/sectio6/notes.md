# Notes: sectio6 (Sectio sexta), printed pp. 540-591, PDF 568-619

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md, block-classes.md), the job, the survey, `transcription/conventions.md`, and sectio1 (the one finished entry) for the book's pattern: each article a `section` with an empty `title`, `xml:id="sectionN-art-K"`.
- Pass 1: manifest in `manifest.md`.
- Pass 2: every page image of PDF 568-619 read, with zooms of every formula, number list and table (in `zoom/`). The OCR text layer is poor on these pages (Latin of 1801, worn type), so prose was read from the images; the OCR was used only as a cross-check. Every page begins with `<!-- page N (PDF M) -->`.
- Pass 3: `./scan validate` is clean ("validation: clean", "references: every one has its target").
- The Errata typographica (PDF 703-706) were read for pp. 540-591; each correction is noted in a comment at its place, the text kept as printed.
- Numerical checks (agreement supports the reading of the digits): all 33 numbers of Ω and the lists Ω′′, Ω′′′ (art. 325); the square roots mod 25, 49, 17; the decimals of art. 317 (they agree with the true values; the sum agrees with √23); all 18 forms of the two periods on p. 585 (determinants 997331 and 1994662) and all 10 forms on p. 586 (determinant −997331); the decompositions of 997331 on p. 584; 997331 = 127·7853, 5428681 = 307·17683; the fractions ±1272/163, ±3288/125 (p. 591) give the factors 127 and 7853, which settled 3288 (not 3238) on the image as well.

## Structure and markup decisions

- Problema (arts. 309, 313): `problem` with `statement` and `solution` (the printed "Sol."). The italic statements are left plain in `statement`.
- Definitio (art. 312): `definition`; its examples ("Ita e. g. ...") are in the same printed paragraph and stay in the statement.
- "Ex." / "Exempla" paragraphs: `example` blocks (the run-in head becomes the block, per scans.md), so PreTeXt prints "Example" where the page prints "Ex.". Art. 325 is an example from start to end and is wholly an `example`; in art. 328 the three "Exempla" I–III are one `example`.
- "E. g." inside a sentence stays as words (`<em>` where italic).
- Sub-parts I., II., ... (arts. 325, 327, 328, 332, 333, 334) are the opening words of their paragraphs.
- Art. 330: the theorem "quemuis numerum ... ipsius M esse" is printed in italics inside the sentence ("Fundamentum ... est theorema, quemuis ..."); kept inline as `<em>`, not as a `theorem` block, because it is grammatically part of the sentence. Reviewer may prefer a block.
- Art. 334 ends with a row of three asterisks before the last paragraph ("Ceterum limites huius operis ..."); recorded as a comment, the paragraph kept in art. 334.
- Small capitals used for emphasis ("methodi primae", art. 330; "Methodus secunda", art. 333) are written in ordinary case, with a comment.
- Tables: five typeset tables as bare `tabular` (PDF 594, 602, 609, 613, 614). The schema of PDF 609 (listed by the survey under figures) is transcribed cell by cell; each dash was checked against the quadratic character of the number at the head of its column modulo the prime of its row (all agree for 3-23). No crop was made.
- The decimal sum of art. 317 (PDF 579) is the only display: one `md`, nine `mrow`s; the printed rule above the line F is in a comment.

## Renumbered divisions

Articles 308-334 are `section`s, numbered by PreTeXt 6.1-6.27 (art. 308 = 6.1, ... art. 334 = 6.27), `xml:id` `sectio6-art-308` ... `sectio6-art-334`. This is the book's general pattern (sectio1 does the same); every reference inside this entry is an `xref` with `text="custom"` and the printed words.

## References to other entries

Written as printed with `<!-- XREF: ... -->`: sectio3 arts. 57, 59, 60, 71, 72, 89, 92; sectio4 arts. 98, 99 (probably: "supraque iam descriptum", p. 580, of the table at the end of the book), 101, 105, 146, 147, 152; sectio5 arts. 154, 155, 180, 187, 230, 303, 307; tabulae, Tabula I, II, III. Whole sections ("sect. II", "sectio III", "sect. IV", "sectione V", "sectione sequente") are `xref`s to `sectio2` ... `sectio7`.

## Kept as printed (checked on zooms; true misprints, not OCR errors)

Corrected in the Errata (comment at each place):
- p. 542 (PDF 570): "m = abc" (Errata: n =).
- p. 545 (PDF 573): 59, 1557 (Errata: 69, 1587).
- p. 550-551 (PDF 578-579): "pote-states" (Errata: potestatibus).
- p. 551 (PDF 579): "11/16 = 0,625" (Errata: 0,6875).
- p. 554 (PDF 582): "complexus sit Ω′" (Errata: fit).
- p. 556 (PDF 584): comma after "qui sint" (Errata: delete).
- p. 563 (PDF 591): "e quibus si" (Errata: is).
- p. 568 (PDF 596): "2erap", "eap^μ", "ep^{μ+ν−1}" (Errata, l. 13, 16, 18: 2erap^ν, eap^ν, and a third reading that the scan of the Errata does not show clearly).
- p. 579 (PDF 607): "omnes priores" (Errata: scilicet omnes).
- p. 584 (PDF 612): "2.3.5.11.29" in "Pro residuis ..." (Errata: −2.3.5.11.29).
- p. 586 (PDF 614): "sex priores sunt iidem" (Errata: priora sunt eadem).
- p. 590 (PDF 618): "√−102" (Errata: 408).
- p. 591 (PDF 619): "aliae occasioni" (Errata: alii).

Not in the Errata:
- p. 544 (PDF 572): "secundum m congrui" (sense: n); "si vero n = 10 vel < 10" (sense: >).
- p. 545 (PDF 573): "nececessario".
- p. 546 (PDF 574): "Has primus e figuras"; "multitudinem figurarem".
- p. 547 (PDF 575): "Qnoties" (turned u); "exscindo possunt".
- p. 548 (PDF 576): "Secundam haec principia".
- p. 550 (PDF 578): "duabus primus figuris".
- p. 553 (PDF 581): "Ante omnio"; "valore sipsius" (with a point after "valore").
- p. 555 (PDF 583): "vnde x ± 33" (no sign of equality).
- p. 556 (PDF 584): "instuta" (for instituta).
- p. 557 (PDF 585): "valeres expr.".
- p. 558 (PDF 586): "𝔄 = 2^{μ−1}, β = 3·2^{μ−2}": the second letter is the book's curled Greek β, not the Fraktur 𝔅 of the rest of the article.
- p. 559 (PDF 587): "designandoqne" (turned u).
- p. 570 (PDF 598): forms "(M, r′, h), (M, −r′, h), (M, r″, h), (M, −r″, h)" with h, not h′, h″.
- p. 573 (PDF 601): "x − m, y = n" in V (no sign of equality; the line breaks after x).
- p. 575 (PDF 603): "qnaerendi" (turned u).
- p. 580 (PDF 608): "quando z = 2" (sense: r = 2).
- p. 582 (PDF 610): "expositone".
- p. 584 (PDF 612): "11.301² + 5.11²" (the value requires 5·12² = 720).
- p. 584 (PDF 612): "residua ipsius hM" (for kM).
- p. 587 (PDF 615): "R ≡ R", "R ≡ −R′", "R − R", "R + R′" in one sentence of II, as printed.
- p. 567 (PDF 595): "omnibusqus".

## Faint or broken marks (sensible reading kept, comment in the file)

- p. 541 (PDF 569): end of the statement of art. 309, "b." (a point with a speck above it).
- p. 548 (PDF 576): closing bracket of "(p − 1)p^{μ−1}" worn.
- p. 562 (PDF 590): closing bracket after "mod. 8" not visible; supplied. "diuisibilis ad, aequ. prop." has a mark like a comma after "ad", kept.
- p. 572 (PDF 600): "−DR M/μμ" printed with an upright R and no visible bar; written as `-DR\frac{M}{\mu\mu}`.
- p. 586 (PDF 614): the C of "3C" broken; the point in "−2.5 31" missing.
- p. 589 (PDF 617): the first r of "repraesentationes" displaced upward.

## For the reviewer to check (readings that matter)

1. p. 567 (PDF 595): "½(p − 3), quando prior R., posterior N.R." — the figure is worn; at 600 dpi its top is the flat bar of a 3, not the flag of a 5 (zoom `p595c.png`). The OCR reads 5.
2. p. 578 (PDF 606): "siquidem residua r et r′ sunt independentia" — the mark after the second r sits low, like a comma; read as the prime of r′, which the sense requires (zoom `p606a.png`).
3. p. 573 (PDF 601), art. 327 VI: "μm + νn = 1" — the second Greek letter is set larger than the ν just before and could be taken for an italic v; read ν.
4. p. 573-574 (PDF 601-602): the value "per 𝔳" is a Fraktur lower-case v (`\mathfrak{v}`), distinct from the italic v and ν nearby.
5. p. 542 (PDF 570), art. 311: the sign before k is minus-plus (∓, bar above), the sign before k′ plus-minus (±, bar below), as printed.

## Conventions to add

- Fraktur 𝔊 (classes, arts. 327-328) as `\mathfrak{G}`; Fraktur lower-case 𝔳 (art. 327 VI) as `\mathfrak{v}`.
- Gauss's "mRp", "mNp", "kRp^{μ+ν}", "−abRM" written as plain letters inside one `m` (`mRp`); the abbreviations "R.", "N.R.", "NR." after "prior"/"posterior" (art. 326) as `<em>`.
- Multiplication point between numbers ("4.3.7.11", "2.5.67") as `\cdot`; the cross "><" (p. 582) as `\times`.
- Decimal comma in mathematics as `{,}` (`0{,}625`).
- "Problema ... Sol." as `problem` with `solution`; "Definitio" as `definition`; run-in "Ex." / "Exempla" as `example`.
- Typeset tables (with rules) as bare `tabular`, rules as `col/@right` and `row/@bottom`.
- Small capitals used for emphasis inside a sentence written in ordinary case, with a comment.

## Effort

One session; pages read in order with about 80 zooms.
