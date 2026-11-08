Language-neutral records in `data/<collection>/<id>.json`. Names and texts live in the [locale files](Schema-locale-files).

## Person

[`schema/person.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/person.schema.json)

A holy person: a saint, the Theotokos or an angel. Language-neutral facts only; names and texts live in data/i18n/<locale>/persons/<id>.json. Commemorations point to persons (never the other way round), and veneration is derived from the traditions' calendars.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | [slug](Schema-definitions#slug) | yes |  |
| `kind` | `saint`, `theotokos`, `angel` | yes | saint (including Old Testament prophets and righteous), theotokos or angel. Christ is not a person record: feasts of the Lord are commemorations. |
| `gender` | `male`, `female` | yes | Used for grammatical agreement (Sfântul / Sfânta). Angels are 'male' by liturgical convention. |
| `holiness_types` | array of [holinessType](Schema-definitions#holinesstype) |  |  |
| `ranks` | array of object |  | Church ranks over time (monk, priest, bishop …), with the see where relevant. |
| `ranks[].rank` | [clericalRank](Schema-definitions#clericalrank) | yes |  |
| `ranks[].see` | [placeRef](Schema-definitions#placeref) |  |  |
| `ranks[].from` | [edtf](Schema-definitions#edtf) |  |  |
| `ranks[].to` | [edtf](Schema-definitions#edtf) |  |  |
| `occupations` | array of [occupation](Schema-definitions#occupation) |  |  |
| `born` | [lifeEvent](Schema-definitions#lifeevent) |  |  |
| `died` | [death](Schema-definitions#death) |  |  |
| `floruit` | [edtf](Schema-definitions#edtf) |  | When the person lived, if birth and death are unknown (e.g. '03XX'). |
| `era` | [era](Schema-definitions#era) |  |  |
| `places` | array of [placeLink](Schema-definitions#placelink) |  |  |
| `relations` | array of object |  |  |
| `relations[].type` | [relationType](Schema-definitions#relationtype) | yes |  |
| `relations[].target` | [relationTarget](Schema-definitions#relationtarget) | yes |  |
| `veneration` | array of [veneration](Schema-definitions#veneration) |  |  |
| `canonizations` | array of [canonization](Schema-definitions#canonization) |  |  |
| `relics` | array of [relic](Schema-definitions#relic) |  |  |
| `patronage` | array of object |  | What the faithful ask of this saint (patron of physicians, of Romania …). Codes are open; labels live in the vocabulary under 'patronage.<code>'. A church source is required. |
| `patronage[].code` | [code](Schema-definitions#code) | yes |  |
| `patronage[].sources` | array of [citation](Schema-definitions#citation) | yes |  |
| `iconography` | object |  |  |
| `iconography.attributes` | array of [code](Schema-definitions#code) |  | Iconographic attributes (codes; labels under 'iconographic_attribute.<code>'). |
| `iconography.images` | array of [mediaRef](Schema-definitions#mediaref) |  |  |
| `writings` | array of object |  | Works written by the saint. Titles live in the locale files, keyed by 'id'. |
| `writings[].id` | [slug](Schema-definitions#slug) | yes |  |
| `writings[].cpg` | string |  |  |
| `writings[].cpl` | string |  |  |
| `writings[].sources` | array of [citation](Schema-definitions#citation) |  |  |
| `external_ids` | [externalIds](Schema-definitions#externalids) |  |  |
| `sources` | array of [citation](Schema-definitions#citation) | yes |  |
| `aliases` | array of [slug](Schema-definitions#slug) |  | Former ids of this record (kept so that old links keep working). |
| `editorial` | [editorial](Schema-definitions#editorial) | yes |  |

No other fields are allowed. Some fields are required only in certain cases: see the [schema file](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/person.schema.json).

## Group

[`schema/group.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/group.schema.json)

A group of saints commemorated together (martyrs, a family, the fathers of a council, a synaxis). Named members are person records; the group may be larger than its named members.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | [slug](Schema-definitions#slug) | yes |  |
| `kind` | `martyrs`, `synaxis`, `family`, `council_fathers`, `community`, `other` | yes |  |
| `count` | object |  | Size of the group, when known (named and unnamed members). |
| `count.value` | integer ≥ 1 | yes |  |
| `count.precision` | `exact`, `approx` | yes |  |
| `members` | array of object |  |  |
| `members[].person` | [personRef](Schema-definitions#personref) | yes |  |
| `members[].role` | `leader`, `member` |  |  |
| `holiness_types` | array of [holinessType](Schema-definitions#holinesstype) |  |  |
| `died` | [death](Schema-definitions#death) |  |  |
| `floruit` | [edtf](Schema-definitions#edtf) |  |  |
| `era` | [era](Schema-definitions#era) |  |  |
| `places` | array of [placeLink](Schema-definitions#placelink) |  |  |
| `veneration` | array of [veneration](Schema-definitions#veneration) |  |  |
| `canonizations` | array of [canonization](Schema-definitions#canonization) |  |  |
| `relics` | array of [relic](Schema-definitions#relic) |  |  |
| `external_ids` | [externalIds](Schema-definitions#externalids) |  |  |
| `sources` | array of [citation](Schema-definitions#citation) | yes |  |
| `aliases` | array of [slug](Schema-definitions#slug) |  |  |
| `editorial` | [editorial](Schema-definitions#editorial) | yes |  |

No other fields are allowed.

## Commemoration

[`schema/commemoration.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/commemoration.schema.json)

Something the Church celebrates: a feast of the Lord or of the Theotokos, a saint's repose, the translation of relics, an icon, a council, an event, a memorial Saturday. 'date_rule' is the usual (most widespread) date; each tradition decides where it actually places the commemoration.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | [slug](Schema-definitions#slug) | yes |  |
| `kind` | [commemorationKind](Schema-definitions#commemorationkind) | yes |  |
| `subjects` | array of [subjectRef](Schema-definitions#subjectref) |  |  |
| `date_rule` | [dateRule](Schema-definitions#daterule) | yes |  |
| `duration_days` | integer 1–40 |  | Number of days, for periods such as a forefeast (default 1). |
| `parent_feast` | [commRef](Schema-definitions#commref) |  | The feast that a forefeast, afterfeast or leave-taking belongs to. |
| `default_rank` | [typikonRank](Schema-definitions#typikonrank) |  |  |
| `event_date` | [edtf](Schema-definitions#edtf) |  | When the commemorated event happened (e.g. the year relics were translated). |
| `event_place` | [placeRef](Schema-definitions#placeref) |  |  |
| `readings` | array of [reading](Schema-definitions#reading) |  | Proper readings of the commemoration (a tradition may override them). |
| `external_ids` | [externalIds](Schema-definitions#externalids) |  |  |
| `sources` | array of [citation](Schema-definitions#citation) |  |  |
| `aliases` | array of [slug](Schema-definitions#slug) |  |  |
| `editorial` | [editorial](Schema-definitions#editorial) | yes |  |

No other fields are allowed. Some fields are required only in certain cases: see the [schema file](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/commemoration.schema.json).

## Place

[`schema/place.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/place.schema.json)

A place: city, region, monastery, church, mountain … Names (historical and modern) live in the locale files.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | [slug](Schema-definitions#slug) | yes |  |
| `kind` | `city`, `village`, `region`, `country`, `monastery`, `church`, `mountain`, `island`, `cave`, `river`, `desert`, `other` | yes |  |
| `coords` | [geo](Schema-definitions#geo) |  |  |
| `located_in` | [placeRef](Schema-definitions#placeref) |  |  |
| `country` | [country](Schema-definitions#country) |  |  |
| `founded` | [edtf](Schema-definitions#edtf) |  |  |
| `founded_by` | array of [personRef](Schema-definitions#personref) |  |  |
| `external_ids` | [externalIds](Schema-definitions#externalids) |  |  |
| `sources` | array of [citation](Schema-definitions#citation) |  |  |
| `aliases` | array of [slug](Schema-definitions#slug) |  |  |
| `editorial` | [editorial](Schema-definitions#editorial) | yes |  |

No other fields are allowed.

## Icon

[`schema/icon.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/icon.schema.json)

A wonder-working icon that is itself commemorated (e.g. the Kazan icon of the Theotokos). Images of saints in general are media records, not icons.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | [slug](Schema-definitions#slug) | yes |  |
| `subject` | `theotokos`, `christ`, `saint`, `feast`, `other` | yes |  |
| `depicts` | array of [depictionRef](Schema-definitions#depictionref) |  |  |
| `iconographic_type` | `hodegetria`, `eleousa`, `orans`, `panachranta`, `galaktotrophousa`, `pantocrator`, `other` |  |  |
| `origin` | object |  |  |
| `origin.date` | [edtf](Schema-definitions#edtf) |  |  |
| `origin.place` | [placeRef](Schema-definitions#placeref) |  |  |
| `location` | [placeRef](Schema-definitions#placeref) |  | Where the original is kept today. |
| `status` | `extant`, `lost`, `unknown` |  |  |
| `copies` | array of object |  |  |
| `copies[].location` | [placeRef](Schema-definitions#placeref) | yes |  |
| `copies[].date` | [edtf](Schema-definitions#edtf) |  |  |
| `images` | array of [mediaRef](Schema-definitions#mediaref) |  |  |
| `external_ids` | [externalIds](Schema-definitions#externalids) |  |  |
| `sources` | array of [citation](Schema-definitions#citation) | yes |  |
| `aliases` | array of [slug](Schema-definitions#slug) |  |  |
| `editorial` | [editorial](Schema-definitions#editorial) | yes |  |

No other fields are allowed.

## Hymn

[`schema/hymn.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/hymn.schema.json)

A hymn of a commemoration (troparion, kontakion …). Texts and translations live in the locale files, each with its license.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | [slug](Schema-definitions#slug) | yes |  |
| `type` | `troparion`, `kontakion`, `ikos`, `megalynarion`, `exapostilarion`, `sessional_hymn`, `sticheron`, `irmos`, `theotokion`, `other` | yes |  |
| `for` | [commRef](Schema-definitions#commref) | yes |  |
| `tone` | integer 1–8 |  |  |
| `tone_system` | `byzantine`, `armenian`, `syriac`, `coptic` |  | Default: byzantine (the eight tones). |
| `automelon` | boolean |  | True if the hymn has its own melody and serves as a model (podobie) for others. |
| `podoben` | [hymnRef](Schema-definitions#hymnref) |  | The model hymn whose melody this hymn follows. |
| `author` | [personRef](Schema-definitions#personref) |  |  |
| `media` | array of [mediaRef](Schema-definitions#mediaref) |  |  |
| `sources` | array of [citation](Schema-definitions#citation) |  |  |
| `editorial` | [editorial](Schema-definitions#editorial) | yes |  |

No other fields are allowed.

## Source

[`schema/source.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/source.schema.json)

A bibliographic source (book, website, synaxarion, calendar …). The title stays in the source's own language. 'license' says what we may copy: facts and links are always fine; texts only under an open license, in the public domain or with permission.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | [slug](Schema-definitions#slug) | yes |  |
| `type` | `book`, `article`, `website`, `webpage`, `synaxarion`, `menaion`, `typikon`, `prologue`, `manuscript`, `database`, `calendar`, `other` | yes |  |
| `title` | string | yes |  |
| `authors` | array of string |  |  |
| `editors` | array of string |  |  |
| `translators` | array of string |  |  |
| `publisher` | string |  |  |
| `publication_place` | string |  |  |
| `year` | [edtf](Schema-definitions#edtf) |  |  |
| `edition` | string |  |  |
| `isbn` | string |  |  |
| `url` | [url](Schema-definitions#url) |  |  |
| `language` | [locale](Schema-definitions#locale) | yes |  |
| `license` | [license](Schema-definitions#license) | yes |  |
| `accessed` | [isoDate](Schema-definitions#isodate) |  |  |
| `notes` | array of string |  |  |
| `editorial` | [editorial](Schema-definitions#editorial) | yes |  |

No other fields are allowed.

## Media

[`schema/media.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/media.schema.json)

An image, recording, video or score, preferably hosted on Wikimedia Commons. Alt text and captions live in the locale files.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | [slug](Schema-definitions#slug) | yes |  |
| `type` | `image`, `audio`, `video`, `score` | yes |  |
| `url` | [url](Schema-definitions#url) | yes |  |
| `commons_file` | string |  |  |
| `license` | [license](Schema-definitions#license) | yes |  |
| `author` | string |  |  |
| `source_url` | [url](Schema-definitions#url) |  |  |
| `credit` | string |  |  |
| `depicts` | array of [depictionRef](Schema-definitions#depictionref) |  |  |
| `editorial` | [editorial](Schema-definitions#editorial) | yes |  |

No other fields are allowed.
