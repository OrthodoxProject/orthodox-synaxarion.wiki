Each tradition's calendar in `data/traditions/<id>/`: the tradition itself, the fixed days (Menaion), the movable cycle, observances and yearly overrides taken from the official calendar.

## Tradition

[`schema/tradition/tradition.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/tradition/tradition.schema.json)

A local Church or calendar tradition (data/traditions/<id>/tradition.json): its calendar, Paschalion, typikon conventions and the legend of its calendar symbols. Names live in data/i18n/<locale>/traditions/<id>.json.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | [traditionId](Schema-definitions#traditionid) | yes |  |
| `family` | `eastern_orthodox`, `oriental_orthodox`, `church_of_the_east` | yes |  |
| `parent` | [traditionId](Schema-definitions#traditionid) |  | Mother Church of a metropolis or of an autonomous Church (e.g. moldova-bessarabia → romanian). It says to which Church the tradition belongs, not which calendar it keeps (see calendar_from). |
| `status` | `autocephalous`, `autonomous`, `self_governing`, `other` |  |  |
| `calendar_from` | [traditionId](Schema-definitions#traditionid) |  | Tradition whose calendar this one keeps (e.g. moldova-bessarabia → romanian): its fixed and movable lines, transfers and yearly overrides, followed by this tradition's own lines. An own line replaces the inherited lines of the same commemorations; symbols and official titles that this tradition does not define are the other one's. Observances are not inherited. |
| `calendar_style` | [calendarStyle](Schema-definitions#calendarstyle) | yes |  |
| `calendar_history` | array of object |  | Calendar styles used before the current one. |
| `calendar_history[].style` | [calendarStyle](Schema-definitions#calendarstyle) | yes |  |
| `calendar_history[].until` | [isoDate](Schema-definitions#isodate) | yes | Last civil (Gregorian) date on which this style was used. |
| `paschalion` | [paschalion](Schema-definitions#paschalion) | yes |  |
| `typikon` | [code](Schema-definitions#code) |  | Typikon family (open code). |
| `lectionary` | object |  |  |
| `lectionary.lukan_jump` | boolean |  | Whether the Gospel of Luke starts after the Sunday following the Elevation of the Cross (the Lukan jump). |
| `fasting_model` | `romanian` |  | Built-in fasting model that the calendar generator uses for ordinary days ('romanian': the common Romanian practice). Without it, fasting comes only from overrides/<year>.json. |
| `symbol_legend` | array of object |  | Symbols printed in this tradition's calendar. Entries refer to them by 'key'; labels live in the locale files. |
| `symbol_legend[].key` | [slug](Schema-definitions#slug) | yes |  |
| `symbol_legend[].glyph` | string | yes |  |
| `symbol_legend[].color` | `red`, `black`, `blue` |  |  |
| `symbol_legend[].rank` | [typikonRank](Schema-definitions#typikonrank) |  |  |
| `countries` | array of [country](Schema-definitions#country) |  |  |
| `languages` | array of [locale](Schema-definitions#locale) |  |  |
| `liturgical_languages` | array of [locale](Schema-definitions#locale) |  |  |
| `default_locale` | [locale](Schema-definitions#locale) | yes |  |
| `official_sources` | array of [citation](Schema-definitions#citation) |  |  |
| `external_ids` | [externalIds](Schema-definitions#externalids) |  |  |
| `sources` | array of [citation](Schema-definitions#citation) |  |  |
| `editorial` | [editorial](Schema-definitions#editorial) | yes |  |

No other fields are allowed.

## Calendar line

[`schema/tradition/entry.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/tradition/entry.schema.json)

One line of a tradition's calendar: one or more commemorations printed together (e.g. 'Sf. Cuv. Ioan Casian și Gherman, din Dobrogea'), with the tradition's own symbol and rank. The line's official title lives in the locale file of the tradition, keyed by its first commemoration.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `commemorations` | array of [commRef](Schema-definitions#commref) | yes |  |
| `symbol` | [slug](Schema-definitions#slug) |  | Key of an entry in the tradition's symbol_legend. |
| `rank` | [typikonRank](Schema-definitions#typikonrank) |  |  |
| `readings` | array of [reading](Schema-definitions#reading) |  |  |
| `scope` | [scope](Schema-definitions#scope) |  |  |
| `eparchy` | [placeRef](Schema-definitions#placeref) |  |  |
| `differs_from_default` | boolean |  | Set to true when this tradition intentionally places the commemoration on another day than its default date_rule. |
| `confidence` | [confidence](Schema-definitions#confidence) |  |  |
| `notes` | array of string |  |  |

## Menaion day

[`schema/tradition/menaion-day.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/tradition/menaion-day.schema.json)

Fixed commemorations of one church date in one tradition (data/traditions/<id>/menaion/MM/DD.json), in calendar order. For Coptic and Ethiopian traditions the date is in their own calendar (month 13 included).

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `tradition` | [traditionId](Schema-definitions#traditionid) | yes |  |
| `date` | [monthDay](Schema-definitions#monthday) | yes |  |
| `entries` | array of [Calendar line](Schema-traditions#calendar-line) | yes |  |

No other fields are allowed.

## Movable cycle

[`schema/tradition/movable.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/tradition/movable.schema.json)

Commemorations of one tradition that do not have a fixed church date (Triodion, Pentecostarion, Sundays, memorial Saturdays, monthly commemorations), plus the transfer rules of fixed commemorations (data/traditions/<id>/movable.json).

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `tradition` | [traditionId](Schema-definitions#traditionid) | yes |  |
| `entries` | array of [Calendar line](Schema-traditions#calendar-line) with more fields |  |  |
| `entries[].rule` | [dateRule](Schema-definitions#daterule) |  | The tradition's own rule; when absent, the commemoration's date_rule applies. |
| `transfers` | array of object |  |  |
| `transfers[].commemoration` | [commRef](Schema-definitions#commref) | yes |  |
| `transfers[].when` | object | yes | Condition that triggers the transfer; all given conditions must hold. |
| `transfers[].when.periods` | array of [period](Schema-definitions#period) |  |  |
| `transfers[].when.before_pascha` | boolean |  |  |
| `transfers[].when.coincides_with` | array of [commRef](Schema-definitions#commref) |  |  |
| `transfers[].when.weekdays` | array of [weekday](Schema-definitions#weekday) |  |  |
| `transfers[].to` | object or object or object or object or object | yes | Where the commemoration goes: a day relative to Pascha, a shift in days, the next given weekday, celebrated together with the other feast, or omitted that year. |
| `transfers[].confidence` | [confidence](Schema-definitions#confidence) |  |  |
| `transfers[].sources` | array of [citation](Schema-definitions#citation) |  |  |
| `transfers[].notes` | array of string |  |  |

No other fields are allowed.

## Observances

[`schema/tradition/observances.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/tradition/observances.schema.json)

Non-liturgical days that a tradition's calendar shows: public holidays, national days, church days, anniversaries, special services (data/traditions/<id>/observances.json). Labels live in the locale files of the tradition.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `tradition` | [traditionId](Schema-definitions#traditionid) | yes |  |
| `observances` | array of object | yes |  |
| `observances[].id` | [slug](Schema-definitions#slug) | yes |  |
| `observances[].kind` | `public_holiday`, `national_day`, `church_day`, `anniversary`, `service`, `other` | yes |  |
| `observances[].rule` | [dateRule](Schema-definitions#daterule) | yes |  |
| `observances[].country` | [country](Schema-definitions#country) |  |  |
| `observances[].public_holiday` | boolean |  | Whether the day is a legal day off in 'country'. |
| `observances[].since` | [edtf](Schema-definitions#edtf) |  |  |
| `observances[].until` | [edtf](Schema-definitions#edtf) |  |  |
| `observances[].commemoration` | [commRef](Schema-definitions#commref) |  |  |
| `observances[].sources` | array of [citation](Schema-definitions#citation) |  |  |

No other fields are allowed.

## Yearly overrides

[`schema/tradition/overrides.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/tradition/overrides.schema.json)

Facts taken from a tradition's official calendar for one civil year (data/traditions/<id>/overrides/<year>.json). The calendar engine computes every day; these entries correct or confirm it and are used as golden tests.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `tradition` | [traditionId](Schema-definitions#traditionid) | yes |  |
| `year` | integer 1583–2999 | yes |  |
| `source` | [citation](Schema-definitions#citation) | yes |  |
| `days` | array of object | yes |  |
| `days[].date` | [isoDate](Schema-definitions#isodate) | yes |  |
| `days[].add` | array of [Calendar line](Schema-traditions#calendar-line) |  | Lines added on this day only. |
| `days[].remove` | array of [commRef](Schema-definitions#commref) |  |  |
| `days[].readings` | array of [reading](Schema-definitions#reading) |  |  |
| `days[].fasting` | [fastingLevel](Schema-definitions#fastinglevel) |  |  |
| `days[].tone` | integer 1–8 |  | Tone (glas) of the week. |
| `days[].eothinon` | integer 1–11 |  | Resurrection Gospel of Sunday Matins (voscresna), 1–11. |
| `days[].sunday_after_pentecost` | integer 1–40 |  | Number in the official name of the Sunday ('Duminica a 24-a după Rusalii'); it follows the Gospel pericope, so it can jump. |
| `days[].flags` | object |  |  |
| `days[].flags.public_holiday` | boolean |  |  |
| `days[].flags.aliturgical` | boolean |  |  |
| `days[].flags.weddings_allowed` | boolean |  |  |
| `days[].notes` | array of string |  |  |

No other fields are allowed.
