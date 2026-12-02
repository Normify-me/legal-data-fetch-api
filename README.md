
<img width="200"  alt="pb_normify_grey" src="https://github.com/user-attachments/assets/b3777e1c-20a3-42e7-a7ff-c8af17c0ca94" />

<img width="200"  alt="pb_normify_white" src="https://github.com/user-attachments/assets/56a453c7-5417-4e73-bc45-857c1a6c9062" />

# Fetch Legal Data by Source API

This endpoint returns `normify_identifier` values for standards that belong to one source, one legal topic, or both. The caller passes `source_code`, an opaque code issued for a source (not the source name), `legal_topic`, or both. At least one of the two is required. The result can be narrowed further by the date of the last change. Set `include_meta_data=true` to also return each match as a law object with `normify_identifier`, `title`, `short_title`, `identifier`, and its last change.

## Endpoint

- **Path**: `/research/api/standards-by-source-name/`
- **Method**: `GET`
- **View**: `StandardsBySourceNameAPIView`
- **Permission**: authenticated user with `users.api_access` (`IsAPIUser`)
- **OpenAPI**: [standards-by-source-name-api.openapi.yaml](../../docs/api/standards-by-source-name-api.openapi.yaml)

## Query Parameters

- `source_code` (required unless `legal_topic` is set): opaque code issued for one source. The source name is not accepted
- `exclude_retracted` (optional): if true, retracted standards are excluded
- `include_meta_data` (optional, default `false`): if true, the response includes `laws`
- `limit` (optional): page size. When omitted, the maximum for this request is used
- `after` (optional): return standards whose `normify_identifier` is greater than this value (results are always ordered by normify_identifier)
- `created_after` (optional): `YYYY-MM-DD`, for example `2026-10-20`. Return standards created on or after that date
- `legal_topic` (required unless `source_code` is set): exact legal topic (Rechtsaspekt), for example `Abfall`. Surrounding whitespace is removed. Without `source_code`, every source is searched. With `source_code`, both filters apply
- `last_change_after` (optional): `YYYY-MM-DD`. Return standards whose last change has a version date on or after that date
- `last_change_in_future` (optional, default `false`): if true, changes with a version date after today also count as the last change

Results are ordered by `normify_identifier`. Follow `next_after` until it is `null` to read every match. A missing `limit` does not return the full list when it is larger than one page.

Supported truthy values for `exclude_retracted`, `include_meta_data`, and `last_change_in_future`:

- `1`
- `true`
- `yes`
- `y`
- `on`

Any other value (or missing parameter) is treated as `false`.

`limit` must be an integer from 1 to the maximum for the request:

- `5000` when `include_meta_data` is false
- `1000` when `include_meta_data` is true

A missing or blank `limit` uses that maximum. A value outside the range returns `400`.

`created_after` The filter keeps standards whose creation time is greater than or equal to that instant, so the whole given day is included. A missing or blank value does not filter by creation time. Any other shape returns `400`.

`last_change_after` is compared with the `version_date` of the standard's changes, so the given day is included. Changes without a version date are ignored:

- With `last_change_in_future=false` (default), the last change is the latest change dated today or earlier. A standard matches when that change is on or after `last_change_after`. Changes scheduled after today are not considered.
- With `last_change_in_future=true`, the last change is the latest change of any date, including future ones. A standard matches when any change is on or after `last_change_after`.

A missing or blank `last_change_after` does not filter by changes. Any form other than `YYYY-MM-DD` returns `400`. `last_change_in_future` also controls which change is returned as `last_change` when `include_meta_data=true`.

## Filtering Rules

If `source_code` is set, it applies:

- the source's API code equals `source_code`

If `exclude_retracted=true`, it additionally applies:

- `retracted = false`

If `created_after` is set, it additionally applies:

- `created >= 00:00 Europe/Paris` on that date

If `legal_topic` is set, it additionally applies:

- the standard's legal topic (`StandardMisc.legal_topic`) equals `legal_topic`. Standards without a legal topic do not match

If `last_change_after` is set, it additionally applies:

- the standard has a change with `version_date >= last_change_after`, and also `version_date <= today` unless `last_change_in_future=true`

All filters are combined. If neither `source_code` nor `legal_topic` is set, the request returns `400`.

An unrecognized `source_code` returns `404`. The response is the same for a source name, a revoked code, and any other unknown value.

## Example Request

```bash
curl -X GET "https://app.normify.me/research/api/standards-by-source-name/?source_code=K3mN9pQ2rS5tU7vW8xYzA&exclude_retracted=true&include_meta_data=true&limit=1000&created_after=2026-10-20" \
  -H "Authorization: Bearer <token>"
```

Standards on the topic `Abfall` from every source whose last change is on or after 2026-06-01, with every change since then:

```bash
curl -X GET "https://app.normify.me/research/api/standards-by-source-name/?legal_topic=Abfall&last_change_after=2026-06-01&include_meta_data=true" \
  -H "Authorization: Bearer <token>"
```

The next page uses `after` from the previous response's `next_after`:

```bash
curl -X GET "https://app.normify.me/research/api/standards-by-source-name/?source_code=K3mN9pQ2rS5tU7vW8xYzA&exclude_retracted=true&include_meta_data=true&limit=1000&after=GhIjKl789012" \
  -H "Authorization: Bearer <token>"
```

## Success Response (`200`)

Without `include_meta_data` (or with any value other than the truthy ones above), `laws` is omitted:

```json
{
  "success": true,
  "data": {
    "source_code": "K3mN9pQ2rS5tU7vW8xYzA",
    "exclude_retracted": true,
    "include_meta_data": false,
    "created_after": null,
    "legal_topic": null,
    "last_change_after": null,
    "last_change_in_future": false,
    "limit": 2,
    "normify_identifiers": [
      "AbCdEf123456",
      "GhIjKl789012"
    ],
    "count": 2,
    "next_after": "GhIjKl789012"
  }
}
```

With `include_meta_data=true`, each law has `last_change` and `text_changes`, the text changes from the date of the last change:

```json
{
  "success": true,
  "data": {
    "source_code": "K3mN9pQ2rS5tU7vW8xYzA",
    "exclude_retracted": true,
    "include_meta_data": true,
    "created_after": "2026-10-20",
    "legal_topic": null,
    "last_change_after": null,
    "last_change_in_future": false,
    "limit": 2,
    "normify_identifiers": [
      "AbCdEf123456",
      "GhIjKl789012"
    ],
    "laws": [
      {
        "normify_identifier": "AbCdEf123456",
        "title": "Gesetz über ...",
        "short_title": "BImSchG",
        "identifier": "BImSchG",
        "first_version_date": "1974-03-15",
        "last_change": {
          "change_note": "Art. 1 des Gesetzes vom ...",
          "effective_date": "2026-09-15",
          "link": "https://www.gesetze-im-internet.de/...",
          "created_by_ai": false,
          "amending_standard": {
            "normify_identifier": "MnOpQr345678",
            "identifier": "ÄndG 2026",
            "title": "Gesetz zur Änderung ...",
            "short_title": "ÄndG 2026"
          },
          "standard_gesetzblatt": null,
          "standard_text": {
            "normify_identifier": "MnOpQr345678",
            "identifier": "ÄndG 2026",
            "title": "Gesetz zur Änderung ...",
            "short_title": "ÄndG 2026",
            "document_level": "Art. 1",
            "document_level_description": "Article"
          }
        },
        "text_changes": [
          {
            "document_level_description": "Full text",
            "document_level": "1",
            "version_date": "2026-09-15",
            "previous_version_date": "2025-03-01",
            "change_description": "§ 5 Abs. 1 wurde um ... ergänzt.",
            "unchanged": false,
            "created_by_ai": true
          }
        ]
      },
      {
        "normify_identifier": "GhIjKl789012",
        "title": "Verordnung über ...",
        "short_title": "4. BImSchV",
        "identifier": "4. BImSchV",
        "first_version_date": null,
        "last_change": null,
        "text_changes": []
      }
    ],
    "count": 2,
    "next_after": null
  }
}
```

With `include_meta_data=true` and `last_change_after`, each law also has `changes`, every change on or after that date, oldest first. `text_changes` then covers the same dates:

```json
{
  "success": true,
  "data": {
    "source_code": null,
    "exclude_retracted": false,
    "include_meta_data": true,
    "created_after": null,
    "legal_topic": "Abfall",
    "last_change_after": "2026-06-01",
    "last_change_in_future": false,
    "limit": 1000,
    "normify_identifiers": [
      "AbCdEf123456"
    ],
    "laws": [
      {
        "normify_identifier": "AbCdEf123456",
        "title": "Gesetz über ...",
        "short_title": "BImSchG",
        "identifier": "BImSchG",
        "first_version_date": "1974-03-15",
        "last_change": {
          "change_note": "Art. 1 des Gesetzes vom ...",
          "effective_date": "2026-09-15",
          "link": "https://www.gesetze-im-internet.de/...",
          "created_by_ai": false,
          "amending_standard": {
            "normify_identifier": "MnOpQr345678",
            "identifier": "ÄndG 2026",
            "title": "Gesetz zur Änderung ...",
            "short_title": "ÄndG 2026"
          },
          "standard_gesetzblatt": null,
          "standard_text": {
            "normify_identifier": "MnOpQr345678",
            "identifier": "ÄndG 2026",
            "title": "Gesetz zur Änderung ...",
            "short_title": "ÄndG 2026",
            "document_level": "Art. 1",
            "document_level_description": "Article"
          }
        },
        "changes": [
          {
            "change_note": "Art. 3 der Verordnung vom ...",
            "effective_date": "2026-06-20",
            "link": "",
            "created_by_ai": true,
            "amending_standard": null,
            "standard_gesetzblatt": {
              "normify_identifier": "StUvWx901234",
              "identifier": "BGBl. 2026 I Nr. 12",
              "title": "Bundesgesetzblatt ...",
              "short_title": "BGBl. 2026 I Nr. 12"
            },
            "standard_text": null
          },
          {
            "change_note": "Art. 1 des Gesetzes vom ...",
            "effective_date": "2026-09-15",
            "link": "https://www.gesetze-im-internet.de/...",
            "created_by_ai": false,
            "amending_standard": {
              "normify_identifier": "MnOpQr345678",
              "identifier": "ÄndG 2026",
              "title": "Gesetz zur Änderung ...",
              "short_title": "ÄndG 2026"
            },
            "standard_gesetzblatt": null,
            "standard_text": {
              "normify_identifier": "MnOpQr345678",
              "identifier": "ÄndG 2026",
              "title": "Gesetz zur Änderung ...",
              "short_title": "ÄndG 2026",
              "document_level": "Art. 1",
              "document_level_description": "Article"
            }
          }
        ],
        "text_changes": [
          {
            "document_level_description": "Full text",
            "document_level": "1",
            "version_date": "2026-06-20",
            "previous_version_date": "2025-03-01",
            "change_description": "In § 3 wurde ... neu gefasst.",
            "unchanged": false,
            "created_by_ai": true
          },
          {
            "document_level_description": "Full text",
            "document_level": "1",
            "version_date": "2026-09-15",
            "previous_version_date": "2026-06-20",
            "change_description": "§ 5 Abs. 1 wurde um ... ergänzt.",
            "unchanged": false,
            "created_by_ai": true
          }
        ]
      }
    ],
    "count": 1,
    "next_after": null
  }
}
```

### Notes

- `title` is the standard `name`. `short_title` is `name_short`.
- `first_version_date` is the earliest `effective_date` of any change of the standard, including changes after today, or `null` when the standard has no dated change. It does not depend on `last_change_in_future`. Use it to tell new standards from changed ones in a single request: with `last_change_after=D`, a law whose `first_version_date` is on or after `D` is a new standard, and one whose `first_version_date` is before `D` is an existing standard that changed.
- `last_change` is the change with the latest `effective_date` (the change's version date). It ignores changes after today unless `last_change_in_future=true`, and is `null` when the standard has no such change.
- `changes` is present only when `last_change_after` is set. It uses the same rules as `last_change` and is ordered by `effective_date`, oldest first.
- In a change object, `change_note` is the change text, `effective_date` is the version date, `link` is the source link (empty when unknown), and `created_by_ai` tells whether the change was generated automatically. `amending_standard` is the catalog standard that caused the change (for example an A1 amendment), or `null`. `standard_gesetzblatt` is the Bundesgesetzblatt standard linked to the change, or `null`. Both use the same fields as a law entry: `normify_identifier`, `identifier`, `title`, `short_title`. `standard_text` is the article or other text that describes the change, or `null`. It includes those same standard fields for the text's standard, plus `document_level` and `document_level_description`.
- `text_changes` lists the stored descriptions of what changed in the standard's text, one per new text version. Without `last_change_after`, it holds the text versions dated on the `effective_date` of `last_change`, and is empty when `last_change` is `null`. With `last_change_after`, it holds the text versions dated in the same range as `changes`. Text versions after today are left out unless `last_change_in_future=true`. It is ordered by `version_date`, then by document level. It only contains texts the account may see, and it only contains descriptions that have already been generated. This endpoint does not queue new ones.
- In a text change object, `version_date` is the date of the new text version and `previous_version_date` that of the version it is compared with. `document_level_description` and `document_level` identify the part of the text (for example `Full text`). `change_description` describes the difference, `unchanged` is true when the texts were found to be identical, and `created_by_ai` tells whether the description was generated automatically.
- `legal_topic` and `last_change_after` echo the request values, or `null` when the filter was not applied.
- When `laws` is present, it is in the same order as `normify_identifiers`.
- `normify_identifiers` may be empty if no matching standards are found.
- `count` equals the length of `normify_identifiers` on this page.
- `next_after` is the last `normify_identifier` on this page when another page exists, and `null` on the last page. Pass it as `after` to read the next page.
- The response echoes `source_code`, or `null` when it was not set. It does not include the source name.

## Error Response (`400`)

Returned when both `source_code` and `legal_topic` are missing or blank:

```json
{
  "success": false,
  "error": {
    "code": "MISSING_SOURCE_CODE_OR_LEGAL_TOPIC",
    "message": "source_code or legal_topic query parameter is required",
    "details": {}
  }
}
```

Returned when `limit` is not an integer from 1 to the maximum for this request. `max_limit` is `1000` when `include_meta_data=true` and `5000` otherwise.

```json
{
  "success": false,
  "error": {
    "code": "INVALID_LIMIT",
    "message": "limit must be an integer from 1 to 1000",
    "details": {
      "max_limit": 1000
    }
  }
}
```

Returned when `created_after` is not `YYYY-MM-DD`:

```json
{
  "success": false,
  "error": {
    "code": "INVALID_CREATED_AFTER",
    "message": "created_after must be a date in YYYY-MM-DD form",
    "details": {}
  }
}
```

Returned when `last_change_after` is not `YYYY-MM-DD`:

```json
{
  "success": false,
  "error": {
    "code": "INVALID_LAST_CHANGE_AFTER",
    "message": "last_change_after must be a date in YYYY-MM-DD form",
    "details": {}
  }
}
```

## Error Response (`404`)

Returned when `source_code` does not match an issued code:

```json
{
  "success": false,
  "error": {
    "code": "UNKNOWN_SOURCE_CODE",
    "message": "source_code was not recognized",
    "details": {}
  }
}
```
