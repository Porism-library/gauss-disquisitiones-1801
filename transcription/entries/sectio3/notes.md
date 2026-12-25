# Notes: Sectio tertia (entry `sectio3`), PDF 69–119, printed pp. 41–91

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md, numbering.md), the book's
  `conventions.md`, `survey.yml`, and `sectio1.ptx` (the one entry already transcribed) for its
  patterns: articles as `section` with empty `title`, `<!-- Original: art. N -->`, "(mod. p)"
  written as text with only the modulus in `<m>`, unheaded italic statements as `proposition`.
- Prose taken from the library's text layer (`transcription/library.txt`), which is much better
  than the Tesseract layer for this Latin, and checked line by line against every page image;
  all mathematics read from the page images, with about 90 zooms (`zoom/`), 400–600 dpi where
  marks were broken.
- Checked the Errata typographica (PDF 703) for every entry on pp. 41–91.  None is applied; each
  is recorded in a comment at its place (pp. 43 ×2, 48, 52, 55, 59 ×2, 60, 62 ×3, 65, 69, 70, 78,
  82 ×2, 83 ×2, 84, 85, 88, 89).  The one exception in effect: on PDF 71 "Conferantur exempla art.
  praec." links to art. 45, as the Errata (p. 43, l. 22) say, not to art. 48.
- Pass 3: `./scan validate` clean; every reference has its target.

## Renumbered divisions

The articles keep their printed numbers only in comments; PreTeXt numbers them 3.1–3.50, as it
does Sectio I's (the book's existing pattern, not my choice).  Printed label → PreTeXt → id:

- art. 45 → 3.1 → sectio3-art-45, and so on in order;
- art. 51 (number not printed, see below) → 3.7 → sectio3-art-51;
- art. 67 (first) → 3.23 → sectio3-art-67; art. 67 (second printing of the number) → 3.24 →
  sectio3-art-67b; art. 68 → 3.25 → sectio3-art-68; from there each art. N → 3.(N−43);
- art. 85 (number not printed) → 3.42 → sectio3-art-85; art. 93 → 3.50.

A reference elsewhere in the book to "art. 67" should be checked against both sections
(sectio3-art-67, sectio3-art-67b).

## Judgments a reviewer should check

1. **Art. 51 (PDF 74).** No "51." is printed.  Art. 50 runs on to "… infra adhibebitur.", then
   the italic proposition "Polynomii a + b + c + etc. …" with its "Demonstr." and the remark
   "Quodsi iam … vti in art praec.", then "52." (PDF 75).  Because art. 83 cites "art. 50, 51" for
   the other proofs of Fermat's theorem and art. 84 cites "artt. 51, 55" (PDF 109), the
   proposition is made art. 51 (`sectio3-art-51`), with a comment.
2. **Art. 85 (PDF 110).** No "85." is printed (a faint speck stands where it would be).  Art. 86
   calls it "art. praec." and art. 87 "art. 85" (PDF 113); made `sectio3-art-85` from
   "Demonstrandum proponimus …".
3. **Art. 67 printed twice (PDF 91, 92).** Kept as two sections, the second `sectio3-art-67b`.
   Its "art. praec." links to the first 67.
4. **Italic theorems run into a sentence** (art. 50 "siue a^{p−1} − 1 …", art. 64 "Si p est
   numerus primus formae 4m + 1 …", art. 78 "Productum ex omnibus numeris …", art. 85 "Si
   numerorum t et …") are `em`, not blocks; italic statements set as their own paragraph are
   `proposition` (arts. 51, 58 ×2, 59, 75, 79, 80, 81, 83, 90).  In arts. 79, 80, 81 the tail of
   the statement is upright in the original ("vti in ex art. 75, …", "excepto vnico casu …", the
   parentheses); it is inside the `statement` and so prints italic (comment at each).
5. **"Ex.", "Exemplum", "Exempla", "Ex. gr."** run-in heads are `example` blocks (arts. 45, 60,
   61, 63, 68, 75, 77, 81, 90).  The words "Ex." / "Exemplum" / "Exempla" themselves are dropped,
   since PreTeXt prints "Example"; "Ex. gr." kept as words in arts. 77 and 90.
6. **"Demonstr." / "Dem."** become `proof`; arguments with no such head are plain paragraphs
   (art. 86 "Ponamus primo …", art. 53 I., art. 55).
7. **Displays.** PDF 102 (index of the product, art. 75) and PDF 113 ("(α + hp^μ)^t ≡ α^t (mod.
   p^{μ+ν}) et") are made displays because the line before ends short and the formula has its
   own line; the formula on PDF 112 that begins "α + hp^μ)^{tp} ≡ …" (and runs on with "i. e.
   theorema …") is left inline.  Count by page: PDF 70: 1 (2 lines); 83: 1; 102: 1; 112: 3
   (1 line, 4 lines with "etc.", 1 line); 113: 1.
8. **Points as multiplication.** Written `\cdot` where the factors are numbers (PDF 94 "±6. 21";
   PDF 104 "2. 7", "3. 9", "2. 3. 4 … 11", "1. 2. 3 … 12"); kept as literal points where a factor is
   a binomial and the point groups it (PDF 97 "p. f−1. g−1. h−1. etc." over "t. f. g. h. etc.";
   PDF 103 "x + 1. x + 2. x + 3 … x + p − 1", "1. 2. 3 … p − 1"), since `\cdot` there would read
   as a different expression.
9. **Ordinal endings** ("p^{tam}", "d^{te}", "\frac{p−1}{a}^{tae}", "a^α tam", "n^{ta}") written as
   `^{\text{ta}}` etc. attached to the number.  On PDF 74 "p ta" is printed on the line, kept so.
10. **ε against e (art. 71, 72; PDF 96–98).** The small raised Greek ε ("a^ε", "numerus ε") is
    distinct from italic e ("valor e", "≡ e") in the same article; on PDF 96 and 98 the ε is
    reduced to a dot and was supplied (UNREADABLE comments).
11. **ν, μ, τ** are small raised Greek letters throughout arts. 69–88 and were read so; τ on PDF
    115 ("t = p^{n−1}τ") looks like a small r but stands where an unknown factor is named.
12. **"ta^{t−1}", "ta^{t−2}" (PDF 112, 113).** The letter after t has the full-height shape of
    italic a, not the small α of the neighbouring terms; kept as `a` (the sense wants α, and t−1
    in the second).  Reviewer: please compare.
13. **Fraktur in the footnote of art. 81 (PDF 106).** 𝔞, 𝔟, 𝔠 read as Fraktur (upright, angular,
    as in the conventions).  "A ≡ r𝔞, B ≡ r𝔟, C ≡ r𝔠": the Fraktur letters stand on the line
    in the small type, where exponents are meant; kept on the line (`r\mathfrak{a}`).  Reviewer:
    please compare with the image.
14. **Example of art. 60 (PDF 85):** "Ind. 11 ≡ 6 (mod. 18)" and the values 4, 10, 16 agree with
    the base 10 for the modulus 19 (that of Tabula I), not with the base 2 of the table in art. 57.
    Not an error; noted in a comment.
15. **"Tab. I", "tabula I"** (arts. 58, 72, 91) carry `<!-- XREF: tabulae, Tabula I -->`.
    "sectionem VIII", "sect. VIII" (arts. 61, 65, 84) are marked as outside the book.  Euler's
    own article numbers in art. 56 ("art. 37", "art. 31 et sqq.", "art. 34") are left without
    links (comment).
16. **Equality against congruence** (conventions): worn signs read as "=" where an equation
    names a value: "2^{12} = 4096" (PDF 70), "t = 3" (PDF 70), "p − 1 = 36" (PDF 94); "α = 1"
    (PDF 71) has two bars on a 600-dpi zoom.  "erit ≡ 1" on PDF 70 is blotted; read ≡.
17. Faint marks not transcribed: a speck after "inter" (PDF 69), an asterisk-like speck after
    "cel." (PDF 104, no footnote on the page), "esi impar" read "est impar" (PDF 101, broken t),
    "autejn" read "autem" (PDF 95 footnote, broken m), "2^{n−m,2}" read 2^{n−m−2} (PDF 116,
    broken minus).

## Kept as printed (true misprints, confirmed on zooms)

- PDF 70: "1000 ≡ 1 mod. 3.)" with no opening parenthesis.
- PDF 76: "Quocira", "numari".
- PDF 80: "(p−1)/a^{α+1} ≡ b^βc^γ etc./a" (Errata: "=").
- PDF 83: "2 Ind. 2 + Ind. 3 − Ind. 5" (Errata: "+ Ind. 5").
- PDF 84: "congruentia n Ind. x ≡ A (mod. p − 1)", with A for Ind. A.
- PDF 86: "x_δ ≡ 1", the δ standing low; "vnam tantum valorem".
- PDF 87: "√A" with no index (Errata: δ-th root); "x ≡ A^t" (Errata: x^δ).
- PDF 88: "posteriores" (Errata: "posterioris").
- PDF 93: blank after "etiam kn − 1 per" (Errata supply t/d).
- PDF 97: numerator "p." (Errata: p − 1); "multitudoque eorum = d".
- PDF 98: "eleximus" (Errata: "elegimus").
- PDF 105: "vti in ex art. 75".
- PDF 108: "simulipso" printed run together (written "simul ipso", spacing only).
- PDF 111: "(α + h^μ)^{t−2}α" without p; "(mod. p^{μ+})" unfinished (Errata: p^{μ+2}).
- PDF 112: "α + hp^μ)^{tp}" without its opening parenthesis; "indeterminatum" (Errata:
  "integrum").
- PDF 113: "λ < μ − ν", "modulum p^μ" (Errata: n); "(mod. p_n)" with n low.
- PDF 114: "demerminatur".
- PDF 115: "therematis", "diuisiuiles", "difficultat", "ubi".
- PDF 116: "2^{2n−2}" at the end of the list; "(theor. art. 85)" where the theorem is art. 86's;
  "2^{m+1}k" (Errata: 2^{m+2}k).
- PDF 117: "diuersit"; "formae 8k + 7" (Errata: "+ 5 aut 8n + 7"); PDF 118: "imaginarium",
  "excercitati", "redigitur", "disignatur", "(mod. A^b)" for B^b.

## Unreadable, supplied (each with an `UNREADABLE` comment)

- PDF 88: the denominator δ of "k(p−1)/δ" is not printed (bar and specks only); supplied from the
  same fraction two lines above.
- PDF 93: the 1 of "p − 1" in "(p − 1)/nd" (first line) broken away.
- PDF 95: ν after "numeri m vero ≡" (only a comma-like mark); required by "ν ≡ αμ", "μ ≡ βν".
- PDF 96, 98: ε (dot-like marks); see judgment 10.

## Conventions to add

- Points used as multiplication signs: `\cdot` between numbers; literal points kept where a
  factor is a binomial and the point groups it (judgment 8).
- Ordinal endings on numbers or expressions: `^{\text{ta}}`, `^{\text{tam}}`, `^{\text{tae}}`,
  `^{\text{te}}`; printed on the line, kept on the line.
- Unheaded italic statements printed run into a sentence: `em`; as their own paragraph:
  `proposition` (follows `sectio1`).
- "Ex." / "Exemplum" / "Exempla" run-in heads: `example`, head word dropped.
- Small raised Greek ε against italic e; ν, μ, τ small raised (judgments 10–11).

## Not done

No HTML or PDF build (left to the worker and reviewer, as instructed).
