# NNTmux API version 1

API v1 is NNTmux's Newznab-compatible interface. Its canonical endpoint is `https://YOUR_HOST/api/v1/api`; select an operation with `t`. It returns XML by default, with `o=json` available for capabilities and release-result responses. For the separate JSON-native API, see [API v2](NNTmux-API-version-2).

This reference follows source revision [`b10532027a5f`](https://github.com/NNTmux/newznab-tmux/commit/b10532027a5f6e9a38e1cb56c004d706f6f94b96). Examples are checked against the routes, controllers and test cases at that revision. Replace the host, API key and release identifiers before use. Do not assume the older shorthand `/api` is an alias on every installation.

## Quick start and compatibility

```bash
# Public capabilities
curl 'https://YOUR_HOST/api/v1/api?t=caps'

# Newznab XML search
curl --get 'https://YOUR_HOST/api/v1/api' \
  --data-urlencode 't=search' \
  --data-urlencode 'apikey=YOUR_API_KEY' \
  --data-urlencode 'q=ubuntu' \
  --data-urlencode 'extended=1' \
  --data-urlencode 'limit=25'

# Legacy form POST remains supported
curl 'https://YOUR_HOST/api/v1/api' \
  --data-urlencode 't=search' \
  --data-urlencode 'apikey=YOUR_API_KEY' \
  --data-urlencode 'q=ubuntu'
```

The v1 route accepts GET and legacy POST. Selected read operations also accept [HTTP QUERY](HTTP-QUERY) with a JSON request body. QUERY is optional and does not change v1's output format or rename its parameters. Uploads use multipart POST; downloads use GET. HEAD is available on the GET route, and OPTIONS advertises supported methods.

## Authentication and usage

`t=caps` is public. Other implemented functions require `apikey`, containing the API token of a verified, enabled account. `api_token` is the v2 parameter name and is not a replacement for `apikey` here. These controllers do not use bearer-header authentication in place of the parameter.

Authenticated operations check the role's `apirequests` allowance over the previous 24 hours. A user at the limit receives `429`. v1 uses its legacy cached usage check and records requests in the individual operation; do not assume v2's atomic reservation or current-request-inclusive counter behavior. In particular, v1 NZB uploads are quota-checked and recorded, whereas v2 uploads are excluded from API request accounting.

NZB downloads separately enforce `downloadrequests` and record grabs. Shared API-group/deployment throttles can also return `429`. Use HTTPS, keep keys private, and treat returned download links as credentials because they include the account token.

## Functions

Function names and aliases are case-sensitive. These are the implemented `t` values; generic Newznab documentation may list other operations that this controller does not implement.

| Function | Accepted `t` values | Parameters and behavior | QUERY |
|---|---|---|---|
| Capabilities | `caps`, `c` | Public server information and catalogs | Yes |
| General search | `search`, `s` | `q` for text; omit it to browse | Yes |
| TV search | `tvsearch`, `tv` | `q` or `vid`, `tvdbid`, `traktid`, `rid`, `tvmazeid`, `imdbid`, `tmdbid`; optional `season`, `ep`; browse if no show selector | Yes |
| Movie search | `movie`, `m` | `q`, `imdbid`, `tmdbid`, `traktid`; browse movies if no selector | Yes |
| Audio search | `music`, `audio` | `q`; omit it to browse music by default | Yes |
| Book search | `book`, `b` | `q`; omit it to browse books by default | Yes |
| Anime search | `anime` | At least one of `q`, positive `anidbid`, positive `anilistid` | Yes |
| Release details | `details`, `d` | `id` is a release GUID | Yes |
| NFO | `nfo`, `info`, `n`, `gn` | `id` is a release GUID; `o=file` downloads the NFO | Yes |
| NZB download | `get`, `g` | `id` is a release GUID; optional `del=1` | No |
| NZB/NFO upload | `nzbadd` | Multipart upload with posting privileges | No |

Use `t=movie`, not `t=movies`. There are no implemented `register`, `user`, `comments`, `commentadd`, `cartadd` or `cartdel` functions in this v1 controller. The registration information returned by capabilities describes the site; it does not enable a registration API call.

## Search parameters

| Parameter | Default | Meaning |
|---|---|---|
| `q` | Omitted | Text search; omission selects browse mode on general, TV, movie, audio and book searches |
| `cat` | No explicit filter | Category IDs as a comma-separated string; `cat` lists are also supported |
| `group` | No explicit filter | Usenet group name on general, audio and book searches; unrecognized names are treated as no group filter |
| `limit` | `100` | Numeric values are integer-converted and clamped to 1–100; nonnumeric input falls back to 100 |
| `offset` | `0` | Numeric values are integer-converted and clamped to zero or above; nonnumeric input falls back to zero |
| `maxage` | `-1` | Maximum post age in days; numeric values are integer-converted; empty/nonnumeric input is rejected |
| `minsize` | `0` | Minimum release size in bytes on general, TV, movie, audio and book searches |
| `sort` | `posted_desc` | `cat`, `name`, `size`, `files`, `stats` or `posted`, followed by `_asc` or `_desc` |
| `extended` | `0` | `1` adds available extended release attributes |
| `o` | XML | `json` selects JSON for capabilities/search/details; NFO has its separate `file` mode |
| `del` | `0` | `1` adds cart deletion to returned download links; deletion occurs when the link is used |

Omit unused search fields rather than sending empty strings. General search rejects an explicitly empty `q`; TV/movie reject explicitly empty recognized selectors, and audio/books reject empty `q`. `season=YYYY` with `ep=MM/DD` is interpreted as a TV airdate. Without a show selector, the v1 TV branch browses its TV categories rather than applying a season-only search.

User category exclusions remain active. TV HD filtering can automatically include TV WEB-DL depending on site configuration. Name-sorted indexed general searches are bounded to the most recent 2,000 matching candidates after filters. Pagination uses `offset`/`limit`; v1 does not expose v2's cursor contract.

### Capabilities caveat

`t=caps` returns server information, page limits, search capabilities, registration status, categories, active groups and enabled genres. The published v1 `supportedParams` strings retain some legacy entries. In this revision, `maxsize`, `genre`, `attrs`, and separate book `title`/`author` filters are not applied by the controller. Also, v1 anime search does not pass `minsize` to the search service. Use the parameters and per-function scopes in this page rather than treating every advertised legacy entry as implemented.

### Examples

```bash
# JSON movie results with extended attributes
curl --get 'https://YOUR_HOST/api/v1/api' \
  --data-urlencode 't=movie' \
  --data-urlencode 'apikey=YOUR_API_KEY' \
  --data-urlencode 'imdbid=tt0816692' \
  --data-urlencode 'o=json' \
  --data-urlencode 'extended=1'

# Daily TV search
curl --get 'https://YOUR_HOST/api/v1/api' \
  --data-urlencode 't=tvsearch' \
  --data-urlencode 'apikey=YOUR_API_KEY' \
  --data-urlencode 'q=example show' \
  --data-urlencode 'season=2026' \
  --data-urlencode 'ep=10/01'

# JSON input, still v1 XML output
curl --request QUERY 'https://YOUR_HOST/api/v1/api' \
  --header 'Content-Type: application/json' \
  --data '{"t":"search","apikey":"YOUR_API_KEY","q":"ubuntu","cat":[2000,5030],"limit":25,"extended":1}'
```

For JSON output in the last example, add `"o":"json"`. Do not put the same parameter in both the URL and JSON body; that is rejected even when the values match. Full body limits and deployment requirements are in [HTTP QUERY](HTTP-QUERY).

## Results, details and NFO

XML release results are RSS-style items with Newznab attributes, a `newznab:response` carrying `offset`/`total`, and `newznab:apilimits` usage metadata. Items contain download links/enclosures and a detail-page GUID URL. `extended=1` includes available file, TV/movie/anime and other release attributes.

With `o=json`, the release-result object contains `offset`, `total`, `apilimits` and an `item` array. It is not the v2 `results` envelope. `apilimits` uses lowercase names such as `apicurrent`, `apimax`, `grabcurrent`, `grabmax`; oldest-time fields appear when available. JSON is built from the shared release payload, rather than requiring a client to convert XML.

`t=details&id=RELEASE_GUID` returns the same release-result format with the matching release. In this revision, an unknown details GUID yields an empty result set; do not expect the v2 details endpoint's `404` contract.

For NFO text, use `t=nfo&id=RELEASE_GUID`. Without `o=file`, the controller renders CP437-converted text with HTML line breaks; this is not a JSON release response. `o=file` returns an attachment with `application/octet-stream`. A missing release or missing NFO returns `404` with API error code `300`.

```bash
curl --get 'https://YOUR_HOST/api/v1/api' \
  --data-urlencode 't=nfo' \
  --data-urlencode 'apikey=YOUR_API_KEY' \
  --data-urlencode 'id=RELEASE_GUID' \
  --data-urlencode 'o=file' \
  --output release.nfo
```

## NZB downloads

```bash
curl --get 'https://YOUR_HOST/api/v1/api' \
  --data-urlencode 't=get' \
  --data-urlencode 'apikey=YOUR_API_KEY' \
  --data-urlencode 'id=RELEASE_GUID' \
  --output release.nzb
```

Use the bare release GUID for v1's `t=get` precheck. Alternatively, follow the exact `link`/`enclosure.url` returned by the search; it points to the website's `/getnzb` route and already contains the token. A successful download streams `application/x-nzb`, records a grab, and optionally removes the item from the cart when `del=1`. Check HTTP status before treating the saved file as an NZB.

QUERY deliberately excludes `get`/`g` and `nzbadd`. It returns v1 XML error code `203`, HTTP `400`, before usage recording. This differs from the `405` used by v2 routes that have no QUERY method at all.

## Uploads

Use multipart POST with `t=nzbadd`, `apikey`, and an account with posting privileges. Choose one upload contract:

- Preferred: `nzb` containing a valid `.nzb`, plus optional nonempty `nfo` of at most 65,535 bytes. Basenames may differ.
- Legacy: a single `file` field containing an `.nzb` or `.nfo`. Do not combine `file` with `nzb` or `nfo`.

```bash
curl 'https://YOUR_HOST/api/v1/api' \
  --form 't=nzbadd' \
  --form 'apikey=YOUR_API_KEY' \
  --form 'nzb=@Release.nzb' \
  --form 'nfo=@scene-info.nfo' \
  --form 'cat=5040'
```

Successful staging returns HTTP `200` XML, including when `o=json` was supplied:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<success id="0" guid="" categoryid="5040" name="Release" />
```

The empty GUID reflects deferred import; upload success does not mean a release has been indexed. `cat` is echoed as metadata and does not control categorization. The paired form validates both files before staging and rolls back partial writes. A legacy standalone NFO is staged without a paired manifest; `nntmux:import-nfos` processes manifests and will not automatically link that standalone file to a release. Use the paired upload form when associating a new NFO with an NZB.

Operators import NZBs first, then NFOs from `NZB_UPLOAD_FOLDER`, as described in the [v2 upload section](NNTmux-API-version-2#upload-nzb-and-optional-nfo). PHP and server upload-size limits still apply. Unlike v2 upload, v1 upload is checked against the API request quota and recorded as usage.

## Errors

v1 controller errors are XML even when `o=json` is requested:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<error code="200" description="Missing parameter (apikey)"/>
```

| API code | HTTP | Typical meaning |
|---|---|---|
| `100` | `401` | Incorrect credentials, including an unverified account |
| `101` | `403` | Account suspended |
| `102` | `401` | Insufficient posting privileges |
| `200` | `400` | Missing parameter |
| `201` | `400` | Incorrect parameter |
| `202` | `404` | Unknown function |
| `203` | `400` | Function not available through QUERY |
| `300` | `404` | Missing item/NFO/NZB |
| `500` | `429` | Request allowance used up |
| `501` | `429` | Download allowance used up |
| `600` | `400` | Upload failure reported by the v1 upload handler |
| `900` | `503` | Search temporarily unavailable; `Retry-After: 30` |

QUERY contract violations use XML error code `201` with HTTP `400`, `413` or `415` as appropriate. Framework throttles, unsupported-method responses, web-server failures and proxies can return other formats. Always inspect the HTTP status and content type, not only the XML error code.

## Source references

All source links are pinned to the reviewed revision:

- [API routes](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/routes/api.php) and [v1 controller / QUERY allowlist](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Http/Controllers/Api/ApiController.php)
- [Parameter parser](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/Api/ApiQueryParameters.php) and [capabilities](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/Api/ApiCapabilitiesService.php)
- [XML/JSON response builder](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Http/Controllers/Api/XML_Response.php) and [release payload builder](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/Api/V1/ReleaseItemPayloadBuilder.php)
- [Usage service](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/Api/ApiUsageService.php), [upload staging](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/Nzb/NzbUploadStagingService.php) and [API error helpers](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Extensions/helper/helpers.php)
- [API request tests](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/tests/Feature/ApiRequestMatrixTest.php)
