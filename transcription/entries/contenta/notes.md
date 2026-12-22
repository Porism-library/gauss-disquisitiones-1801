# Notes: Contenta (PDF 23-28, printed pp. xiii-xviii)

## What was done

- Pass 1: read the six page images and both OCR readings (`./scan pagetext 23 28`, and
  `transcription/library.txt`); manifest in `manifest.md`.
- Pass 2: transcribed every line from zooms of the page images (whole width, 240-270 dpi),
  with 600-dpi zooms for every relation sign and for doubtful marks. Zooms are in `zoom/`.
- Pass 3: `./scan validate`: clean; every reference has its target.

The entry begins at the heading CONTENTA (PDF 23) and ends with "Tabulae." (PDF 28);
the rest of PDF 28 is blank, and sectio1 begins on PDF 29.

## Structure

- `preface xml:id="contenta"`, title "Contenta" (printed in spaced capitals).
- Each contents line for a Sectio is a `p` (`contenta-sectio1` ... `contenta-sectio7`,
  `contenta-additamenta`, `contenta-tabulae`): the printed title is an `xref` to the entry
  (whole-entry reference), and the printed page number "p. N" is a second `xref` to the
  same entry (page-reference rule). Two links to the same target on one line: a reviewer
  may prefer only one.
- The topic list under each Sectio is one `p`, as printed (Sect. V has two, the second
  beginning "Disquisitiones vlteriores de formis").
- Every article number is a reference into another entry: kept as printed, each followed by
  `<!-- XREF: sectioN, art. M -->` (sections assigned by the article ranges in survey.yml).
  "sect. IV" (PDF 27) is an `xref` to `sectio4`.
- Page comments `<!-- page xiv (PDF 24) -->` etc. Where a page turn splits a word
  ("inuesti-gationes" PDF 24/25, "exclu-sionis" PDF 26/27), the comment is inside the word.
- No displays: every formula is set in the run of the line (PDF 23-28 have 0 displays;
  the file has 0).
- No renumbered divisions.

## Judgments for the reviewer

- **Small capitals** (PDF 25 "DISQVISITIONES VLTERIORES DE FORMIS."; PDF 26 "DIGRESSIO
  CONTINENS TRACTATVM DE FORMIS TERNARIIS"): written in ordinary case, with a comment
  giving the printed capitals. The capital V of small capitals is written as the
  lower-case text of the book writes the letter: "vlteriores" (initial v, as in
  "Disquisitiones vlteriores de hoc argumento", PDF 27, in lower case), "tractatum"
  (medial u). No element marks them; the heading character of these words is lost in the
  output. These name the two inner parts of Sect. V (survey note on sectio5); XREF comments
  say so.
- **Italic** headings within the lists (e.g. "Considerantur primo moduli qui sunt numeri
  primi.", "De formis determinantis negatiui", "duas", "tres") are `em`, as printed. The
  italic of "Considerantur ... primi." runs across the page turn PDF 23/24.
- **= against ≡**, each read at 600 dpi: "modulum = p" (PDF 24, two bars, upper one
  faint); "x^n ≡ A" (PDF 24, three bars); "xx ≡ A" (PDF 26 and 27, three bars);
  "mxx + nyy = A" (PDF 27, two bars); "x^n − 1 = 0", "X = ... = 0", "X = 0", "n = 19",
  "n = 17", "axx + byy + czz = 0" (all equations, =).
- **Plus signs**: the barbed crosses before 2, 3, 5 (PDF 24, 26) and in formulas (PDF 26,
  27) are +; "De ± 7" (PDF 24) is ±.
- **Radical** "√(bb − ac)" (PDF 25) is printed short before a parenthesis; written
  `\sqrt{(bb - ac)}`, covering the bracketed group and keeping the brackets.
- **"Formae determinantis 0 art. 215"** (PDF 25): the 0 is an upright x-height circle, zero.
- **x^n**: the exponent n in x^n, x^{n−1}, x^{n−2} (PDF 24, 27) is small and looks roman;
  written as plain math n.

## Faint or broken marks (kept at the sensible reading)

- PDF 24: a hairline after "numerum p − 1" before "art. 49" is a scratch, not a comma.
- PDF 25: after "propositum;" a short faint mark at mid-height; read as a speck, not a
  dash (comment in the file).
- PDF 28: the n of "cosinubus" is broken ("cosit.ubus" in the OCR); read "cosinubus".
- Various specks over letters ("terminorúm", "periodó", "Resolütio", "per'quam") are not
  accents; transcribed without them.
- PDF 26 "nales 300": the final 0 is worn; read 300 (the list runs 299, 300, 301).

## What looks wrong in the original (kept as printed)

- PDF 27: "radicum Ω in tres periodos 338." The list runs 357, 338, 359; the article is
  358. Zoomed at 600 dpi: the page prints 338. Kept, with a comment; the XREF comment
  names art. 358.

## Conventions to add

- Small capitals inside text (inner-part headings): ordinary case, small-capital V written
  as v/u following the book's lower-case spelling, with a comment giving the printed
  capitals.
- Contents entries: the printed title and the printed page number are each an `xref` to
  the entry.

## Not settled / for a person

Nothing unreadable.
