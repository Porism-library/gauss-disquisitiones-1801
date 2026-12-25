# Notes: sectio2, Sectio secunda. De congruentiis primi gradus

Printed pages 8-40, PDF 36-68, arts. 13-44. File: `source/entries/sectio2.ptx`.

## What was done

- Pass 1: read every page image (PDF 36-68) and both OCR layers (`./scan pagetext` and
  `transcription/library.txt`; the library's reading was far better for this Latin and
  served as the prose skeleton). Manifest in `manifest.md`.
- Pass 2: prose checked against the page images line by line; all mathematics read from
  zooms (about 60, in `zoom/`), dense places at 500-900 dpi. Each article is a `section`
  with an empty title (`sectio2-art-13` ... `sectio2-art-44`), as in sectio1. Page comments
  `<!-- page N (PDF M) -->` at every page start (pages 8-40).
- Pass 3: `./scan validate` is clean, every reference has its target. No macros added to
  `main.ptx`. No figures.
- Displays per page, counted on the images and in the file: PDF 45: 2, 46: 1, 53: 1, 54: 1,
  55: 3, 56: 2, 58: 1, 65: 2, 66: 1, 67: 1 (15 in all); the others have none.
- The Errata (PDF 703-706) were checked for pp. 8-40; every correction that falls in this
  entry is recorded in a comment at its place, and the text is left as printed.

## Block classes (judgments)

- "Theorema." heads (arts. 13, 16) are `theorem`; the art. 39 statement, introduced in the
  text as "theorema", is a `theorem`; unheaded italic statements (arts. 14, 15, 19 (two),
  20-24, 40-43) are `proposition`, as sectio1 did; "Problema." (art. 38) is a `problem`.
- "Dem." / "Demonstr." become `proof` (PreTeXt prints "Proof"). Where text stands between
  the statement and "Dem." (art. 13: the restatement "Sit p primus ..."; art. 39: the
  example), the proof is a detached `proof` after that text. Arguments with no printed
  "Dem." are plain paragraphs.
- "Ex.", "Exempl.", "E. g." are kept as words of their paragraphs (no `example` block), as
  sectio1 kept "E. g.". Italic in the original is kept with `em` ("*Ex.*" in art. 18,
  "*Exempl.*" in arts. 38, 41).
- The numbered steps "1)" ... "5)" of art. 37, "I." ... "IV." of art. 38 and "1)" ... "3)" of
  the proof of art. 39 are kept as text at the head of their paragraphs; the short list
  "1." "2." "3." of art. 31 is an `ol`.
- The paragraph "His disquisitionibus ..." after the row of three asterisks (PDF 58)
  belongs to no article; it is kept at the end of art. 37 with a comment (PreTeXt allows
  no paragraph between sections).
- Art. 24's statement is partly upright ("denotantibus ... variabilem"); the whole is the
  proposition's statement (comment).
- Run-in italic sentences after "Hinc" and "Denique" in art. 19 and the italic proposition
  inside III. of art. 38 are `em`, not blocks, since they begin mid-paragraph.
- Hand labels (A), (A'), (A'') (art. 37) and (P), (Q) (art. 42) are `\tag`s on the
  `mrow`s, which carry ids; the text's references to them are `xref text="custom"`. The
  dotted leaders before the labels are left out (comment).
- "m = μn + 1, quod tandem ..." (PDF 45) begins its own line after a short line ending
  "ad"; set as a one-line display.
- In art. 42 the first line "fore = GΓ" stays inline and its two continuation lines
  are the display (PDF 66).

## Could not settle / supplied (raise for a person)

- PDF 49, art. 31, item 2: the numerator of the first fraction shows an italic a with only
  specks where a small δ would stand; written aδ/bδ (the mathematics requires it, and the
  denominator bδ and modulus cδ are clear). `UNREADABLE` comment kept.
- PDF 47, art. 30: the third "v + m/δ x'" prints m and the bar but no denominator; δ
  supplied as in the two places before it. `UNREADABLE` comment kept.

## Letters settled by shape (for the reviewer)

- PDF 55-57, art. 37: the multipliers ν, ν', ν'' are read as Greek nu (small, raised,
  v-shaped with a hooked left arm), not upsilon or italic v; the shape does not settle it
  beyond doubt, so please check. ξ and ζ are clear. In art. 27, "y = [μ; ..." (PDF 45) is
  μ (descender on the left stroke), checked at 700 dpi.
- PDF 39, art. 18: K = k^κ l^λ m^μ (kappa, lambda, mu).
- PDF 41, art. 20: α' (the prime looks like a small ı, as on PDF 36 "b'").
- PDF 36, art. 13: b' is printed with a prime that looks like a raised ı ("b¹"); read as b'.
- PDF 62, art. 40: the statement names the divisor μ, the proof λ (both clear); kept.
- PDF 65-66, art. 42: Γ (capital gamma) and τ; Fraktur 𝔄, 𝔅, ℨ.
- φ is written `\varphi`, as in the errata entry.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 43, art. 26, last line of p. 15: "congruentiam x + v (mod. m.)" for x ≡ v. The Errata
  give "P. 16 l. vlt pro + l. ≡", but p. 16's last line has no such sign; the correction
  probably belongs to this line (p. 15, l. vlt.).
- PDF 44, art. 27: "A = α B = βA + 1" with no comma (Errata p. 16 l. penult.).
- PDF 47, art. 30: "(b − an)/m" for (b − av)/m (Errata p. 19 l. 3 a c.).
- PDF 48, art. 30: "si m iterum" for n (Errata p. 20 l. 3); "39x'" for 38x' (the Errata
  call the printed figure "30x'"; the page shows a hanging old-style 9).
- PDF 50, art. 32: "Av" four times for a + Av; "C/δ" for C/ε; "ABC/ε" for ABC/δε (Errata
  p. 22).
- PDF 51, art. 32 example: "vt sit ≡ 521" (no z).
- PDF 53, art. 35: "z ≡ 4 (mod. 7)" without the minus sign.
- PDF 53, art. 36: "(vid. art. 32)" where the notation of art. 31 seems meant; xref goes to
  art. 32 as printed. "secundum modulus" (for modulos) on PDF 54.
- PDF 56, art. 37: "Σ(aξ), Σ(aν)" for Σ(bν).
- PDF 57, art. 37: "−13, 22 −1" with no comma after 22 (line end).
- PDF 59, art. 38: "φN φP" with no comma (Errata p. 31 l. 20).
- PDF 60, art. 38: "numerorum m, m', n''" (n'' for m'').
- PDF 61, art. 39: "φ1 + φ2 + 3φ + φ5 ..." (3φ for φ3); "sequeretur μN νM" with no "="
  (Errata p. 33 l. 18).
- PDF 62, art. 40: "Ax ≡ λ (mod. B) erit resolubilis (art. 30)"; footnote "ipsum λ'" where
  λ is meant, "maior quam λ' Iam" with no stop, "ipsos A B" with no comma.
- PDF 66, art. 42: "in dominatore" (denominatore); "posiuus" (positiuus, divided at the
  line end "posi-" / "uus").
- PDF 66, art. 43: "incongruos" (Errata p. 38 l. pen.: incongruas).
- PDF 67, art. 43: "satisfieri deberi" (Errata p. 39 l. 18 delete deberi).
- PDF 68, art. 44: "Comm. Ac. Petr. V." (Errata p. 40 l. 24: Comm. nou.); "Infra Sect.
  VIII" (no Sectio VIII in the book; comment as in sectio1).

## Faint or broken marks (sensible reading, comment at the place)

- PDF 36: speck like a comma after "mb" in "p − mb = b'"; not printed.
- PDF 40: "v de" read "vnde" (worn n). PDF 44: "il'i" read "illi". PDF 45: "e?s" read "eas"
  (narrow broken letter with a hook; "quantitates ... eas" requires the accusative).
- PDF 45 footnote: "[α; β" and "[μ; ..." read with commas; a point inside "[... β, α.]" left
  out; "λ, u]" read "λ, μ]".
- PDF 62 footnote: "A. B, C" read with commas.
- PDF 62: "proced ipotest" (misplaced space) written "procedi potest".
- PDF 39, 40: exponents 5 and 3 printed low (old-style figures) read as exponents.
- PDF 57: x, y, z stand high after hanging old-style figures ("3^x"); not exponents.
- PDF 43, art. 26: "av + b ≡ at + b. vnde" kept with its point.

## Conventions to add

- Printed multiplication points between factors ("5 . 7", "2². 3. 5", "φM. φN. φP",
  "1/(19.28)") are written `\cdot`.
- "1°.", "2°." (primo, secundo) are written with `<degree/>` (validation asks for it in
  place of U+00B0).
- Ordinal endings set in italic after a number ("n + 1 *tus*", "m *to*") are `<m>` plus an
  `<em>` word; raised ones ("m^ti") are `m^{\mathrm{ti}}`; roman superscript indices
  (x^IV) are `x^{\mathrm{IV}}`.
- Journal and book titles in citations, roman or italic in the print, are `pubtitle`;
  so are the italic titles of Euler's memoirs (art. 38); the locator (volume, year, page)
  is plain text. Descriptive italic phrases ("Supplementis versioni gallicae Algebrae
  Eulerianae adiectis") are `em`.
- Prefixed accents ('G, ''Γ, art. 42) are `{}'G`, `{}''\Gamma`.
- "(mod. m)" in running text is words with `<m>` for the modulus (as sectio1); inside a
  display it is `(\text{mod. } m)`.

## Renumbered divisions

None (articles keep their printed numbers only in the `Original` comments, as in sectio1).

## References to other entries

`art. 5`, `art. 7`, `art. 9` are `xref`s to `sectio1-art-5`, `-7`, `-9`. "Sect. VIII" is outside
the book (comment).
