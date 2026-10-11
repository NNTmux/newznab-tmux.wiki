# HTTP QUERY

NNTmux accepts the HTTP `QUERY` method on selected read-only API operations. It carries search parameters in a JSON body, avoiding long URLs while keeping GET compatibility. [RFC 10008](https://www.rfc-editor.org/rfc/rfc10008.html) defines the method as safe and idempotent. NNTmux still performs authentication, rate limiting and request accounting, so retries can consume API requests.

For endpoint-specific parameters and responses, see [API v1](NNTmux-API-version-1) and [API v2](NNTmux-API-version-2). This page follows source revision [`b10532027a5f`](https://github.com/NNTmux/newznab-tmux/commit/b10532027a5f6e9a38e1cb56c004d706f6f94b96). Examples are source-checked against its routes, middleware and tests; they are not a claim that every proxy or deployed instance has been tested.

## Where QUERY is accepted

| API | QUERY target | Allowed operations |
|---|---|---|
| v1 | `/api/v1/api` | `t=search`/`s`, `tvsearch`/`tv`, `movie`/`m`, `music`/`audio`, `book`/`b`, `anime`, `details`/`d`, `caps`/`c`, `nfo`/`info`/`n`/`gn` |
| v2 | `/api/v2/search` | General search/browse |
| v2 | `/api/v2/tv`, `/api/v2/movies` | TV and movie search |
| v2 | `/api/v2/audio`, `/api/v2/books`, `/api/v2/anime` | Audio, book and anime search |
| v2 | `/api/v2/details` | Release details |

Important exclusions:

- v1 `t=get`/`g` and `t=nzbadd` return XML error `203`, HTTP `400`, when requested through QUERY. They are rejected before usage recording.
- v2 `/getnzb`, `/nzbadd` and `/capabilities` have no QUERY route and return `405` for that method. Capabilities remain public GET; v1 capabilities are also permitted through QUERY.
- Downloading an NZB can record a grab and remove a cart item with `del=1`; upload stages files. Keep downloads on GET and uploads on multipart POST.
- v1 retains legacy GET/POST compatibility. v2 search endpoints accept GET/QUERY, not POST.

QUERY does not add new filters or change the version's result format. v1 still uses `t`, `apikey` and `q`; v2 uses its endpoint path, `api_token` and `id`. Only the public capabilities operations omit authentication.

## Examples

### API v2 JSON search

```bash
curl --include --request QUERY 'https://YOUR_HOST/api/v2/search' \
  --header 'Content-Type: application/json' \
  --data '{"api_token":"YOUR_API_TOKEN","id":"ubuntu","cat":[2000,5030],"limit":25,"sort":"posted_desc"}'
```

Equivalent GET:

```bash
curl --get 'https://YOUR_HOST/api/v2/search' \
  --data-urlencode 'api_token=YOUR_API_TOKEN' \
  --data-urlencode 'id=ubuntu' \
  --data-urlencode 'cat=2000,5030' \
  --data-urlencode 'limit=25' \
  --data-urlencode 'sort=posted_desc'
```

### API v1 XML or JSON results

```bash
curl --include --request QUERY 'https://YOUR_HOST/api/v1/api' \
  --header 'Content-Type: application/json' \
  --data '{"t":"search","apikey":"YOUR_API_KEY","q":"ubuntu","cat":[2000,5030],"extended":1}'
```

The response is XML despite the JSON request body. Add `"o":"json"` for v1 JSON release results. v1 controller errors remain XML. An NFO operation has its own response modes; QUERY does not turn it into a JSON release object.

Public v1 capabilities:

```bash
curl --request QUERY 'https://YOUR_HOST/api/v1/api' \
  --header 'Content-Type: application/json' \
  --data '{"t":"caps"}'
```

### Browser client

Use your own runtime token; do not embed a real account token in a published static page. The browser controls transport headers such as Content-Length.

```javascript
const response = await fetch('https://YOUR_HOST/api/v2/search', {
  method: 'QUERY',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ api_token: token, id: 'ubuntu', limit: 25 })
});
if (!response.ok) {
  throw new Error(`API request failed: ${response.status}`);
}
const result = await response.json();
```

A cross-origin QUERY triggers a CORS preflight. See the CORS and origin-server sections below before using this through a CDN.

## JSON body contract

The same contract is enforced for v1 and v2 QUERY requests:

1. Send `Content-Type: application/json`. The optional `charset=utf-8` parameter is accepted, with case-insensitive media type/charset matching. Other media types, `application/*+json`, form data, other charsets and other media-type parameters return `415`.
2. Send a JSON **object**, even if all parameters are in the URL (`{}`). An empty body, malformed JSON, a top-level array/string/number/null, or nested values are invalid.
3. Maximum body size is **8,192 bytes by default**, configured by `API_QUERY_MAX_BODY_BYTES` (`config('nntmux.api.query_max_body_bytes')`). Exactly the configured size is allowed; larger bodies return `413`.
4. Ordinary values must be strings or JSON numbers. `null`, booleans and objects are not allowed. Use `1`/`0` for numeric flags such as `extended`, not `true`/`false`.
5. `cat` alone may be a flat array of strings/numbers. `"cat":[2000,5030]` and `"cat":"2000,5030"` normalize to the same category string. Arrays for other parameters and nested category arrays are rejected.
6. Parameter names must match `[A-Za-z0-9_]{1,32}`. At most **64 distinct parameters** are allowed across URL and body combined, including authentication and operation fields.
7. A parameter must not occur in **both** the URL and the body, even with identical values. There is no precedence/override rule. Send each JSON member once as well; repeated member names are not a supported way to supply multiple values.
8. URL values in a QUERY request are also validated: only scalar values and flat `cat` lists are accepted. For example, `id[]=x` and `group[a]=x` are invalid.

Values are normalized for the existing controllers: strings are trimmed, numeric values become strings, empty strings behave like empty URL parameters, and category lists become comma-separated values. Empty does not always mean omitted: for example, v1 `q=""` is rejected and v2 audio/books reject `id=""`, while omitting those fields selects browse mode. Do not use JSON null to mean an omitted field.

The middleware validates input structure, not a universal list of supported filter names. A structurally valid extra name does not make it an implemented filter; use the applicable API page. v2 GET also rejects array-valued scalar parameters, but the QUERY-specific media type, object, key-count and body-size rules do not replace legacy v1 GET/POST parsing.

Valid mixed URL/body request:

```bash
curl --request QUERY 'https://YOUR_HOST/api/v1/api?t=search' \
  --header 'Content-Type: application/json' \
  --data '{"apikey":"YOUR_API_KEY","q":"ubuntu"}'
```

Invalid conflict: `/api/v2/search?id=ubuntu` with a body containing `"id":"ubuntu"` returns `400` with `Parameter id must not be sent in both the URL and the body`.

## Errors and accounting

| HTTP | Typical cause | Response source |
|---|---|---|
| `400` | Invalid JSON/object/type/name, more than 64 parameters, or URL/body conflict | Application validation |
| `400` | v1 `get`, `g` or `nzbadd` requested with QUERY | v1 controller, XML error `203` |
| `405` | Method not accepted by the endpoint | Routing/proxy |
| `411` | Content-Length absent under the bundled nginx policy | Web server |
| `413` | Body exceeds the configured application limit; bundled nginx also rejects declared lengths of 10,000 bytes or more | Application or web server |
| `415` | Missing/unsupported Content-Type | Application validation |

v1 body-validation errors use XML error code `201`, with the applicable HTTP `400`/`413`/`415`. v2 uses `{"error":"..."}`. Authentication, selector validation, search failures and quota errors retain the underlying API version's behavior. Proxies, WAFs and web servers may generate their own HTML/text error bodies.

Malformed bodies are rejected before endpoint authentication/accounting and the v2 token-aware rate limiter. Shared API-group or upstream throttles can still act first. After validation, valid QUERY requests count like their GET equivalents. A successful search is an API hit; a subsequent GET of a returned NZB link is a separate download/grab. Retry only as needed and honor `Retry-After` where supplied.

## Discovery, response headers and CORS

Responses from a matched QUERY-capable route advertise:

```http
Accept-Query: application/json
```

This header describes the accepted QUERY **request** format, not the response format. It can appear on GET, HEAD, POST (v1), QUERY and error responses once a QUERY-capable route has matched. Early failures before route selection may not include it.

A normal OPTIONS request to each QUERY-capable path returns `204`, `Accept-Query: application/json`, and `Allow` containing:

- v1: GET, HEAD, POST, QUERY, OPTIONS
- v2 read endpoints: GET, HEAD, QUERY, OPTIONS

Header ordering is not significant. CORS preflight OPTIONS is handled earlier by CORS middleware, so it should be checked using `Access-Control-Allow-Methods`/`Access-Control-Allow-Headers`, not assumed to be the same response as normal OPTIONS.

```bash
# Method and input-format discovery
curl --include --request OPTIONS 'https://YOUR_HOST/api/v2/search'

# Browser-style CORS preflight
curl --include --request OPTIONS 'https://YOUR_HOST/api/v2/search' \
  --header 'Origin: https://YOUR_CLIENT_HOST' \
  --header 'Access-Control-Request-Method: QUERY' \
  --header 'Access-Control-Request-Headers: content-type'
```

The shipped `config/cors.php` covers `api/*`, allows all origins/methods/request headers, exposes `Accept-Query` and `Allow`, and sets `supports_credentials` to false. Deployments can narrow this policy; ensure it still permits QUERY, Content-Type and the intended client origin. A successful origin preflight does not prove the CDN will forward the subsequent QUERY body.

### Cache policy

For QUERY requests under `/api/*`, the outer response middleware sets:

```http
Cache-Control: private, no-store
```

This also covers application error responses passing through that middleware, including throttles and early degradation. Errors generated by the web server/CDN before PHP are outside that guarantee. Successful results can contain account usage and token-bearing links, so do not override the no-store policy at a proxy or cache. Existing GET/POST cache behavior is unchanged by this QUERY decorator; public v2 capabilities have their own caching policy.

## Cursors across GET and QUERY

v2 cursors bind to the endpoint and normalized effective parameters from both URL and body, not to the HTTP method. A cursor obtained through GET can continue through QUERY when the filters are equivalent, including the same limit and sort. `cat=2000,5030`, `cat[]=2000&cat[]=5030` and `"cat":[2000,5030]` normalize alike.

Start with an empty-string cursor, then pass `pagination.next_cursor` back unchanged. Do not combine it with a nonzero offset. Different parameters, a different endpoint/index generation/search driver, an invalid token or expiry return `400`; restart from the first page. Cursors issued before the input-canonicalization rollout also need restarting. See the [complete v2 cursor contract](NNTmux-API-version-2#cursor-contract), including parameter-presence and backend-window limitations.

## Origin-server and proxy configuration

Application support alone is insufficient: the client, CDN/WAF, reverse proxy, web server and PHP handoff must all preserve `QUERY` and its body. Keep GET available for clients or providers that do not support the method. Do not silently rewrite QUERY to GET and discard the body.

### nginx

The shipped [`docker/8.5/nginx.conf`](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/docker/8.5/nginx.conf) contains this method-specific guard. `map` belongs in nginx's `http` context; the `if` statements belong in the relevant `server` block:

```nginx
map "$request_method:$http_content_length" $nntmux_query_body_status {
    default             0;
    "~^QUERY:$"         411;
    "~^QUERY:\d{5,}$"   413;
}

server {
    # Existing server configuration remains here.
    client_max_body_size 100m;

    if ($nntmux_query_body_status = 411) { return 411; }
    if ($nntmux_query_body_status = 413) { return 413; }
}
```

The guard applies to QUERY independently of the path, so it covers both API versions while leaving multipart POST's larger upload allowance intact. It rejects a missing Content-Length (`411`) and declared lengths of 10,000 bytes or more (`413`); the application separately rejects bodies over 8,192 bytes by default. Adjust both layers consistently if changing `API_QUERY_MAX_BODY_BYTES`.

**The Content-Length requirement is an nginx deployment policy, not an RFC 10008 requirement.** HTTP/2 clients can omit the header, and browser JavaScript cannot set it directly. Verify the complete browser → CDN → origin path before retaining this rule. If removing the `411` rule for compatibility, ensure an appropriate actual request-body limit is enforced upstream: the length-header map will not bound a body with no declared length, and the broad `100m` limit is not the small QUERY limit.

Laravel can decode JSON before route middleware checks the application limit. Enforce resource limits before PHP as well; do not lower the server-wide POST upload allowance just to impose the small QUERY limit. nginx's [`client_max_body_size`](https://nginx.org/en/docs/http/ngx_http_core_module.html#client_max_body_size) is an actual request-body size limit, unlike the header-based map.

### Apache

The repository guide provides this QUERY-only size policy for Apache 2.4:

```apache
<If "%{REQUEST_METHOD} == 'QUERY'">
    LimitRequestBody 9999
</If>
```

[`LimitRequestBody`](https://httpd.apache.org/docs/2.4/mod/core.html#limitrequestbody) permits a body up to the configured byte count, so 9,999 matches the nginx policy of rejecting 10,000 or more. This snippet does not require Content-Length. Apply it in a context supported by the deployed Apache configuration, check the configuration before reloading, and verify that any method restrictions/WAF rules allow QUERY through to PHP. Leave multipart POST upload limits intact.

### Deployment checklist

1. Confirm the deployed revision includes the routes and middleware. Refresh the Laravel route cache after deployment with `php artisan route:cache`.
2. Test a GET and its equivalent QUERY at the origin, then through the actual public CDN/WAF hostname. Compare result rows, not changing quota counters.
3. Confirm every method allowlist accepts QUERY and OPTIONS and forwards the JSON body and Content-Type intact. Do not assume a CDN supports QUERY solely because it supports POST.
4. Verify normal OPTIONS discovery and a real browser CORS preflight through the public path. Preserve the required response headers.
5. Test missing/invalid authentication, URL/body conflicts, wrong Content-Type and oversized bodies. Distinguish application errors from an edge-generated `403`, `405`, `411`, `413` or `501`.
6. Verify `private, no-store` reaches clients on both successful and application-error QUERY responses. Disable any cache rule that overrides it.
7. Test browser/HTTP/2 Content-Length behavior against the nginx `411` policy, and validate actual body limits at every relevant layer for both v1 and v2.
8. Confirm GET-based indexer clients and multipart POST uploads still work. Use the nginx/Apache/CDN versions actually deployed; the repository's application tests do not exercise every production proxy combination.

## Source references

- [Routes and method allowlists](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/routes/api.php) and [v1 function allowlist](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Http/Controllers/Api/ApiController.php)
- [Body validation middleware](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Http/Middleware/ValidateHttpQueryInput.php) and [input canonicalizer](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/Api/ApiInputCanonicalizer.php)
- [Response decorator](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Http/Middleware/DecorateHttpQueryResponses.php), [OPTIONS handler](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Http/Controllers/Api/ApiQueryOptionsController.php) and [CORS configuration](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/cors.php)
- [Middleware registration](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/bootstrap/app.php), [application limit configuration](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/nntmux.php) and [environment defaults](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/.env.example)
- [API request/QUERY regression tests](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/tests/Feature/ApiRequestMatrixTest.php) and [canonicalization tests](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/tests/Unit/ApiInputCanonicalizerTest.php)
