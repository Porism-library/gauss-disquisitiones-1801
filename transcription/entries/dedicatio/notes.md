# Notes: dedicatio (PDF 13-16, printed [iii]-[vi])

## What was done
- Read the skill (SKILL.md, scans.md, pitfalls.md) and `transcription/conventions.md`
  (glyph rules only; none applies, since the entry has no mathematics).
- Opened PDF 13, 15, 16 (PDF 14 is blank, per the OCR and survey: no text). The prose was
  read line by line from 240-dpi zooms of PDF 15 and 16, with the OCR (very poor here:
  "Zuo", "iisi", "7u4", "tiotilishose") only as a guide. Doubtful marks were zoomed at
  600 dpi.
- Wrote `source/entries/dedicatio.ptx`: the dedication leaf as the title, then the letter:
  salutation, one paragraph of text, closing vocative, place and date, subscription.
  Page comments at [iii], [iv] (blank), [v], [vi]; the page break [v]/[vi] falls inside
  the paragraph, between "celebrare" and "possum".
- Line-end hyphenations joined (Sere-nissime, pri-mum, stu-dia, mathe-maticae, de-latus,
  par-tem, plu-res, pos-sem, emit-tere, gra-tissima, re-uoluere, liberali-tatem,
  ex-colendas, vti-litate, ex-clusas, di-catorum, eius-que). None of these words is
  printed with a hyphen mid-line.
- Spellings of the time kept: vt, vsque, sustentauissent, deuouere, reuoluere, remouit,
  vtilitate, fauore, iudicaueris, seruus, Brunouici, solennem, literisque, quum.
- Italic words (Tuo, Tibi, Tua, Tu, Te) are `<em>`. "Celsitudinis Tuae" in the subscription
  is roman, so no `<em>`.
- Left out: the signature mark "* 3" at the foot of PDF 15, the drop-cap styling of the
  initial S, the letterspacing of "Gauss", the library's pencilled shelf mark (PDF 13) and
  stamp (PDF 16).
- `./scan validate`: clean; every reference has its target.

## Could not settle
Nothing.

## Looks wrong in the original
Nothing. All the OCR's oddities are OCR errors or worn type.

## Judgments for the reviewer
- PDF 13: the title is the leaf's capitals in ordinary case, with capital V read as u where
  it is a vowel (Guilielmo, Brunovicensium, Luneburgensium), the survey's wording, which
  the placeholder already had. The letter itself prints "Brunouici" with u for v inside the
  word, so a reviewer may prefer "Brunouicensium"; I kept the survey's form. The leaf's
  printed wording and line breaks are recorded in a comment.
- PDF 15, line 15: "imprimis". The second m is worn and looks like "ni" (OCR "imprinüs").
- PDF 15, line 16: "in lucem". The n is worn ("iu").
- PDF 15, line 13: "liceret," (OCR ";"). The page prints a comma.
- PDF 15: specks before "Tua beneficia" and before "effecit" are not punctuation.
- PDF 16, line 6: a hairline speck at the baseline after "abstrusiores" (OCR ",") is not a
  comma. Compared at 600 dpi with the comma after "esse". There is a comment in the source.
- PDF 16, last line of text: the same kind of speck after "mihi" is not a comma. There is a
  comment in the source.
- PDF 16: "solennem Tibi". A speck after "solennem" (OCR ".") is not punctuation.
- "PRINCEPS SERENISSIME" (salutation, PDF 15, and closing, PDF 16) is kept in capitals as
  printed. It is set in full capitals, not small capitals, so the small-capitals rule does
  not apply.
- The subscription (Celsitudinis Tuae / seruus addictissimus / C. F. Gauss.) is flush right
  on three lines in the original. PreTeXt's `p` holds no line breaks, so it is three `p`
  elements. The place and date line is a `p` of its own.

## Renumbered divisions
None.

## Conventions to add
- Capitals of a dedication or title leaf are set in ordinary case, with V read as u where
  it is a vowel (as the survey did for this entry's title).
- Salutations set in full capitals in the original keep their capitals.
