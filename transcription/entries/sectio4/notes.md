# Notes: sectio4 (Sectio quarta. De congruentiis secundi gradus)

Printed pp. 92–164, PDF 120–192, arts. 94–152.

## What was done

- **Pass 1.** Every page image from PDF 120 to 192 was read once, beside the OCR text. The
  OCR is poor on this section (old-style figures, italics), so the prose was read from the
  images. Formulas, italic run-in passages, footnotes and doubtful marks were read on zooms
  at 210–300 dpi, and single signs at up to 600 dpi. The manifest is in `manifest.md`.
- **Pass 2.** The entry was written to `source/entries/sectio4.ptx`:
  - Each article is a `section` with `<title/>`.
  - Page comments mark the start of each printed page (92–164).
  - Every article reference inside the entry is an `xref`.
  - References to arts. 1–93 use `xref` to `sectio1-art-4` where that target exists. All
    others carry `<!-- XREF: sectioN, art. M -->`: art. 13, 17, 32 and 43 point to
    sectio2; art. 55, 57, 61, 62, 64, 77 and 88 point to sectio3.
  - References to whole sections ("Sect. praec.", "sect. VII", "sect. V", "sect. VI",
    "sect. II", "sect. sequenti") are `xref`s to the chapter ids.
  - "Tabula II" carries `<!-- XREF: tabulae, Tabula II -->`.
- **Pass 3.** `./scan validate` reports: clean, every reference has its target.
- The Errata (PDF 703–704) were checked for pp. 92–164. Every correction is recorded in a
  source comment at its place. None of them was applied.

## Counts

- 60 sections: arts. 94–152, plus the second art. 96.
- 26 theorems, 2 lemmas, 1 definition, 1 problem with a solution, 4 proofs, and 14
  examples.
- 15 footnotes, 7 tabulars, and 1 display.
- One display only (PDF 159, art. 129). Every other formula in PDF 120–192 is set in the
  line of text, including the fractions on PDF 149, 150, 152, 156 and 186. Each page was
  checked against its image for this.

## Renumbered divisions

- The articles are sections, so PreTeXt numbers them 4.1–4.60, while the page prints
  "94." … "152.". This is the book-wide scheme. The ids are `sectio4-art-N`.
- **Two articles are printed "96."** (PDF 121 "96. Hinc colligitur…", PDF 122 "96. Numero
  primo p…"). Their ids are `sectio4-art-96-hinc` (the first) and `sectio4-art-96` (the
  second).
  - The Errata (p. 93) say that art. 95 should be joined to art. 94 and that the first 96
    should be 95.
  - The text's own references "art. 96" (PDF 124 and 186) and "art. 95" (PDF 125, which
    the Errata correct to 96) mean the second art. 96 (the theorem that half the numbers
    are residues). They link to `sectio4-art-96`.
  - **For the conventions:** a later entry's reference to "art. 96" means
    `sectio4-art-96`. "art. 95" means the example article `sectio4-art-95` as printed.

## Errata for these pages (all kept as printed, with a comment in the source)

- p. 92 (PDF 120): "½(m − 1)²" should read "(½m − 1)²".
- p. 93 (PDF 121): art. 95 is to be joined to the preceding article (see above).
- p. 97 (PDF 125): "art. 95" should read 96.
- p. 99 (PDF 127): "p^{n−μ}" should read "p^{n−m}".
- p. 100 (PDF 128), l. 8 a calce: the Errata read "ipsius p^n". This copy already prints
  p^n there, so the correction seems to have no object. It may be a reprinted sheet;
  check it.
- p. 101 (PDF 129), l. 3: the Errata say "pro 2n + 1 l. n + 1". The line prints "s per
  p^{2κ+1} diuisibilis" (with κ, not n), so the correction is presumably to p^{κ+1}. Kept.
- p. 105 (PDF 133): "ex Sect." should read "Sect. praec.".
- p. 107 (PDF 135): "numerorum formae 4n + 1" should read "numerorum primorum".
- p. 108 (PDF 136): words fell out between the last two lines. Kept as printed.
- p. 111 (PDF 139): 43 is to be inserted in the list.
- p. 119 (PDF 147): the Errata read "nonresiduum impar".
- p. 120 (PDF 148): the Errata read "numerorum imparium".
- p. 123 (PDF 151): the Errata read "numeri qui ipsius 7", and "(a² + a)²" for "(a² − a)²"
  (three times), and −1 for 1 in "neque ≡ 1".
- p. 124 (PDF 152): + for − in l. 1–2.
- p. 126 (PDF 154): "Praetermittus" should read "Praemittimus", and "idem" should read
  "eadem".
- p. 127 (PDF 155): "n = h + f" should read "n ≡ he + f".
- p. 128 (PDF 156): "(I) et" is to be deleted.
- p. 130 (PDF 158): "a − rr" should read "b − rr".
- p. 131 (PDF 159): the first factor should be 1/(m + 1).
- p. 133 (PDF 161): "b'Na" should read "b'Nb".
- p. 134 (PDF 162): in prop. 14 the upper sign should be + and the lower −.
- p. 140 (PDF 168): the signs ±A are to be exchanged.
- p. 146 (PDF 174): a' and p are to be exchanged.
- p. 148 (PDF 176): the Errata read "− pRh" and "sequitur".
- p. 155 (PDF 183): "primorum" should read "priorum".
- p. 161 (PDF 189): the omitted words are supplied.

## Looks wrong in the original (confirmed on zooms, kept as printed)

- PDF 121, art. 95: "minor adhuc est, quam ½n + ½". It is a clear n where m is meant.
- PDF 122, art. 96: "½(p − 1)²" for the last square (the square of ½(p − 1) is meant).
- PDF 124, art. 98: "multiudo".
- PDF 126, art. 99: "tautummodo".
- PDF 127, art. 100: "½(p − 1)p^n residua", where the statement has p^{n−1}. Not in the
  Errata.
- PDF 131, art. 103: "vt in art. 102" (the method of finding the square is in art. 101).
  The link goes to art. 102, as printed.
- PDF 134, art. 106: "Hinc denique A^n" (A^m is meant).
- PDF 135, art. 108: "respetiue".
- PDF 136, art. 109: "bina residuae inaequalia", "erit a numeros par".
- PDF 137, art. 110: "non-residunm".
- PDF 137, art. 111: "praecadentibus".
- PDF 138, art. 112: "inducto nostra", "repirirentur", "mimimum", "2 ≡ a (mod. u)" (aa is
  meant).
- PDF 139, art. 112 II: "Numerornm".
- PDF 140, art. 113 II: "primorumm".
- PDF 143, art. 117: "u formae 6u + 5".
- PDF 146, art. 120: "demonstrationen".
- PDF 148, art. 123: "vel 20 + 9".
- PDF 153, art. 125: "prout a par vel impar)" has no opening parenthesis.
- PDF 156, art. 127: "a, a + 1, a + 1, …" (the second should be a + 2).
- PDF 166, art. 134: "indenticas".
- PDF 167, art. 134: "numerus quoscunque".
- PDF 173, art. 139: "(prop, 1, 3, art. 153)" for art. 133. The figure has the flag of a 5
  at 600 dpi. The link goes to art. 133.
- PDF 174, art. 139: "pro numeris p', a'".
- PDF 176, art. 142: "Demontrationem".
- PDF 177, art. 145: "methodus … demonstratos".
- PDF 181, art. 146: "tractando numerus a, p".
- PDF 185, art. 148: "(qui sunt non-residua numerorum 3, 5;" has no closing parenthesis.
- PDF 186, art. 148: "posterior … posterior vero" (the first should be "prior"), and
  "ungendo".
- PDF 187, art. 149: "tertinm", "in forme 4n + 1".
- PDF 190, footnote **): "csus" (casus), "Anall.", and "Couf." (probably a turned n in
  "Conf.").
- PDF 192, art. 152: "mothodos".

## Judgments for the reviewer

1. **Art. 100** (PDF 126). The statement "Si numeri primi p, potestas aliqua …" is printed
   in roman type as an ordinary sentence, so it is a paragraph, not a theorem. Check it on
   the page.
2. **Unheaded italic statements** are `theorem` (arts. 96, 101, 106, 112, 113, 117, 118,
   120, 124 and 131). The italic definition in art. 135 is a `definition`.
3. **"Casus primus" … "Casus octauus"** (arts. 137–144) are `theorem`s titled with the
   case. Their parenthetical cross-references ("Hic casus supra fuit primus", "(Casus
   sextus supra)") are kept where printed: inside the statement when they are on the same
   line as the italic statement and set upright, as a separate paragraph when they follow
   it.
4. **"Problematis:"** (art. 146) ends the sentence before it ("ad solutionem
   Problematis:"). It is made the `problem`'s title, so the sentence before it now ends
   "ad solutionem". A reviewer may prefer to keep the word in the paragraph as well.
5. **"Aliter."** (art. 98) is kept as `<em>Aliter.</em>` inside the proof, so the
   printed numbering I, II, (Aliter), III of that proof stays in one block.
6. **PDF 159 display**: the product of fractions fills two lines of its own, and is made
   an `md`. The print breaks it after the third factor with "…", and it is joined into one
   row.
7. **The tables of propositions** (PDF 161, 162) are `tabular`s with the headings "Si" and
   "erit". The rows of dots between the columns are left out. The right-hand brackets
   print only the opening bracket, and that is kept as `\left[ … \right.`.
8. **The run-in tables of forms** (PDF 164) are tabulars of number and form.
9. **Greek χ, ψ, ω** (PDF 167, art. 134) were read on a zoom. χ is small and raised, unlike
   italic x. The same holds for **α, β, γ** in (α), (β), (γ) on PDF 173–174, where β is
   the curled ϐ.
10. **"(g ± h)² = g² + h² ± 2gh ≡ …"** (PDF 142). The first sign is read as =, since it is
    an algebraic identity. It is worn.
11. **"e² ≡ p + aph"** (PDF 171, art. 137 II). It has three bars at 600 dpi and is kept as
    ≡, although case I has "=".
12. **PDF 147, "nullius numeri imparis formae 5n + 2"**. The sign is a plain cross with a
    speck below. It is read as +, not ±.
13. **Faint signs supplied** (comment in the source):
    - PDF 145, art. 119: the minus of "(2a + 1)² ≡ −3" is broken.
    - PDF 128: the numerator minus in (A − aa)/(2ap^μ).
    - PDF 159: the minus of "(a − 4)".
    - PDF 187: the minuses of "−(4n − 1)" and "xx − Q".
    - PDF 176: "+bNp" (a faint stroke under the +).
14. **Footnote with no mark** (PDF 137, art. 111). The footnote "Quando igitur de numero
    quocunque …" has no *) in the text above it. It is attached after "non-residua
    manebunt", where its sense belongs.
15. **PDF 132, "Quum facile perspiciatur"**. The word at the line end is damaged
    ("Quu…"). It is read as "Quum".
16. **"Sect. vltima"** (PDF 192). There is an XREF comment saying it is probably Sect. VIII
    of the author's plan, which is not in this book.
17. **Long s**. None was seen in this entry's footnotes, and plain s is used throughout,
    per conventions.
18. **Quotation** (PDF 190, footnote **): „…" is set as `<q>`, and the omission "…." as
    `<ellipsis/>`. The French "Nous avons supposé seulement" (PDF 191) is
    `<foreign xml:lang="fr">`.

## Conventions to add

- **Bracketed pairs of cases in a table** (art. 131, 132):
  `\left[\begin{array}{l} + aRb \\ - aNb \end{array}\right]`, or `\right.` where the
  page prints only the opening bracket.
- **R and N between quantities** (aRb, ±2N5): written as italic math letters with no
  spacing, `+5R11`, `\pm 2N5`.
- **Two articles with the same printed number**: the first gets a suffix id
  (`sectio4-art-96-hinc`), and the plain id goes to the one the text's references mean.

## Unreadable

- PDF 133, art. 106: "[aut]em hanc perquisitionem". Only "em" printed, and it is read as
  "autem".
- PDF 151, art. 124: "cuiusuis numeri primi q[ui]". It is read as "qui".
