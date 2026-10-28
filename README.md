
<img width="200"  alt="pb_normify_grey" src="https://github.com/user-attachments/assets/b3777e1c-20a3-42e7-a7ff-c8af17c0ca94" />

<img width="200"  alt="pb_normify_white" src="https://github.com/user-attachments/assets/56a453c7-5417-4e73-bc45-857c1a6c9062" />

# Fetch Legal Data by Source API

This endpoint returns `normify_identifier` values for standards that belong to one exact source name. Set `include_meta_data=true` to also return each match as a law object with `normify_identifier`, `title`, `short_title`, and `identifier`.

## Endpoint

- **Path**: `/research/api/standards-by-source-name/`
- **Method**: `GET`
- **View**: `StandardsBySourceNameAPIView`
- **Permission**: authenticated user with `users.api_access` (`IsAPIUser`)
- **OpenAPI**: [standards-by-source-name-api.openapi.yaml](../../docs/api/standards-by-source-name-api.openapi.yaml)

## Query Parameters

- `source_name` (required): exact source name match (for example `DE Bund`)
- `exclude_retracted` (optional): if true, retracted standards are excluded
- `include_meta_data` (optional, default `false`): if true, the response includes `laws`
- `limit` (optional): page size. When omitted, the maximum for this request is used
- `after` (optional): return standards whose `normify_identifier` is greater than this value
- `created_after` (optional): `YYYY-MM-DD`, for example `2026-10-20`. Return standards created on or after that date

Results are ordered by `normify_identifier`. Follow `next_after` until it is `null` to read every match. A missing `limit` does not return the full list when it is larger than one page.

Supported truthy values for `exclude_retracted` and `include_meta_data`:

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

`created_after` is the start of that calendar day in Europe/Paris (`00:00`). The filter keeps standards whose creation time is greater than or equal to that instant, so the whole given day is included. A missing or blank value does not filter by creation time. Any other form returns `400`.

## Filtering Rules

The endpoint always applies:

- `source__name = source_name.strip()`
- `created_by_ai = false`

If `exclude_retracted=true`, it additionally applies:

- `retracted = false`

If `created_after` is set, it additionally applies:

- `created >= 00:00 Europe/Paris` on that date

## Example Request

```bash
curl -X GET "https://app.normify.me/research/api/standards-by-source-name/?source_name=DE Bund&exclude_retracted=true&include_meta_data=true&limit=1000&created_after=2026-10-20" \
  -H "Authorization: Bearer <token>"
```

The next page uses `after` from the previous response's `next_after`:

```bash
curl -X GET "https://app.normify.me/research/api/standards-by-source-name/?source_name=DE Bund&exclude_retracted=true&include_meta_data=true&limit=1000&after=GhIjKl789012" \
  -H "Authorization: Bearer <token>"
```

## Success Response (`200`)

Without `include_meta_data` (or with any value other than the truthy ones above), `laws` is omitted:

```json
{
  "success": true,
  "data": {
    "source_name": "DE Bund",
    "exclude_retracted": true,
    "include_meta_data": false,
    "created_after": null,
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

With `include_meta_data=true`:

```json
{
  "success": true,
  "data": {
    "source_name": "DE Bund",
    "exclude_retracted": true,
    "include_meta_data": true,
    "created_after": "2026-10-20",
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
        "identifier": "BImSchG"
      },
      {
        "normify_identifier": "GhIjKl789012",
        "title": "Verordnung über ...",
        "short_title": "4. BImSchV",
        "identifier": "4. BImSchV"
      }
    ],
    "count": 2,
    "next_after": null
  }
}
```

### Notes

- `title` is the standard `name`. `short_title` is `name_short`.
- When `laws` is present, it is in the same order as `normify_identifiers`.
- `normify_identifiers` may be empty if no matching standards are found.
- `count` equals the length of `normify_identifiers` on this page.
- `next_after` is the last `normify_identifier` on this page when another page exists, and `null` on the last page. Pass it as `after` to read the next page.

## Error Response (`400`)

Returned when `source_name` is missing or blank:

```json
{
  "success": false,
  "error": {
    "code": "MISSING_SOURCE_NAME",
    "message": "source_name query parameter is required",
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

