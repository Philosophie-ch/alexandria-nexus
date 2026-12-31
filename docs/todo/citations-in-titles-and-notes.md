# Citations inside Titles and Notes

## Problem

Titles and notes can cite other works (`\citet{...}`), for example "Review of \citet{michaelson-stokke:2018}" or "Reprinted in \citet[269--286]{shear_j:1997}". When a bibliography is rendered, these citations come out incomplete:

1. **Only the first author is shown.** The co-authors are dropped.
2. **Works that have editors but no author disappear.** Neither the names nor the year nor the pages are shown, so the sentence breaks off.

The data is correct: the bibkeys exist, and the stored readable versions of the title and note show the full citation. Only the rendered bibliography is wrong.

This was found on 31 December 2026 on the pages of the Dialectica articles of 2020-2023, where it affects about 75 references. It should affect every page of the portal that shows a rendered bibliography.

## Examples

| Page | Work | Shown now | Expected |
|---|---|---|---|
| krstic-2021 | `krstic:2020` | a Reply to Rutschmann (2017) | a Reply to Rutschmann and Wiegmann (2017) |
| krstic-2021 | `viebahn:2019a` | Review of | Review of Michaelson and Stokke (2018) |
| djordjevic-2020 | `leitgeb:2011b` | A Reply to Chalmers (2007) | A Reply to Chalmers and Hájek (2007) |
| djordjevic-2020 | `dretske:2005` | Second edition: . | Second edition: Steup, Turri, and Sosa (2014, 27-39). |
| milona-2021 | `deonna-teroni:2012` | translation of Deonna (2008) | translation of Deonna and Teroni (2008) |

## Expected behaviour

- **All authors are named**, in the same form as in the stored readable versions: "A (2017)", "A and B (2017)", "A, B, and C (2017)". Long lists are shortened as they are there, for example "Lorentz et al. (1923)".
- **If a work has no author, its editors are named** in the same way, without "ed." or "eds.".
- **The year letter stays**, as now: "Lewis (1986a)" when the list has several works of that author and year.
- **Page numbers and other additions stay**: "Shear (1997, 269-286)".
- **A citation never disappears silently.** If a work has neither author nor editor, or the bibkey is unknown, something recognisable must be shown instead of nothing.
- The same rules apply to the main references, the further references and the citation of a single work.

(Page ranges are written with a hyphen in this file. The rendered bibliography should keep the en dash it uses now.)

## How to check

The five examples above, plus one note that cites a work with a single author, for example `lewis_dk:1983b` ("Reprinted in Lewis (1999, 8-55)" on coates-2021), which is already right and must stay so.
