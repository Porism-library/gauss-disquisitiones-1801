# Transcription conventions: Disquisitiones Arithmeticae

One reading of every glyph for the whole book, so that entries transcribed separately agree.
Started from the survey's glyph census; reviewers add rules and settle open ones here.

The places in the scan these rules were read from are pictured in the catalog: `surveys/gauss-disquisitiones-1801-glyphs.png`.

## Glyphs

- **+ (barbed cross) / + (plain)**: The plus sign is mostly cast as a cross with barbed or forked arms, which looks like a dagger (†) or ✝; plain upright + also occurs. Every cross form between terms is +; the book has no dagger sign in formulas. Write: `+`. (see PDF 213, 30)
- **≡ / =**: ≡ has three short bars of equal length; = has two longer bars. Where the type is clean the bars can be counted. In worn places = can look three-barred (PDF 213 'e = −e′', PDF 30 ') = k'): ≡ is used only in congruences, with '(mod. …)' stated or understood from the sentence; an equation that names or equates quantities takes =. If both readings make sense, flag it. Write: `\equiv, =`. (see PDF 30, 36)
- **< / >  (curled foot) against ≺ ≤ ⩽, ≻ ≥ ⩾**: < and > are cast with a small hook or curl at the lower end, but no second stroke or bar beneath. They are plain < and >, read 'minor'/'maior' in the text. The book prints no ≤, ≥, ≺ or ≻ (it says 'non maior' in words). Write: `<, >`. (see PDF 36)
- **a / α**: Greek letters are set from a smaller face that sits high on the line: α is a small round loop with a crossing tail, below italic x-height. Italic a is full height with a closed bowl and a hooked stem. Here a, b, c, d are defined in words from αδ′ − βγ′ etc. Write: `a, \alpha`. (see PDF 213)
- **y / γ**: γ is small and raised like the other Greek letters, a narrow v-shape with a short looped tail; italic y is full height with a long descender. Write: `y, \gamma`. (see PDF 213)
- **ϐ (curled β) / 6**: β is printed in the old curled form ϐ: small, raised, open at the upper left. The old-style digit 6 is a full figure, rising above x-height with a closed bowl on the baseline. ϐ appears only among Greek letters (α, ϐ, γ, δ). Write it as plain beta (see latex). Write: `\beta, 6`. (see PDF 213)
- **u / μ**: μ is small and raised, with a descender on the left stroke; roman or italic u sits on the line with no descender. Write: `u, \mu`. (see PDF 380)
- **old-style figures: 1 / I, 0 / o, 3 / 5**: Figures are old style. 1 is cast like a small-capital I (ı); a roman numeral I is full capital height. 0 is an x-height circle like the letter o; in formulas it is always 0 ('ab ≡ 0'). 3 (flat top) and 5 (flag top) both hang below the line; 6 and 8 rise above it; 9 hangs. Write: `1, 0, 3, 5`. (see PDF 30, 36)
- **letters in exponents**: the letters set as exponents and indices are small upright type (α with a small upright m), while the same letters in the text are italic (m, n, e, h, k); the fount has no small italics, and nothing depends on the difference. Write them as ordinary math italics. The small raised circle in t°, u°, x° is the index 0 of the series t⁰, t′, t″. The o of an ordinal (1°, primo) stays upright. Write: `\alpha^{m}, t^{e+1}, t^{0}, 1^{\mathrm{o}}`. (see PDF 292, 331)
- **Fraktur capitals / italic capitals (𝔄 A, 𝔅 B, ℭ C, 𝔉 F, 𝔐 M, 𝔑 N, 𝔓 P)**: Fraktur capitals are upright blackletter with split, hooked strokes; italic capitals are slanted roman. Both stand together as different quantities (𝔄a + 2𝔅b + ℭc against Ann′, 2Bnn′, Cnn′ on PDF 380; 𝔉, 𝔣 against F, f on PDF 414). Keep them distinct. Write: `\mathfrak{A}, \mathfrak{B}, \mathfrak{C}, \mathfrak{F}, \mathfrak{M}, \mathfrak{N}, \mathfrak{P}`. (see PDF 380, 414)
- **Fraktur lowercase / italic lowercase (𝔞 a, 𝔟 b, 𝔠 c, 𝔡 d, 𝔣 f)**: Fraktur lowercase letters are upright and angular (𝔟 and 𝔡 with straight stems and broken bowls, 𝔣 with no descender); italic a, b, c, d, f slope, and italic f has a long descender. On PDF 320 the Fraktur letters follow italic capitals: M𝔞 + K𝔠. Write: `\mathfrak{a}, \mathfrak{b}, \mathfrak{c}, \mathfrak{d}, \mathfrak{f}`. (see PDF 320, 414)
- **Ω / O**: Ω (the roots of X = 0, Sect. VII) is a Greek capital cast at x-height with two feet. The 'ordo' O in Sect. V ('ordinis O') is a full-height upright roman O, not Fraktur 𝔒 and not Ω. Zero is the smaller x-height circle. Write: `\Omega, \mathrm{O}`. (see PDF 680, 414)
- **ſ (long s) / s**: The small type of the footnotes prints a long s before another letter in some words ("manifeſto", "eſt", "cauſsam"); the main text does not. It is only a form of the letter: write a plain s everywhere, keeping the spelling ("caussam"). Decided by Zach, 2026-12-22. Write: `s`. (see PDF 29, 30)

## Corrected misprints

- An apparent misprint is corrected in the text, with a footnote at the spot (`xml:id="…-corrected-k"`,
  shown as "corrected") that gives what the original prints (the library's transcription policy). This is
  done only where the page is clear, only one correction works, the surrounding text or mathematics forces
  it and nothing else has to change, and only when a second reviewer who is not shown the correction
  arrives at it too.
- Everything else stays as printed, with a comment: unusual or inconsistent notation, old spelling, slips
  of punctuation, and anything that may be an error of the author's mathematics rather than of the printing.
