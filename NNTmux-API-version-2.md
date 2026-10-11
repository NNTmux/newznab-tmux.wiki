# NNTmux API version 2

API v2 provides JSON search and release metadata under `https://YOUR_HOST/api/v2`. For Newznab clients, use [API v1](NNTmux-API-version-1). Both versions support [HTTP QUERY](HTTP-QUERY) for selected read operations; existing GET clients do not need to change.

This reference follows source revision [`b10532027a5f`](https://github.com/NNTmux/newznab-tmux/commit/b10532027a5f6e9a38e1cb56c004d706f6f94b96). Examples are checked against the routes, controllers and test cases at that revision; replace the host, token and release identifiers with your own values.

## Quick start

Read the public capabilities, then search with your account's API token:

```bash
curl 'https://YOUR_HOST/api/v2/capabilities'

curl --get 'https://YOUR_HOST/api/v2/search' \
  --data-urlencode 'api_token=YOUR_API_TOKEN' \
  --data-urlencode 'id=ubuntu' \
  --data-urlencode 'limit=25' \
  --data-urlencode 'sort=posted_desc'
```

The equivalent JSON-body request is:

```bash
curl --request QUERY 'https://YOUR_HOST/api/v2/search' \
  --header 'Content-Type: application/json' \
  --data '{"api_token":"YOUR_API_TOKEN","id":"ubuntu","limit":25,"sort":"posted_desc"}'
```

Use `id` for v2 text search. The v1 text parameter is `q`; v1's `t`, `apikey`, `o=json` and `extended=1` are not the v2 request contract. In particular, v2 requires `api_token` even though the shared throttling middleware recognizes the legacy `apikey` name.

## Endpoints and methods

Paths below are relative to `/api/v2`. `HEAD` is available on GET routes, and explicit `OPTIONS` discovery is provided on the QUERY-capable routes.

| Path | Methods | Parameters and behavior |
|---|---|---|
| `/capabilities` | GET | Public server capabilities and catalogs |
| `/search` | GET, QUERY | `id` searches text; omit it to browse |
| `/tv` | GET, QUERY | At least one selector: `id`, `vid`, `tvdbid`, `traktid`, `rid`, `tvmazeid`, `imdbid` or `tmdbid`; optional `season`, `ep` |
| `/movies` | GET, QUERY | At least one selector: `id`, `imdbid`, `tmdbid` or `traktid` |
| `/audio` | GET, QUERY | `id` searches audio; omit it to browse the music category by default |
| `/books` | GET, QUERY | `id` searches books; omit it to browse the books category by default |
| `/anime` | GET, QUERY | At least one selector: `id`, positive `anidbid` or positive `anilistid` |
| `/details` | GET, QUERY | `id` is a release GUID; returns one detail object |
| `/getnzb` | GET | `id` is a release GUID; downloads the NZB |
| `/nzbadd` | POST | Multipart NZB upload, with optional paired NFO |

`POST` is not a search method in v2. `/capabilities`, `/getnzb` and `/nzbadd` do not accept QUERY. Registration, user lookup, comments, comment creation and cart-add/cart-delete operations are not v2 endpoints.

## Authentication, quotas and throttling

Every endpoint except `/capabilities` requires a valid `api_token` belonging to a verified, enabled account. Put it in the URL for GET, in the JSON object for QUERY, or in the multipart fields for an upload. These controllers do not implement a bearer-header replacement for that parameter. Use HTTPS and treat response download URLs as private, because they also contain the token.

Two limits apply to normal authenticated v2 reads:

- The account's per-minute token-aware rate limit, defaulting to 60 requests per 60 seconds when no account-specific value is set. Responses include `X-RateLimit-Limit` and `X-RateLimit-Remaining`; throttled responses include `Retry-After` and `retry_after`.
- The role's `apirequests` allowance in a rolling 24-hour window. Authentication and quota reservation happen before endpoint-specific validation, so an authenticated request with invalid filters can still count. Reservation is atomic, including concurrent requests. The search response's `apiCurrent` includes the current request.

`/getnzb` also enforces the role's `downloadrequests` allowance and records a grab when the NZB is downloaded. `/nzbadd` is excluded from the v2 token-aware read throttle and API request quota/accounting, but still requires authentication and posting privileges. Shared API-group or deployment-level throttles can still apply to uploads and public capabilities; exemption from the v2 read limit does not mean unlimited traffic.

## Search parameters

These apply to the six search endpoints unless a narrower scope is shown. They are not upload or download parameters.

| Parameter | Default | Meaning |
|---|---|---|
| `id` | Omitted | Text query; on `/details` and `/getnzb` this name instead means a release GUID |
| `cat` | No explicit filter | Comma-separated category IDs, or a `cat` list; obtain IDs from capabilities |
| `group` | No explicit filter | Usenet group name on `/search`, `/audio`, `/books`; an unrecognized group is treated as no group filter |
| `limit` | `100` | Positive integer; capped at `100` |
| `offset` | `0` | Non-negative integer, zero-based |
| `cursor` | Omitted | Opt-in cursor pagination; see below |
| `maxage` | `-1` | Maximum post age in days; numeric input is converted to an integer; absent/`-1` means no age limit |
| `minsize` | `0` | Minimum size in bytes; numeric input is converted to a non-negative integer |
| `sort` | `posted_desc` | `cat`, `name`, `size`, `files`, `stats` or `posted`, followed by `_asc` or `_desc` |

`limit=0`, negative/non-integer pagination values, an empty or nonnumeric `maxage`, and invalid sort values return JSON `400`. `cat` is the only list-valued parameter. GET requests such as `id[]=ubuntu` or `group[a]=x` return `400` before API request accounting. For QUERY, use the stricter [JSON body contract](HTTP-QUERY#json-body-contract).

`maxsize`, `genre`, `title`, `author` and arbitrary field-selection parameters are not supported search filters. A `genres` catalog in capabilities does not imply a `genre` filter. User category exclusions still apply, and site configuration can add the TV WEB-DL category when TV HD is requested.

For indexed `/search` text queries, name ordering (`name_asc`/`name_desc`) sorts the most recent 2,000 matching candidates after filters; `Total` is capped to that searchable window. Do not assume every sort or search backend supports an unlimited result window.

### TV and movie examples

`vid` is the local video identifier; `rid` is the legacy TVRage identifier. For daily TV searches, `season=YYYY` and `ep=MM/DD` are interpreted as an airdate. Supply a show selector as well; season/episode alone do not satisfy `/tv`'s selector requirement.

```bash
curl --get 'https://YOUR_HOST/api/v2/tv' \
  --data-urlencode 'api_token=YOUR_API_TOKEN' \
  --data-urlencode 'id=example show' \
  --data-urlencode 'season=2026' \
  --data-urlencode 'ep=10/01'

curl --get 'https://YOUR_HOST/api/v2/movies' \
  --data-urlencode 'api_token=YOUR_API_TOKEN' \
  --data-urlencode 'imdbid=tt0816692' \
  --data-urlencode 'sort=size_desc'
```

To browse a TV/movie category without a title or external identifier, use `/search?cat=...`. Audio and books accept an omitted `id` for browsing; explicitly empty `id` is rejected on those two endpoints.

## Pagination and response format

The six search endpoints return a top-level JSON object with `Total`, a lowercase `results` array, and these usage fields: `apiCurrent`, `apiMax`, `grabCurrent`, `grabMax`, `apiOldestTime`, `grabOldestTime`. Oldest-time fields are RFC 2822 strings or an empty string. The old capitalized `Results` wrapper is no longer used.

Each result includes `title`, the release `guid`, `details`, `url`, `category`, `category_name`, `added`, `size`, `files`, `grabs`, `comments`, `password` and `usenetdate`. Movie/TV-specific fields are included only for the applicable categories and may be null when metadata is unavailable. `details` is a website URL; `url` is a token-bearing download URL. Use `guid` as the `id` for API details/download requests.

For offset pagination, request `offset=0&limit=25`, then `offset=25&limit=25`, and so on. No `pagination` object is added unless `cursor` is present.

### Cursor contract

1. Start with `cursor=` in a GET URL, or `"cursor":""` in a QUERY body. Keep the desired filters, sort and limit explicit.
2. Read `pagination.has_more` and `pagination.next_cursor` from the response.
3. Send the returned opaque token as `cursor` with the same endpoint and the same parameters. Stop when `has_more` is false and `next_cursor` is null.

```bash
curl --request QUERY 'https://YOUR_HOST/api/v2/search' \
  --header 'Content-Type: application/json' \
  --data '{"api_token":"YOUR_API_TOKEN","id":"ubuntu","cat":[2000,5030],"limit":25,"sort":"posted_desc","cursor":""}'
```

A cursor-enabled response adds an object of this shape:

```json
{"pagination":{"next_cursor":"OPAQUE_CURSOR_FROM_SERVER","has_more":true}}
```

- A nonzero `offset` cannot be combined with `cursor` (`400`). Omit offset or use `0`.
- The cursor is bound to the endpoint path and the canonical effective request parameters, excluding `api_token`, `apikey`, `cursor` and `offset`. **The limit is part of that binding.** Keep parameter presence and spelling consistent; adding an explicit default or an unused extra parameter can change the binding.
- Equivalent GET and QUERY requests share cursors. For example, `cat=2000,5030` and `"cat":[2000,5030]` normalize alike. Preserve category order; normalization does not turn it into an unordered set.
- Tokens expire after `SEARCH_CURSOR_TTL_MINUTES` (default 15). A changed search driver or `SEARCH_INDEX_GENERATION`, an invalid token, different filters or a different endpoint cause `400`. Restart with an empty cursor. Cursors from before the QUERY canonicalization rollout must also be restarted.
- Cursor support does not promise a fixed snapshot or unlimited deep paging. The indexed `/search` path can use Elasticsearch search-after; Manticore and other search/browse paths retain offset-style pagination and their backend result-window limits.

## Details and NZB downloads

```bash
curl --get 'https://YOUR_HOST/api/v2/details' \
  --data-urlencode 'api_token=YOUR_API_TOKEN' \
  --data-urlencode 'id=RELEASE_GUID'

curl --get 'https://YOUR_HOST/api/v2/getnzb' \
  --data-urlencode 'api_token=YOUR_API_TOKEN' \
  --data-urlencode 'id=RELEASE_GUID' \
  --output release.nzb
```

`/details` returns one JSON release object, not the search envelope. Its download field is named `link`, not `url`. An unknown GUID returns JSON `404`.

`/getnzb` streams `application/x-nzb` on success and accepts a trailing `.nzb` on the GUID. Unknown GUIDs and missing backing NZB files return JSON `404`; exhausted download allowance returns JSON `429`. Optional `del=1` removes the release from the user's cart as part of downloading. Download accounting and this cart operation are why `/getnzb` is excluded from QUERY. Check the HTTP status before treating a saved response as an NZB file.

## Upload NZB and optional NFO

Use multipart `POST /api/v2/nzbadd` with an enabled, verified account that has `can_post`:

| Field | Required | Meaning |
|---|---|---|
| `api_token` | Yes | Account API token |
| `nzb` | Yes | Valid `.nzb` file |
| `nfo` | No | Nonempty `.nfo`, at most 65,535 bytes; its basename need not match the NZB |
| `cat` | No | Echoed in the response; it does not control import categorization |

```bash
curl 'https://YOUR_HOST/api/v2/nzbadd' \
  --form 'api_token=YOUR_API_TOKEN' \
  --form 'nzb=@Release.nzb' \
  --form 'nfo=@scene-info.nfo' \
  --form 'cat=5040'
```

Successful staging returns HTTP `201`:

```json
{
  "success": true,
  "status": "staged",
  "name": "Release",
  "category": "5040",
  "files": {
    "nzb": {"filename": "Release.nzb", "type": "nzb"},
    "nfo": {"filename": "scene-info.nfo", "type": "nfo"}
  }
}
```

For an NZB-only upload, `files.nfo` is null. Both files are validated before the pair is staged, and incomplete staging is rolled back. This is deferred import, not confirmation that a release has already been indexed. The operator imports NZBs before the paired NFOs, using the configured `NZB_UPLOAD_FOLDER`:

```bash
php artisan nntmux:import-nzbs --folder=/path/to/NZB_UPLOAD_FOLDER
php artisan nntmux:import-nfos --folder=/path/to/NZB_UPLOAD_FOLDER
```

The NFO importer resolves the release using the upload manifest and can replace an existing NFO. Upload sizes also depend on PHP and web-server limits; the small QUERY-body limit does not apply to multipart POST uploads.

## Capabilities and errors

`GET /capabilities` returns `server`, `limits`, `searching`, `registration`, `categories`, `groups` and `genres`. It advertises a default/maximum page size of 100 and the supported search parameters. The response is public with a 300-second cache lifetime and ETag support; conditional requests can return `304`. Registration status is informational and does not add a registration API endpoint.

Controller-level errors normally look like:

```json
{"error":"Missing parameter (api_token)"}
```

| HTTP status | Meaning |
|---|---|
| `400` | Missing token/selector, invalid filters or cursor, incompatible cursor/offset |
| `401` | Incorrect credentials or unverified account |
| `403` | Suspended account, or insufficient posting privileges for upload |
| `404` | Missing release/NZB, or unknown route |
| `405` | Unsupported HTTP method |
| `429` | Request/download limit or quota-lock contention; honor `Retry-After` when present |
| `503` | Search temporarily unavailable without a recent successful result; `Retry-After: 30` |

Search failures are not cached as successful empty results. Where a recent cached result is available, the API may return those rows instead. Framework, proxy and web-server errors can use a different body; always check status and content type. QUERY additionally has `400`, `413` and `415` body-validation errors, plus deployment-dependent `411`; see [HTTP QUERY](HTTP-QUERY).

## Source references

All links below are pinned to the reviewed revision:

- [Routes](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/routes/api.php) and [v2 controller](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Http/Controllers/Api/ApiV2Controller.php)
- [Capabilities](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/Api/ApiCapabilitiesService.php), [parameter parsing](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/Api/ApiQueryParameters.php) and [cursor codec](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/Search/SearchCursorCodec.php)
- [Response presenter](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/Api/V2/ApiV2Presenter.php), [release fields](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Data/Api/ReleaseData.php) and [detail fields](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Data/Api/DetailsData.php)
- [Upload staging](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/Nzb/NzbUploadStagingService.php) and [download controller](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Http/Controllers/GetNzbController.php)
- [API request tests](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/tests/Feature/ApiRequestMatrixTest.php), [in-repository guide](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/docs/nntmux_api_v2.md) and [Postman collection](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/docs/postman/nntmux_api_v2.postman_collection.json)
