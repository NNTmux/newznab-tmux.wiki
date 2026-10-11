# Configuration Guide

NNTmux configuration has three layers:

- `.env` supplies deployment credentials, service connections and the environment-backed options read by `config/*.php`
- `config/*.php` also contains application defaults and options with no environment variable
- The admin settings pages store typed runtime configuration in the database, including ingestion, metadata, post-processing and tmux controls

Start from the [`.env.example` for your checkout](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/.env.example). This page covers the main settings, not every option. Adding a made-up key to `.env` does not make it an application setting. Keep `.env`, credentials, API tokens and application keys private.

## Application and database

```env
APP_NAME=NNTmux
APP_ENV=production
APP_DEBUG=false
APP_URL=https://indexer.example.com
APP_TIMEZONE=UTC
APP_KEY=

DB_CONNECTION=mariadb
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nntmux
DB_USERNAME=nntmux
DB_PASSWORD="replace-with-your-database-password"
DB_SOCKET=
```

Use `DB_CONNECTION=mysql` for MySQL. Both configured connections use `utf8mb4` / `utf8mb4_unicode_ci`; `DB_CHARSET` and `DB_COLLATION` are not read by this checkout. The application uses MariaDB/MySQL-specific SQL; the presence of other Laravel connection definitions is not a statement of full application support.

Generate `APP_KEY` **once for a new installation** with `php artisan key:generate`. Preserve it during upgrades and include it in secure backups. Replacing it can invalidate encrypted application data and sessions.

`ADMIN_USER`, `ADMIN_PASS` and `ADMIN_EMAIL` supply the initial administrator to setup commands. `nntmux:deploy-init` requires a valid email and an administrator password of at least 12 characters. Changing these keys later does not update an existing account; use account management for that.

See [Database Tuning](Database-Tuning), including its qualified `READ-COMMITTED` guidance for concurrent ingestion/backfill. Transaction isolation is a database-server setting, not an NNTmux environment variable.

## Usenet connections and TLS

```env
NNTP_SERVER=news.provider.example
NNTP_PORT=563
NNTP_SSLENABLED=true
NNTP_USERNAME="replace-with-your-username"
NNTP_PASSWORD="replace-with-your-password"
NNTP_CONNECTIONS=1
NNTP_SOCKET_TIMEOUT=120
NNTP_COMPRESSED_HEADERS=false

USE_ALTERNATE_NNTP_SERVER=false
NNTP_SERVER_A=
NNTP_PORT_A=563
NNTP_SSLENABLED_A=true
NNTP_USERNAME_A=
NNTP_PASSWORD_A=
NNTP_CONNECTIONS_A=1
NNTP_SOCKET_TIMEOUT_A=120

SSL_VERIFY_PEER=true
SSL_VERIFY_HOST=true
SSL_ALLOW_SELF_SIGNED=false
SSL_CAFILE=
SSL_CAPATH=
```

Match port and TLS settings to your provider. Set `USE_ALTERNATE_NNTP_SERVER=true` only when you intend to use the configured alternate connection. Keep the combined processing concurrency within provider connection limits. Thread counts and group selection are configured separately in the admin UI.

Leave certificate verification enabled. Custom CA paths are for a trusted certificate setup, not a general workaround for TLS failures.

## Search

The selector is `SEARCH_DRIVER`, not `SEARCH_ENGINE`:

```env
SEARCH_DRIVER=manticore
MANTICORESEARCH_HOST=127.0.0.1
MANTICORESEARCH_PORT=9308
MANTICORESEARCH_SCHEME=http
```

For Elasticsearch, use `SEARCH_DRIVER=elasticsearch` and the `ELASTICSEARCH_*` keys in `.env.example`. Follow [Search Engines](Search-Engines) for complete installation, authentication, schema and population steps. The search indexes are separate from the relational database.

## Metadata providers

Use the exact keys read by the current code:

```env
TMDB_APIKEY=
TVDB_APIKEY=
TVDB_PIN=
OMDB_APIKEY=
TRAKTTV_APIKEY=
FANARTTV_APIKEY=
ANIDB_APIKEY=
GOOGLE_BOOKS_API_KEY=
ISBNDB_API_KEY=
TWITCH_CLIENT_ID=
TWITCH_CLIENT_SECRET=
```

For example, `TMDB_API_KEY`, `TVDB_API_KEY`, `OMDB_API_KEY`, `FANART_API_KEY` and `TRAKT_CLIENT_ID` from older instructions are not the keys used by these configs. Trakt public metadata requests use the client ID in `TRAKTTV_APIKEY`; OAuth access tokens are not needed for those lookups. Twitch credentials supply IGDB access.

Configure only the providers you use. Provider account/access requirements vary; do not assume every service offers unrestricted free access. See [TV & Movie Processing](TV-Movie-Processing) and [Postprocessing](Postprocessing) for matching order, lookup switches and reprocessing.

## Redis, cache, sessions and queues

```env
CACHE_STORE=failover_redis_file
SESSION_DRIVER=redis
QUEUE_CONNECTION=redis
REDIS_CLIENT=phpredis
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_USERNAME=default
REDIS_PASSWORD=null
REDIS_DB=0
REDIS_CACHE_DB=1
REDIS_CONNECT_TIMEOUT=2
REDIS_READ_TIMEOUT=2

HORIZON_QUEUES=api-audit,default,emails,incidents
API_AUDIT_QUEUE=api-audit
API_ASYNC_AUDIT=true
MAIL_QUEUE=emails
MAIL_INCIDENT_QUEUE=incidents
```

`CACHE_STORE` is the current key; `CACHE_DRIVER` is not read by `config/cache.php`. `failover_redis_file` tries Redis first and falls back to the file cache. `.env.example` ships `QUEUE_CONNECTION=sync`, which executes jobs in the request; explicitly select Redis and run [Horizon](Laravel-Horizon) for asynchronous production processing.

Horizon uses Redis and its own queue list. Its default `api-audit,default` does **not** include the default mail queues `emails` and `incidents`. The example above includes all four; adapt it if you change queue names. A working tmux session does not replace queue workers or the Laravel scheduler.

### Redis outage behavior

`REDIS_FAST_DEGRADE=true` enables a short TCP reachability check; when the Redis host is unreachable, web middleware can switch cache/session handling to files. `REDIS_TCP_CHECK_SECONDS=0.2` controls the probe timeout. This is not Redis replication or queue failover: queued jobs still need their configured backend and workers. A successful TCP connection does not prove Redis authentication is correct.

`STATUS_PROBE_REDIS=true` and `STATUS_PROBE_REDIS_ONLY_WHEN_USED=true` control the Redis status probe. See `config/status-probes.php` for other probe settings.

## Mail

```env
MAIL_MAILER=smtp
MAIL_HOST=smtp.provider.example
MAIL_PORT=587
MAIL_USERNAME="replace-with-your-username"
MAIL_PASSWORD="replace-with-your-password"
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=noreply@example.com
MAIL_FROM_NAME="${APP_NAME}"
```

Use the SMTP provider's actual host, port and encryption mode. `MAIL_MAILER` is canonical; legacy `MAIL_DRIVER` is no longer read. Optional branding keys include `MAIL_SUBJECT_PREFIX` and `MAIL_BRAND_LOGO_URL`. See [Email Queue](Email-queue) for worker and delivery checks.

## Binary and storage paths

```env
UNRAR_PATH=/usr/bin/unrar
UNZIP_PATH=/usr/bin/unzip
FFMPEG_PATH=/usr/bin/ffmpeg
FFPROBE_PATH=/usr/bin/ffprobe
MEDIAINFO_PATH=/usr/bin/mediainfo
LAME_PATH=/usr/bin/lame
TIMEOUT_PATH=/usr/bin/timeout
MAGIC_FILE_PATH=/usr/share/misc/magic.mgc

PATH_TO_NZBS=/var/www/nntmux/storage/nzb/
COVERS_PATH=/var/www/nntmux/storage/covers/
TEMP_UNRAR_PATH=/var/www/nntmux/storage/tmp/unrar/
TEMP_UNZIP_PATH=/var/www/nntmux/storage/tmp/unzip/
```

These are examples for this install path; confirm binary locations with `command -v`. The storage defaults in configs and the absolute paths in `.env.example` are not identical, so review all four storage paths after copying that file. Keep NZBs and temporary extraction files outside the public document root. The deployment user, web application and processing workers need appropriate access to their writable paths.

`NZB_PATH` and `SEVENZIP_PATH` from older examples are not configuration keys for these services. See [RapidYenc](RapidYenc) for the `YENC_DECODER` modes, native library location and `nntmux:yenc-doctor`.

## Runtime processing and admin settings

Current routes are:

| Page | URL |
|---|---|
| Site | `/admin/settings/site` |
| Registration | `/admin/settings/registration` |
| Ingestion | `/admin/settings/ingestion` |
| Post-processing | `/admin/settings/post-processing` |
| Metadata | `/admin/settings/metadata` |
| Tmux | `/admin/settings/tmux` |

Use these validated pages rather than old instructions to edit a generic `settings` table. For example, post-processing threads are typed fields such as `post_threads`, `post_threads_non`, `post_threads_amazon` and `nfo_threads`. Generic environment keys such as `PROCESS_NFO`, `PROCESS_VIDEOS`, `MAX_RELEASES_PROCESS`, `MAX_HEADERS_DOWNLOAD` and `RETENTION_DAYS` do not control these settings.

Additional-processing children always stream output. `STREAM_FORK_OUTPUT=true` also enables streaming for other post-processing types that otherwise buffer it per batch. `NN_MULTIPROCESSING_MAX_CHILD_TIME` bounds child runtime. See [Postprocessing](Postprocessing) for concurrency, batch limits and safe reprocessing.

The collections/binaries/parts pipeline also reads `CBP_HEADER_CHUNK_SIZE`, `CBP_SQL_CHUNK_SIZE`, `CBP_RECONCILE_BATCH_SIZE` and `CBP_NZB_STREAM_ROWS`. Treat these as workload tuning controls. Leave `CBP_STORAGE_MIGRATION_EXECUTE=false` during normal operation; it is an explicit maintenance migration opt-in.

## IRC scraping

Supported environment keys are `SCRAPE_IRC_USERNAME`, `SCRAPE_IRC_SERVER`, `SCRAPE_IRC_PORT`, `SCRAPE_IRC_TLS` and `SCRAPE_IRC_PASSWORD`. Channel definitions live in `config/irc_settings.php`; `SCRAPE_IRC_CHANNELS`, `SCRAPE_IRC_ENABLED` and `SCRAPE_IRC_REALNAME` are not read there. See [IRC Pre Channels](IRC-Pre-Channels) for channel and runtime enablement.

## HTTPS, passkeys and proxies

Set `APP_URL` to the externally reachable HTTPS URL and `SESSION_SECURE_COOKIE=true` once HTTPS is configured. Passkey options are in `config/passkeys.php`; `PASSKEY_RELYING_PARTY_ID` is a domain only, without a scheme or path. The default empty authenticator attachment permits different authenticator types; `PASSKEY_RESIDENT_KEY` and `PASSKEY_USER_VERIFICATION` default to `preferred` in `.env.example`.

Review `TRUST_CLOUDFLARE` and `TRUSTED_PROXIES` for your actual ingress topology. Do not blindly trust arbitrary client-supplied forwarding headers. The proxy-download restrictions are opt-in via `BLOCK_PROXY_INDEXER_APPS` and `PROXY_DETECTION_ENABLED`; their configured scope concerns direct indexer-proxy NZB fetches, so inspect the code and your clients before enabling them.

## Monitoring

`MONITORING_ENABLED=false` is the default. The optional Prometheus/Grafana stack uses `GRAFANA_URL`, `GRAFANA_JWT_PRIVATE_KEY_PATH`, `GRAFANA_AUTH`, `GRAFANA_JWT_TTL` and `MONITORING_PUSHGATEWAY_URL`. Use the [repository's monitoring setup](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/docker/monitoring/README.md), rather than exposing Grafana or its supporting services directly.

The scheduler drives service health checks, metrics and maintenance. `PULSE_ENABLED` controls Pulse recording; Sentry is optional via `SENTRY_LARAVEL_DSN`, with privacy/volume controls in `config/sentry.php`.

## Apply configuration changes

After editing `.env` or config files:

```bash
php artisan config:clear
php artisan config:cache
```

Restart affected long-running tmux and queue workers so they load the new values. For supervised Horizon, `php artisan horizon:terminate` lets its process manager start a fresh instance. Plain queue workers use `php artisan queue:restart`; ensure they also have a process manager. A worker restart does not install or start that manager.

For a production deployment, the checked-in Composer shortcut caches configuration, routes, views and events:

```bash
composer run production-optimize
```

After route changes, refresh `php artisan route:cache`, including when enabling current API routes. Admin settings use their own typed configuration cache; do not confuse it with Laravel's compiled configuration cache.

## Source reference

Checked against commit [`b105320`](https://github.com/NNTmux/newznab-tmux/commit/b10532027a5f6e9a38e1cb56c004d706f6f94b96): [environment template](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/.env.example), [config files](https://github.com/NNTmux/newznab-tmux/tree/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config), [settings catalog](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Support/Configuration/SettingsPageCatalog.php), [web routes](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/routes/web.php), and [scheduler](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/routes/console.php).
