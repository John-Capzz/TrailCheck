# Task 13: sample project and seeded issues

`playground/app` is a small, real library used only for validation: plain JavaScript modules with JSDoc, no
dependencies, `node --test`. `playground/issues/<id>.json` holds: id, title, body, labels, state, assignee,
linkedPullRequest, `project`, and `seeded: true`. `playground/expected.json` maps issue ids to the intended
verdict and is read only by tests and the final comparison, never by the pipeline, agents or Tirion.
`playground/app/.trailcheck.yml` is the opt-in file.

Existing tests in the sample project must pass even though the seeded defects are there.

`playground/app` is `shelfkit`, a reading-list library: `src/<module>.js`, `test/<module>.test.js`, and
`src/index.js` re-exporting everything. Build it two modules per task. Each defect below is real behaviour of
the code. The existing tests cover correct behaviour near the defect but do not reveal it. The issue body
describes what a user sees, never the cause or the fix.

## Expected Ready (each needs a small, testable fix)

| id | module | what the user sees |
|---|---|---|
| r01 | slug | only the first space in a title becomes a hyphen; every single space should |
| r02 | slug | accented letters vanish; `Café` should give `cafe` |
| r03 | slug | a title made only of punctuation gives an empty string; it should give `untitled` |
| r04 | dates | `daysBetween` is off by one across a daylight-saving change; whole UTC dates are expected |
| r05 | dates | `isLeapYear(1900)` is true |
| r06 | dates | `parseDate("2026-02-30")` rolls into March; it should throw `RangeError` |
| r07 | csv | a quoted field containing a comma is split |
| r08 | csv | doubled quotes inside a quoted field are kept doubled |
| r09 | csv | files with CRLF line endings leave `\r` on the last column |
| r10 | tags | `addTag` stores `Sci-Fi` and `sci-fi` as two tags; comparison should ignore case, first spelling kept |
| r11 | tags | `removeTag` changes the array passed in; it should return a new one |
| r12 | search | a query containing `(` throws; it should be matched literally |
| r13 | search | results with equal scores change order; ties should keep input order |
| r14 | paginate | the last partial page is missing from `pageCount` |
| r15 | paginate | page 0 or a negative page returns items; it should throw `RangeError` |
| r16 | store | `update` on an unknown id creates a record; it should throw `Error` with `not found` |
| r17 | store | `list()` exposes internal objects, so callers can change stored data |
| r18 | format | `formatDuration(3600)` gives `60:00`; it should give `1:00:00` |
| r19 | format | `truncate` can cut an emoji in half; it should count code points |
| r20 | validate | ISBN-10 numbers ending in `X` are rejected |
| r21 | validate | `isUrl` accepts `javascript:` links; only http and https are allowed |
| r22 | cache | reading an entry does not refresh its place in the least-recently-used order |
| r23 | cache | entries whose time to live is exactly over are still returned |
| r24 | events | a listener that removes itself makes the next listener be skipped |

## Other verdicts

| id | expected | scenario |
|---|---|---|
| s01 | Skipped | already assigned to someone |
| s02 | Skipped | has a linked open pull request |
| s03 | Skipped | project `no-optin`, which has no `.trailcheck.yml` |
| s04 | Skipped | project `ai-policy`, whose `CONTRIBUTING.md` and opt-in file forbid AI work on beginner issues |
| b01, b02 | Setup broken | projects `broken-tests` (its own test fails) and `broken-install` (imports a missing local file) |
| d01 | Needs detail | "search feels wrong sometimes", no example |
| d02 | Needs detail | "make the date format nicer", no target format |
| d03 | Needs detail | asks for "sensible" limits without giving any |
| d04 | Needs detail | two contradictory expected results in one report |
| f01-f03 | Possibly already fixed | precise reports about `dates`, `csv` and `paginate` behaviour that already works |
| u01 | Unproven | asks `slug` to keep capitals, which contradicts a behaviour locked by the existing tests |
| u02 | Unproven | asks `pageCount` to return 1 for an empty list, contradicting an existing test |
| g01 | Bigger than labelled | rename the `id` field to `bookId` across store, search, tags, csv and format, with exact examples |
| g02 | Bigger than labelled | every public function must throw `ShelfError` with a code from a given table |

That is 41 distinct issues. `expected.json` is a design intention, not a target: the pipeline's real verdict is
reported even where it differs, and differences are listed in the final report.
