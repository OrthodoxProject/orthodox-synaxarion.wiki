Everything a reader sees, one file per language in `data/i18n/<locale>/`, plus long texts in Markdown with YAML front matter.

## Person (locale)

[`schema/i18n/person.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/i18n/person.schema.json)

Names and texts of a person in one language (data/i18n/<locale>/persons/<id>.json). The long life, if any, is the Markdown file <id>.md next to it.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | [slug](Schema-definitions#slug) | yes |  |
| `locale` | [locale](Schema-definitions#locale) | yes |  |
| `names` | [names](Schema-definitions#names) with more fields | yes |  |
| `names.given` | [text](Schema-definitions#text) |  | The baptismal or monastic first name, as used for name days. |
| `names.epithets` | array of [text](Schema-definitions#text) |  |  |
| `names.secular` | [text](Schema-definitions#text) |  | Name before monastic tonsure (e.g. 'Zian Vălean Boca'). |
| `names.monastic` | array of [text](Schema-definitions#text) |  |  |
| `summary` | [text](Schema-definitions#text) |  | One or two sentences. |
| `synaxarion` | [text](Schema-definitions#text) |  | Short life (about 150–300 words). |
| `miracles` | array of [attributedText](Schema-definitions#attributedtext) |  |  |
| `quotes` | array of [attributedText](Schema-definitions#attributedtext) |  |  |
| `iconography_description` | [text](Schema-definitions#text) |  |  |
| `writings` | array of object |  | Titles of the works listed in the person record, keyed by their id. |
| `writings[].id` | [slug](Schema-definitions#slug) | yes |  |
| `writings[].title` | [text](Schema-definitions#text) | yes |  |
| `name_days` | array of [text](Schema-definitions#text) |  | Names (and variants) that celebrate their name day with this saint, in this language and culture. |
| `folk_traditions` | array of [attributedText](Schema-definitions#attributedtext) |  | Popular customs, always shown under the label 'folk tradition'. |
| `references` | [references](Schema-definitions#references) |  |  |
| `translation` | [translation](Schema-definitions#translation) | yes |  |

No other fields are allowed.

## Group (locale)

[`schema/i18n/group.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/i18n/group.schema.json)

Names and texts of a group of saints in one language (data/i18n/<locale>/groups/<id>.json).

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | [slug](Schema-definitions#slug) | yes |  |
| `locale` | [locale](Schema-definitions#locale) | yes |  |
| `names` | [names](Schema-definitions#names) | yes |  |
| `summary` | [text](Schema-definitions#text) |  |  |
| `synaxarion` | [text](Schema-definitions#text) |  |  |
| `references` | [references](Schema-definitions#references) |  |  |
| `translation` | [translation](Schema-definitions#translation) | yes |  |

No other fields are allowed.

## Commemoration (locale)

[`schema/i18n/commemoration.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/i18n/commemoration.schema.json)

Title and texts of a commemoration in one language (data/i18n/<locale>/commemorations/<id>.json). Official titles used by a particular Church live in that tradition's locale file.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | [slug](Schema-definitions#slug) | yes |  |
| `locale` | [locale](Schema-definitions#locale) | yes |  |
| `names` | [names](Schema-definitions#names) with more fields | yes |  |
| `names.folk` | array of [text](Schema-definitions#text) |  | Popular names of the feast (e.g. 'Boboteaza', 'Sânmedru'). |
| `summary` | [text](Schema-definitions#text) |  |  |
| `synaxarion` | [text](Schema-definitions#text) |  |  |
| `folk_traditions` | array of [attributedText](Schema-definitions#attributedtext) |  |  |
| `references` | [references](Schema-definitions#references) |  |  |
| `translation` | [translation](Schema-definitions#translation) | yes |  |

No other fields are allowed.

## Place (locale)

[`schema/i18n/place.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/i18n/place.schema.json)

Names of a place in one language (data/i18n/<locale>/places/<id>.json): the name used in church texts, the modern name and historical names.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | [slug](Schema-definitions#slug) | yes |  |
| `locale` | [locale](Schema-definitions#locale) | yes |  |
| `names` | [names](Schema-definitions#names) with more fields | yes |  |
| `names.modern` | [text](Schema-definitions#text) |  | Present-day name, when it differs (Melitina → Malatya). |
| `names.historical` | array of object |  |  |
| `names.historical[].name` | [text](Schema-definitions#text) | yes |  |
| `names.historical[].from` | [edtf](Schema-definitions#edtf) |  |  |
| `names.historical[].until` | [edtf](Schema-definitions#edtf) |  |  |
| `description` | [text](Schema-definitions#text) |  |  |
| `references` | [references](Schema-definitions#references) |  |  |
| `translation` | [translation](Schema-definitions#translation) | yes |  |

No other fields are allowed.

## Icon (locale)

[`schema/i18n/icon.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/i18n/icon.schema.json)

Names and texts of a wonder-working icon in one language (data/i18n/<locale>/icons/<id>.json).

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | [slug](Schema-definitions#slug) | yes |  |
| `locale` | [locale](Schema-definitions#locale) | yes |  |
| `names` | [names](Schema-definitions#names) | yes |  |
| `summary` | [text](Schema-definitions#text) |  |  |
| `synaxarion` | [text](Schema-definitions#text) |  |  |
| `references` | [references](Schema-definitions#references) |  |  |
| `translation` | [translation](Schema-definitions#translation) | yes |  |

No other fields are allowed.

## Hymn (locale)

[`schema/i18n/hymn.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/i18n/hymn.schema.json)

A hymn in one language (data/i18n/<locale>/hymns/<id>.json). The full text is allowed only with an open license, in the public domain or with permission; otherwise keep the incipit and a reference.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | [slug](Schema-definitions#slug) | yes |  |
| `locale` | [locale](Schema-definitions#locale) | yes |  |
| `incipit` | [text](Schema-definitions#text) |  | First words of the hymn, used to name it. |
| `text` | [text](Schema-definitions#text) |  |  |
| `podoben_incipit` | [text](Schema-definitions#text) |  | Incipit of the model melody in this language (e.g. 'Podobie: Cel ce Te-ai înălțat …'), when there is no hymn record for it. |
| `translation_source` | [reference](Schema-definitions#reference) |  |  |
| `license` | [license](Schema-definitions#license) |  |  |
| `translation` | [translation](Schema-definitions#translation) | yes |  |

No other fields are allowed. Some fields are required only in certain cases: see the [schema file](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/i18n/hymn.schema.json).

## Media (locale)

[`schema/i18n/media.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/i18n/media.schema.json)

Alternative text and caption of a media record in one language (data/i18n/<locale>/media/<id>.json).

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | [slug](Schema-definitions#slug) | yes |  |
| `locale` | [locale](Schema-definitions#locale) | yes |  |
| `alt` | [text](Schema-definitions#text) | yes |  |
| `caption` | [text](Schema-definitions#text) |  |  |
| `translation` | [translation](Schema-definitions#translation) | yes |  |

No other fields are allowed.

## Tradition (locale)

[`schema/i18n/tradition.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/i18n/tradition.schema.json)

A tradition's name in one language, plus the official titles of its calendar lines, the labels of its observances and of its symbols (data/i18n/<locale>/traditions/<id>.json). Official titles are quotes: keep them as the Church prints them, only normalizing diacritics.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | [traditionId](Schema-definitions#traditionid) | yes |  |
| `locale` | [locale](Schema-definitions#locale) | yes |  |
| `names` | [names](Schema-definitions#names) | yes |  |
| `official_titles` | map of [text](Schema-definitions#text) |  | Title of each calendar line, keyed by the line's first commemoration. |
| `observances` | map of [text](Schema-definitions#text) |  | Labels of the tradition's observances, keyed by observance id. |
| `symbols` | map of [text](Schema-definitions#text) |  | Labels of the symbol_legend entries, keyed by symbol key. |
| `references` | [references](Schema-definitions#references) |  |  |
| `translation` | [translation](Schema-definitions#translation) | yes |  |

No other fields are allowed.

## Long text (front matter)

[`schema/i18n/text.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/i18n/text.schema.json)

YAML front matter of a Markdown file with a long text (data/i18n/<locale>/<collection>/<id>.md), e.g. the full life of a saint. The body of the file is the text itself.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | [slug](Schema-definitions#slug) | yes |  |
| `locale` | [locale](Schema-definitions#locale) | yes |  |
| `kind` | `life` | yes |  |
| `title` | [text](Schema-definitions#text) |  |  |
| `references` | [references](Schema-definitions#references) |  |  |
| `translation` | [translation](Schema-definitions#translation) | yes |  |

No other fields are allowed.

## Vocabulary

[`schema/i18n/vocab.schema.json`](https://github.com/OrthodoxProject/orthodox-synaxarion/blob/main/schema/i18n/vocab.schema.json)

Labels for every code used in the data, in one language (data/i18n/<locale>/vocab.json). Keys are '<namespace>.<code>' (e.g. 'holiness_type.venerable', 'bible_book.LUK'). A label is a string, or an object with grammatical forms: m.sg, f.sg, m.pl, f.pl, plus an optional abbreviation.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `locale` | [locale](Schema-definitions#locale) | yes |  |
| `labels` | map of string or object | yes |  |

No other fields are allowed.
