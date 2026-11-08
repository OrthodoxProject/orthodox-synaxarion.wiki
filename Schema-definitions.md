Building blocks that the schemas refer to. Types link here; codes link to their labels in the [vocabulary](Vocabulary).

## Common definitions

[`schema/common/defs.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/common/defs.schema.json)

Shared building blocks used by every orthodox-synaxarion schema. Custom formats (edtf, bible-ref, month-day, date, uri) are checked by tools/validate.ts; the patterns here are a looser first pass for editors.

### slug

Stable ASCII identifier: lowercase letters, digits and single hyphens; a double hyphen separates a sub-part (e.g. 'nicholas-of-myra--translation-of-relics'). Never change a published id; add the old one to 'aliases' instead.

Type: string matching `^[a-z0-9]+(?:-{1,2}[a-z0-9]+)*$`

### traditionId

Id of a tradition, i.e. a folder in data/traditions/.

Type: [slug](Schema-definitions#slug)

### code

Open vocabulary code (snake_case), labelled in data/i18n/<locale>/vocab.json. Record ids use hyphens; codes use underscores, like the enum values.

Type: string matching `^[a-z][a-z0-9]*(?:_[a-z0-9]+)*$`

### locale

BCP 47 language tag: language, optional script, region and variants. Examples: ro, en, sr-Cyrl, el-polyton, ro-MD, grc, cu, cop, mul.

Type: string matching `^[a-z]{2,3}(?:-[A-Z][a-z]{3})?(?:-(?:[A-Z]{2}|[0-9]{3}))?(?:-[a-z0-9]{5,8})*$`

### personRef

Reference to data/persons/<id>.json.

Type: string matching `^person:[a-z0-9]+(?:-{1,2}[a-z0-9]+)*$`

### groupRef

Reference to data/groups/<id>.json.

Type: string matching `^group:[a-z0-9]+(?:-{1,2}[a-z0-9]+)*$`

### commRef

Reference to data/commemorations/<id>.json.

Type: string matching `^comm:[a-z0-9]+(?:-{1,2}[a-z0-9]+)*$`

### placeRef

Reference to data/places/<id>.json.

Type: string matching `^place:[a-z0-9]+(?:-{1,2}[a-z0-9]+)*$`

### iconRef

Reference to data/icons/<id>.json.

Type: string matching `^icon:[a-z0-9]+(?:-{1,2}[a-z0-9]+)*$`

### hymnRef

Reference to data/hymns/<id>.json.

Type: string matching `^hymn:[a-z0-9]+(?:-{1,2}[a-z0-9]+)*$`

### sourceRef

Reference to data/sources/<id>.json.

Type: string matching `^src:[a-z0-9]+(?:-{1,2}[a-z0-9]+)*$`

### mediaRef

Reference to data/media/<id>.json.

Type: string matching `^media:[a-z0-9]+(?:-{1,2}[a-z0-9]+)*$`

### subjectRef

What a commemoration is about: a person, a group, an icon or a place.

Type: string matching `^(?:person|group|icon|place):[a-z0-9]+(?:-{1,2}[a-z0-9]+)*$`

### relationTarget

Target of a relation: a person or a group.

Type: string matching `^(?:person|group):[a-z0-9]+(?:-{1,2}[a-z0-9]+)*$`

### depictionRef

What an icon or an image depicts: a person, a group or a commemoration (feast).

Type: string matching `^(?:person|group|comm):[a-z0-9]+(?:-{1,2}[a-z0-9]+)*$`

### edtf

Date in the Extended Date/Time Format (ISO 8601-2) subset: 1053-11-07, 0968~ (approximate), 1053? (uncertain), 03XX (4th century), 196X, [1714,1716] (one of), {1714,1716} (all of), 1688/1714 (interval), ../1053 (open start). Negative years are BC (astronomical numbering).

Type: string (edtf) matching `^[-0-9X?~%./,\[\]{}]+$`

### isoDate

Calendar date YYYY-MM-DD (Gregorian, proleptic).

Type: string (date)

### url

Absolute http(s) URL.

Type: string (uri) matching `^https?://`

### monthDay

Church (Menaion) date MM-DD. Month 13 exists only in the Coptic and Ethiopian calendars.

Type: string (month-day) matching `^(?:0[1-9]|1[0-3])-(?:0[1-9]|[12][0-9]|3[01])$`

### bibleBook

USFM book code. Psalms are numbered after the Septuagint unless the reading says otherwise.

Values: `GEN`, `EXO`, `LEV`, `NUM`, `DEU`, `JOS`, `JDG`, `RUT`, `1SA`, `2SA`, `1KI`, `2KI`, `1CH`, `2CH`, `EZR`, `NEH`, `EST`, `JOB`, `PSA`, `PRO`, `ECC`, `SNG`, `ISA`, `JER`, `LAM`, `EZK`, `DAN`, `HOS`, `JOL`, `AMO`, `OBA`, `JON`, `MIC`, `NAM`, `HAB`, `ZEP`, `HAG`, `ZEC`, `MAL`, `TOB`, `JDT`, `ESG`, `WIS`, `SIR`, `BAR`, `LJE`, `S3Y`, `SUS`, `BEL`, `1MA`, `2MA`, `3MA`, `4MA`, `1ES`, `2ES`, `MAN`, `PS2`, `MAT`, `MRK`, `LUK`, `JHN`, `ACT`, `ROM`, `1CO`, `2CO`, `GAL`, `EPH`, `PHP`, `COL`, `1TH`, `2TH`, `1TI`, `2TI`, `TIT`, `PHM`, `HEB`, `JAS`, `1PE`, `2PE`, `1JN`, `2JN`, `3JN`, `JUD`, `REV`

Labels: [bible_book](Vocabulary#bible_book)

### bibleRef

Bible reference: USFM book code, then chapter:verse ranges. Use ', ' for more verses in the same chapter and '; ' for a new chapter. Examples: 'LUK 8:16-21', 'GAL 5:22-26; 6:1-2', 'JHN 15:17-16:2'.

Type: string (bible-ref) matching `^[1-4]?[A-Z0-9]{2,3} [0-9]`

### country

ISO 3166-1 alpha-2 code of the present-day country.

Type: string matching `^[A-Z]{2}$`

### geo

WGS 84 coordinates.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `lat` | number -90–90 | yes |  |
| `lon` | number -180–180 | yes |  |

### license

SPDX identifier, or a LicenseRef for public domain, explicit permission, all rights reserved or unknown.

Values: `CC0-1.0`, `CC-BY-4.0`, `CC-BY-SA-4.0`, `CC-BY-SA-3.0`, `GFDL-1.3-or-later`, `MIT`, `LicenseRef-PublicDomain`, `LicenseRef-Permission`, `LicenseRef-AllRightsReserved`, `LicenseRef-Unknown`

### weekday

Values: `monday`, `tuesday`, `wednesday`, `thursday`, `friday`, `saturday`, `sunday`

Labels: [weekday](Vocabulary#weekday)

### calendarStyle

julian = old style; revised_julian = new style (Milanković), equal to the Gregorian calendar until 2800.

Values: `julian`, `revised_julian`, `gregorian`, `coptic`, `ethiopian`

Labels: [calendar_style](Vocabulary#calendar_style)

### paschalion

Values: `julian`, `gregorian`

### holinessType

Kind of holiness (chipul sfințeniei).

Values: `apostle`, `equal_to_apostles`, `evangelist`, `prophet`, `forefather`, `righteous`, `martyr`, `great_martyr`, `hieromartyr`, `venerable`, `venerable_martyr`, `confessor`, `hierarch`, `unmercenary`, `fool_for_christ`, `passion_bearer`, `new_martyr`, `stylite`, `hermit`, `recluse`, `wonderworker`, `myrrhbearer`, `right_believing`, `virgin`, `archangel`

Labels: [holiness_type](Vocabulary#holiness_type)

### clericalRank

Values: `layman`, `reader`, `subdeacon`, `deacon`, `archdeacon`, `priest`, `monk`, `nun`, `schemamonk`, `schemanun`, `hierodeacon`, `hieromonk`, `abbot`, `abbess`, `archimandrite`, `bishop`, `archbishop`, `metropolitan`, `patriarch`, `pope`, `catholicos`

Labels: [clerical_rank](Vocabulary#clerical_rank)

### era

Values: `old_testament`, `new_testament`, `early_church`, `ecumenical_councils`, `byzantine`, `post_byzantine`, `modern`

Labels: [era](Vocabulary#era)

### placeRole

Values: `birth`, `education`, `ministry`, `ascetic_life`, `martyrdom`, `death`, `burial`, `exile`, `founded`, `pilgrimage`, `other`

Labels: [place_role](Vocabulary#place_role)

### relationType

Directed relation from the record that holds it to 'target'. Inverse relations (parent_of, teacher_of …) are derived, never stored.

Values: `child_of`, `sibling_of`, `spouse_of`, `relative_of`, `disciple_of`, `spiritual_child_of`, `ordained_by`, `successor_of`, `companion_of`, `biographer_of`

Labels: [relation_type](Vocabulary#relation_type)

### deathManner

Values: `natural`, `martyrdom`, `beheaded`, `burned`, `drowned`, `crucified`, `stoned`, `hanged`, `shot`, `died_in_prison`, `died_in_exile`, `unknown`

Labels: [death_manner](Vocabulary#death_manner)

### relicPart

Values: `whole`, `head`, `hand`, `fragment`, `unknown`

Labels: [relic_part](Vocabulary#relic_part)

### venerationStatus

Values: `immemorial`, `canonized`, `local`

Labels: [veneration_status](Vocabulary#veneration_status)

### scope

Values: `general`, `local`, `eparchial`

Labels: [scope](Vocabulary#scope)

### commemorationKind

Values: `feast_of_the_lord`, `feast_of_theotokos`, `feast_of_cross`, `angels`, `repose`, `relics_translation`, `relics_finding`, `glorification`, `synaxis`, `icon`, `council`, `event`, `memorial_saturday`, `forefeast`, `afterfeast`, `leavetaking`, `sunday`

Labels: [commemoration_kind](Vocabulary#commemoration_kind)

### typikonRank

Universal rank of a service; each tradition maps its own symbols onto it.

Values: `feast_of_feasts`, `great_feast`, `vigil`, `polyeleos`, `doxology`, `six_stichera`, `simple`

Labels: [typikon_rank](Vocabulary#typikon_rank)

### fastingLevel

Values: `fast_free`, `no_fast`, `no_meat`, `fish`, `roe`, `oil_wine`, `strict`, `xerophagy`, `total`

Labels: [fasting_level](Vocabulary#fasting_level)

### period

Liturgical periods used in transfer conditions.

Values: `great_lent`, `holy_week`, `pascha`, `bright_week`, `cheesefare_week`, `triodion`, `pentecostarion`

### editorialStatus

Values: `draft`, `review`, `approved`

### confidence

Values: `low`, `medium`, `high`

### citation

Pointer to a source record, optionally to a precise page or URL inside it.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `source` | [sourceRef](Schema-definitions#sourceref) | yes |  |
| `url` | [url](Schema-definitions#url) |  |  |
| `locator` | string |  | Page, chapter, paragraph … |
| `accessed` | [isoDate](Schema-definitions#isodate) |  |  |

### lifeEvent

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | [edtf](Schema-definitions#edtf) |  |  |
| `calendar` | [calendarStyle](Schema-definitions#calendarstyle) |  |  |
| `place` | [placeRef](Schema-definitions#placeref) |  |  |

### death

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | [edtf](Schema-definitions#edtf) |  |  |
| `calendar` | [calendarStyle](Schema-definitions#calendarstyle) |  |  |
| `place` | [placeRef](Schema-definitions#placeref) |  |  |
| `manner` | [deathManner](Schema-definitions#deathmanner) |  |  |

### editorial

Editorial state of the record. Notes are for maintainers and are never published.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | [editorialStatus](Schema-definitions#editorialstatus) | yes |  |
| `confidence` | [confidence](Schema-definitions#confidence) |  |  |
| `reviewed_by` | array of string |  |  |
| `reviewed_at` | [isoDate](Schema-definitions#isodate) |  |  |
| `notes` | array of string |  |  |

### externalIds

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `wikidata` | string |  |  |
| `oca` | string |  | Id in oca.org/saints/lives URLs. |
| `goarch` | string |  |  |
| `azbyka` | string |  |  |
| `drevo` | string |  |  |
| `saint_gr` | string |  |  |
| `pravoslavie_ru` | string |  |  |
| `orthodoxwiki_en` | string |  |  |
| `orthodoxwiki_ro` | string |  |  |
| `doxologia` | string |  |  |
| `crestinortodox` | string |  |  |
| `copticchurch` | string |  | Coptic Synaxarium anchor, e.g. '1_7#1'. |
| `bhg` | array of string |  |  |
| `cpg` | array of string |  |  |
| `cpl` | array of string |  |  |
| `upstream` | array of object |  | Entries in nikolareljin/orthodox-calendar that have no stable id. |
| `upstream[].dataset` | string | yes |  |
| `upstream[].month_day` | [monthDay](Schema-definitions#monthday) | yes |  |
| `upstream[].title` | string | yes |  |
| `other` | array of object |  |  |
| `other[].scheme` | string | yes |  |
| `other[].id` | string | yes |  |
| `other[].url` | [url](Schema-definitions#url) |  |  |

### veneration

Explicit veneration details for one tradition. Veneration is also derived automatically from the traditions' calendars; add an entry only for details (status, scope) or for veneration without a calendar day.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `tradition` | [traditionId](Schema-definitions#traditionid) | yes |  |
| `status` | [venerationStatus](Schema-definitions#venerationstatus) | yes |  |
| `scope` | [scope](Schema-definitions#scope) |  |  |
| `eparchy` | [placeRef](Schema-definitions#placeref) |  |  |
| `since` | [edtf](Schema-definitions#edtf) |  |  |

### canonization

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `tradition` | [traditionId](Schema-definitions#traditionid) | yes |  |
| `date` | [edtf](Schema-definitions#edtf) | yes |  |
| `scope` | [scope](Schema-definitions#scope) | yes |  |
| `sources` | array of [citation](Schema-definitions#citation) | yes |  |

### relic

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `place` | [placeRef](Schema-definitions#placeref) | yes |  |
| `part` | [relicPart](Schema-definitions#relicpart) | yes |  |
| `since` | [edtf](Schema-definitions#edtf) |  |  |
| `until` | [edtf](Schema-definitions#edtf) |  |  |
| `translations` | array of [commRef](Schema-definitions#commref) |  |  |

### placeLink

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `place` | [placeRef](Schema-definitions#placeref) | yes |  |
| `role` | [placeRole](Schema-definitions#placerole) | yes |  |
| `from` | [edtf](Schema-definitions#edtf) |  |  |
| `to` | [edtf](Schema-definitions#edtf) |  |  |

### occupation

Secular office or occupation (prince, soldier, physician, notary …). Codes are open; labels live in the vocabulary under 'occupation.<code>'.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `code` | [code](Schema-definitions#code) | yes |  |
| `place` | [placeRef](Schema-definitions#placeref) |  |  |
| `from` | [edtf](Schema-definitions#edtf) |  |  |
| `to` | [edtf](Schema-definitions#edtf) |  |  |

Labels: [occupation](Vocabulary#occupation)

### reading

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `service` | `liturgy`, `matins`, `vespers`, `hours`, `other` | yes |  |
| `role` | `apostle`, `gospel`, `paremia`, `other` | yes |  |
| `ref` | [bibleRef](Schema-definitions#bibleref) | yes |  |
| `pericope` | integer ≥ 1 |  |  |
| `of` | `day`, `commemoration` |  | Reading of the day (ordinary cycle) or of the commemoration. |

### dateRule

When a commemoration falls. See docs/SCHEMA.md for the meaning of each rule type.

One of: [ruleFixed](Schema-definitions#rulefixed), [rulePascha](Schema-definitions#rulepascha), [rulePentecostSunday](Schema-definitions#rulepentecostsunday), [ruleWeekdayBefore](Schema-definitions#ruleweekdaybefore), [ruleWeekdayAfter](Schema-definitions#ruleweekdayafter), [ruleWeekdayInRange](Schema-definitions#ruleweekdayinrange), [ruleMonthly](Schema-definitions#rulemonthly), [ruleUnspecified](Schema-definitions#ruleunspecified)

### ruleFixed

Fixed church date. Without 'calendar' the date is read in the tradition's own calendar style (the Menaion date).

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `fixed` | yes |  |
| `month` | integer 1–13 | yes |  |
| `day` | integer 1–31 | yes |  |
| `calendar` | `coptic`, `ethiopian` |  |  |
| `non_leap` | object |  | Where a 29 February commemoration goes in common years. |
| `non_leap.month` | integer 1–12 | yes |  |
| `non_leap.day` | integer 1–31 | yes |  |

### rulePascha

Days from Pascha (0 = Pascha, -8 = Lazarus Saturday, 49 = Pentecost).

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `pascha` | yes |  |
| `offset` | integer -100–400 | yes |  |

### rulePentecostSunday

The n-th Sunday after Pentecost (1 = Sunday of All Saints).

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `pentecost_sunday` | yes |  |
| `n` | integer 1–40 | yes |  |

### anchor

Reference point of a relative rule: a church date, a day relative to Pascha, or another commemoration.

One of: [monthDay](Schema-definitions#monthday), object, object

### ruleWeekdayBefore

The n-th given weekday before the anchor.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `weekday_before` | yes |  |
| `weekday` | [weekday](Schema-definitions#weekday) | yes |  |
| `anchor` | [anchor](Schema-definitions#anchor) | yes |  |
| `nth` | integer 1–10 |  |  |
| `inclusive` | boolean |  | Whether the anchor day itself counts. |

### ruleWeekdayAfter

The n-th given weekday after the anchor.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `weekday_after` | yes |  |
| `weekday` | [weekday](Schema-definitions#weekday) | yes |  |
| `anchor` | [anchor](Schema-definitions#anchor) | yes |  |
| `nth` | integer 1–10 |  |  |
| `inclusive` | boolean |  | Whether the anchor day itself counts. |

### ruleWeekdayInRange

The given weekday that falls between two church dates (inclusive), e.g. the Sunday between 18 and 24 December.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `weekday_in_range` | yes |  |
| `weekday` | [weekday](Schema-definitions#weekday) | yes |  |
| `from` | [monthDay](Schema-definitions#monthday) | yes |  |
| `to` | [monthDay](Schema-definitions#monthday) | yes |  |

### ruleMonthly

The same day of every month (Coptic and Ethiopian monthly commemorations).

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `monthly` | yes |  |
| `calendar` | `coptic`, `ethiopian` | yes |  |
| `day` | integer 1–30 | yes |  |

### ruleUnspecified

Rule not known yet. Allowed only in records whose editorial status is 'draft'.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `unspecified` | yes |  |
| `note` | string |  |  |

## Locale file building blocks

[`schema/i18n/common.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/i18n/common.schema.json)

Definitions shared by the locale files in data/i18n/<locale>/. Every text that is shown to a reader lives in these files.

### text

Text in the file's language. Inline Markdown is allowed.

Type: string

### translation

Where the text comes from: 'original' (written in this language), 'human' (human translation) or 'machine' (machine translation). Machine-translated texts are published with a notice that no one has reviewed them, until their status is 'reviewed' or 'approved'.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | `draft`, `machine`, `reviewed`, `approved` | yes |  |
| `method` | `original`, `human`, `machine` | yes |  |
| `from` | [locale](Schema-definitions#locale) |  |  |
| `translators` | array of string |  |  |
| `reviewers` | array of string |  |  |
| `date` | [isoDate](Schema-definitions#isodate) |  |  |

### reference

A reference for readers of this language: either a source record or an inline link (an article on doxologia.ro, a page on oca.org …).

One of: [citation](Schema-definitions#citation), object

### references

Type: array of [reference](Schema-definitions#reference)

### nameForms

Inflected forms, for languages that need them (genitive for titles such as 'Acatistul Sfântului …', vocative for prayers).

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `genitive` | [text](Schema-definitions#text) |  |  |
| `dative` | [text](Schema-definitions#text) |  |  |
| `accusative` | [text](Schema-definitions#text) |  |  |
| `vocative` | [text](Schema-definitions#text) |  |  |

### names

How a record is named in this language. 'display' is the calendar form (with the usual abbreviations); 'full' is the complete liturgical title.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `display` | [text](Schema-definitions#text) | yes |  |
| `full` | [text](Schema-definitions#text) |  |  |
| `short` | [text](Schema-definitions#text) |  |  |
| `variants` | array of [text](Schema-definitions#text) |  | Other names used in this language (other sources, older spellings, popular names). |
| `forms` | [nameForms](Schema-definitions#nameforms) |  |  |

### attributedText

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | [text](Schema-definitions#text) | yes |  |
| `references` | [references](Schema-definitions#references) |  |  |
