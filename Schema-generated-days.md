The days that `npm run generate` computes into `build/days/` and that the website publishes as JSON under `/api/v1/`.

## Generated day

[`schema/build/day.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/build/day.schema.json)

One civil day of one tradition, as written by tools/generate.ts to build/days/<tradition>/<year>/<MM-DD>.json (the yearly file is an array of these).

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | [isoDate](Schema-definitions#isodate) | yes | Civil (Gregorian) date. |
| `weekday` | [weekday](Schema-definitions#weekday) | yes |  |
| `tradition` | [traditionId](Schema-definitions#traditionid) | yes |  |
| `church_calendar` | [calendarStyle](Schema-definitions#calendarstyle) | yes | Calendar in which church_date is expressed on this day (the old style before a tradition's calendar reform). |
| `church_date` | string | yes | Menaion date (or Coptic / Ethiopian date) of the day, MM-DD. |
| `julian_date` | string | yes | The same day in the Julian calendar (old style). |
| `pascha_offset` | integer | yes | Days from Pascha of the civil year (negative before it). |
| `lines` | array of object | yes |  |
| `lines[].commemorations` | array of [commRef](Schema-definitions#commref) | yes |  |
| `lines[].symbol` | [slug](Schema-definitions#slug) |  |  |
| `lines[].rank` | [typikonRank](Schema-definitions#typikonrank) |  |  |
| `lines[].transferred_from` | [isoDate](Schema-definitions#isodate) |  |  |
| `ongoing` | array of object |  | Periods in progress, e.g. day 3 of the 5 days of a forefeast. |
| `ongoing[].commemoration` | [commRef](Schema-definitions#commref) | yes |  |
| `ongoing[].day` | integer ≥ 2 | yes |  |
| `ongoing[].of` | integer ≥ 2 | yes |  |
| `tone` | integer 1–8 |  |  |
| `eothinon` | integer 1–11 |  |  |
| `fasting` | [fastingLevel](Schema-definitions#fastinglevel) |  |  |
| `readings` | array of [reading](Schema-definitions#reading) |  |  |
| `sunday_after_pentecost` | integer 1–40 |  |  |
| `flags` | object |  |  |
| `flags.public_holiday` | boolean |  |  |
| `flags.aliturgical` | boolean |  |  |
| `flags.weddings_allowed` | boolean |  |  |
| `observances` | array of [slug](Schema-definitions#slug) |  |  |
| `notes` | array of string |  |  |
| `official` | `true` |  | Present when facts from the tradition's official calendar (overrides) were applied to this day. |

No other fields are allowed.
