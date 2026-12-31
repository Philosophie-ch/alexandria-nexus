# Further References at Every Level

## Problem

A cited work can mention a second work in its title or note, and that one can mention a third. For example, an article cites a paper, the paper's note says "Reprinted in" a collection, and the collection's note names its first edition.

The PDFs of the Dialectica articles print all of these works. The pages of the portal seem to show only the works one link away from the bibkeys of the article. Works two or three links away are missing.

The data is correct: all the works and all the links between them exist. Only the list built from them is too short.

This was found on 31 December 2026 by comparing the PDFs with the pages. It affects 12 of the 103 articles of 2020-2023, and one of 2024.

## Examples

| Page | Missing work | Reached through | Links away |
|---|---|---|---|
| spohn-2023 | `kyburg_he-smokler:1980` | `definetti:1964` | 2 |
| morvarid-2020 | `shear_j:1997` | `chalmers_dj:1997` | 2 |
| milona-2021 | `meinong:1968` | `meinong:1917` | 2 |
| ketland-2023 | `tarski_a:1956` | `tarski_a:1933` | 2 |
| ketland-2023 | `tarski_a:1983` | | 3 |
| orilia-2022 | `davidson_d:2001a` | `davidson_d:1980` | 3 |

## Expected behaviour

- **The further references contain every work that can be reached** from the bibkeys of the article, however many links away. This includes the books that chapters belong to.
- **Each work appears once**, even if several works lead to it. A work that is already a main reference is not repeated.
- **Works that mention each other are not a problem**: the list still ends.
- **The main references do not change.**
- Nobody has to add bibkeys to an article by hand to get these works.

Tested on the data of the 103 articles: with one link, 57 printed works are not reached; with two links, 4; with three, none. The complete lists contain only 15 more unprinted works than the lists with one link, over all the pages.

## How to check

The six examples above, plus rossi-2024, where `tappolet-etal:2011` is missing. The bibkeys of these articles must stay as they are.
