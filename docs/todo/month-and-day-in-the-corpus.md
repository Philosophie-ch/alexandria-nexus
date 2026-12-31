# Month and Day in the Corpus

## Problem

Alexandria can store the month and the day of a publication, validates them, and has them in its API. But the snapshot files of the corpus have no column for them, only for the year. The production database is rebuilt from those files at every release, so a month or a day can never reach it.

A month without a day has a second problem: the text format for dates accepts a year or a full date, but not a year with a month. In that export, a month without a day is dropped and only the year is left.

This was found on 31 December 2026. The portal only receives the year of the Dialectica articles, so it showed "January 01, 2024" for an article of December 2024. The invented day and month are a problem of the portal and are fixed there. The missing month is the problem here.

## Expected behaviour

- **The snapshot files carry the month and the day.** Both are optional.
- **Nothing is lost on the way:** what is exported and imported again is the same as before, also with a month and no day.
- **A month without a day is a valid date** in every format that Alexandria reads or writes. Most journal issues have exactly that.
- **A day without a month, or a month without a year, is rejected** with a clear error.
- **Nothing is invented:** if only the year is known, the month and the day stay empty.
- **Older snapshot files without these columns can still be imported.**
- **The printed references and citations do not change.** They show only the year.

The comment on the snapshot columns in the bulk import lists other date fields that the files leave out too: the second year of a range, and "no date". Check whether they are lost in the same way.

## Afterwards

- Fill in the month of the 125 Dialectica articles of 2020-2024 in the corpus. The source is the `date` field in the `master.md` of each issue, in the dltc-copyediting project. These dates have no day.
- The portal can then show "December 2024" instead of "2024".

## How to check

Give `freivogel_a:2024` the month 12 and no day, export, import into an empty database, and read it from the API: year 2024, month 12, no day. Then do the same with a full date and with a year alone.
