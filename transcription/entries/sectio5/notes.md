# Notes: Sectio quinta (sectio5)

## What was done

- Transcribed the whole of Sectio quinta, arts. 153–307, printed pp. 165–539
  (PDF 193–567), into `source/entries/sectio5.ptx` (root `chapter`, id `sectio5`, title as
  printed). The entry stops at the rule that closes PDF 567; Sectio sexta begins on PDF 568.
- Page comments `<!-- page P (PDF N) -->` at every page break, mid-word where the page
  breaks mid-word.
- `./scan validate`: **clean**, every reference has its target (last run after art. 307).
- One macro added to `source/main.ptx` (`\tform`, ternary forms). Nothing else outside the
  entry was written.
- Working files: `manifest.md`, `progress.md` (method), `zoom/` (zoomed page crops).

Method: page image and `./scan lines` side by side, every formula zoomed (300–600 dpi);
the library OCR (`transcription/library.txt`) used only as a second reading of prose.

Process note: during the session a few shell commands outside `./scan` were run (early
on `cat`/`grep`/`sed`/`ls`/`od` to inspect files, and near the end `ls`/`grep` on the skill's
SKILL.md to look up the manifest headings). They only read files; nothing was written by
them. Mentioned here because the job allowed only `./scan` commands.

## Unsettled / unreadable

- PDF 396 (art. 243): broken glyph in "statuitur = B"; B supplied (`UNREADABLE` comment).
- PDF 528 (art. 294): label in "duplicem solutionem aequationis ( ) haberi" not inked; (Ω)
  supplied (`UNREADABLE` comment).
- PDF 538 (art. 298): label in "aequationem ( ) resolui" not inked; (ω) supplied.
- PDF 334 (art. 219): v against ν — reviewer should check the reading in the source comment.
- PDF 550 (art. 304): "11, 48, 27": first figure broken at the margin; read 11.
- PDF 551 (art. 304): "vnus (79)": second figure broken; read 9.
- PDF 567 (art. 307, table II): "(19, −9, 33)": last figure in the hooked form also used
  for 3; read 33 (the row above has 33).

## What looks wrong in the original, kept as printed (PDF page)

Early part (also commented in the source; grep "so printed", "As printed", "Errata"):
- 195 minus missing in "bb ac ≡" (supplied, commented); "expressioris".
- 196 "(μν' − μν')"; ν for √ (errata); "repraesentiones".
- 197 "etaim".
- 198 b(αβ + βγ) (β for δ); x = γx' + δy' (errata).
- 200 minus missing before 12xy (supplied, commented).
- 201 "x' = …, = γ'x''…" missing y'; β for δ.
- 202 y = 0x' + y' (errata); "0. y".
- 203 "difinitiones".
- 205 [9] missing D (errata).
- 209 (I) ends "u)x)". 210 missing "(" before quoniam.
- 212 "inuenire potest", "sub F contenta ipsam F".
- 213 C'x'y'; "substitionem"; x = α'x' + β'x'.
- 214 (ad + bc) (errata); αβ − βγ; "per substitutionem = mt".
- 215 Cmμ (errata). 216 "propter [6]"; [8] for [7] (errata).
- 217 "(βe' + βa)"; "(nα − nγ)"; "y = −x' − 2y".
- 218–503: further items commented in place ("so printed").

Last part (PDF 504–567):
- 505 art. 286: "vt tum a tum c pares sint" (impares meant).
- 506 art. 287 I: "(p'' − p)in = 0" (p'' − p' meant).
- 508 art. 287 III: "art. 274 II, III" (art. 264 meant); "sali" (soli).
- 510 art. 288: "iusuper".
- 511 art. 288: "sit sit"; "M ≡ 1, 2, 3; 5, 6" (semicolon).
- 513 art. 289: substitution row "1, −6, −0".
- 515 art. 290: faint exponent of the first square.
- 520 art. 292: "vberirem"; "dedecta".
- 523 art. 293: "producere discerptionum"; "resolubis".
- 524 art. 293: "thepraecedentium"; "quinuis".
- 527 art. 294: "n' ≡ …" (n meant).
- 528 art. 294: "substitutionem (S), (S')" (substitutionum).
- 533 art. 296 III: "pRq, qNq" (qNp meant); "casusse quenti".
- 534 art. 297: "qua nondum demonstrata".
- 536 art. 297: "in methodo prima II".
- 537 art. 297: "(α''t + β''u)" without square.
- 538 art. 298: "Quam 𝔄 = BC" (Quum).
- 539 art. 299 II: "si A'' sit quadratum", "A'' est nonquadratus" (A' meant).
- 538 art. 299 I: "−2x b'x'' + b''x')" opening parenthesis wanting.
- 540 art. 299 III: "A'(ax + b''x' + b'x'')" without square; "kb' + B)x''" parenthesis wanting.
- 541 art. 299: "y'' = 2z(d''dq + d'qq)" (d''pq meant).
- 544 art. 301: "log 1 + ½)", "log 1 + ⅓)" opening parentheses wanting.
- 545 art. 301: "log(D + 1 + etc.", "log D + m)" parentheses wanting.
- 547 art. 302: "+ δm" (twice) against the formula γ√D − δ; "secundam tabulam";
  "57074,3" beside 37112.
- 549 art. 303: "classifiicationes".
- 552 art. 304: "differe".
- 554 art. 305 footnote: "simplissimas"; "(4, 0, 89) 4C" comma wanting.
- 555 art. 305 II: "C' + (m − 1)C'" (C' + (m − 1)C meant).
- 558 art. 306: "nacessario".
- 559 art. 306: "tredecim" followed by fourteen numbers.
- 561 art. 307: "generis principales".
- 564 art. 307 VI: "si itaque esset = rC" (subject wanting).
- 565 art. 307: "omnia exhaustae".
- 566 art. 307 table I: "(2, 1, 54) = 4E" (det. −161 requires 81).
- 567 art. 307 table II: "(14, 0, 26)" (det. −546 requires 39).

## Judgments (PDF page)

- Unheaded italic statements set as `proposition`; THEOREMA as `theorem`; PROBLEMA as
  `problem` with `solution`; Dem. as `proof` (or a run-in paragraph inside a solution).
- 279 (art. 279): "Sol." paragraphs after the lemma, as a lemma cannot hold a solution.
- Asterisk rows (arts. 212, 215, 222, 285): following paragraph kept at the end of the
  preceding article; the "Disquisitiones ulteriores" paragraph has its own id.
- 266: the Digressio on ternary forms is not a division in the source; comment only.
- Inline-labelled formulas set as displays with `\tag*{[n]}`; leaders before labels dropped.
- Substitutions printed as 3×3 arrays are `matrix` displays without delimiters, as printed.
- 512, 514: a second phi glyph (straight stroke) set as `\varphi` like the rest.
- 518: "puta" with a damaged t.
- 524, 536: names of persons as printed ("La Grange", "Le Gendre", "Eulero"); journal
  titles in `pubtitle`.
- 548, 557, 566–567: lists and example layouts given as `tabular` (one row per printed line);
  in 566–567 a minor rule closes each pair of genera.
- References to other sections: sectio1/sectio2 articles are `xref`s (they exist); sectio3
  and sectio4 references are as printed with `<!-- XREF: … -->` (their ids are not in the
  book yet).
- Decimal points/commas as printed ("3.59" beside "4,01").

## Renumbered divisions

None.

## Conventions to add

- `\tform{a}{b}{c}{d}{e}{f}` for Gauss's ternary forms (two-row array in parentheses).
- Ordo "O." as `\mathrm{O}`, kept distinct from Ω.
- Ranges printed with two pairs of points rendered "::".
- Articles as untitled `section`s with `<!-- Original: art. N -->`; references to articles
  with `xref text="custom"` and the printed wording.
