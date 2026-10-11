# Search Engines

Validated against [`master` at `b10532027a5f`](https://github.com/NNTmux/newznab-tmux/commit/b10532027a5f6e9a38e1cb56c004d706f6f94b96) on 2026-10-11. Commands below run from the NNTmux application root, with its dependencies installed and database configured. They were checked against source; they are not a record of a live deployment test.

## Choose a search driver

NNTmux implements two drivers: **Manticore Search** (the default) and **Elasticsearch**. Select one with `SEARCH_DRIVER=manticore` or `SEARCH_DRIVER=elasticsearch`. The active configuration is [`config/search.php`](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/search.php), which is used by the search service, its clients, and the index commands.

- Release search supports indexed text, category/group/date/size filters, external media IDs, and media-information fields
- Manticore uses lexical search, field weights, quoted phrases, exclusions, and optional exact-first/fuzzy-second retrieval
- Release results use the requested sort; the default is newest first (`postdate_ts DESC, id DESC`), not relevance-score order
- Both drivers have autocomplete and suggestions. The sample environment explicitly disables fuzzy fallback for both drivers; enable it deliberately if wanted
- Search is not a vector/embedding service. See the [lexical-search architecture decision](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/docs/adr/0001-manticore-lexical-search.md)

MySQL `LIKE` fallback is **disabled by default**. `MYSQL_SEARCH_FALLBACK=true` enables the application's bounded fallback paths; it is not a substitute for a healthy, populated search backend. This setting is read by [`config/nntmux.php`](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/nntmux.php) even though it is not listed in the sample environment.

## Configuration

Use the following values for an application and search daemon on the same host. When the application runs in a container, use the search service's reachable hostname instead of `localhost` (for example, `manticore` or `elasticsearch`).

### Common settings

```dotenv
SEARCH_DRIVER=manticore
SEARCH_INDEX_GENERATION=1
SEARCH_CURSOR_TTL_MINUTES=15
```

Increment `SEARCH_INDEX_GENERATION` after a search-schema/index cutover to invalidate old API v2 cursors and generation-scoped caches. API v2 accepts an empty `cursor` to start cursor pagination and returns `pagination.next_cursor`; cursors default to a 15-minute lifetime. See [search maintenance and performance](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/docs/search-performance.md).

After changing `.env`, clear or rebuild Laravel's cached configuration and restart long-running application/queue/processing workers so they read the new values:

```bash
php artisan config:clear
# If this installation uses cached production configuration:
php artisan config:cache
```

Select the matching `SEARCH_DRIVER` **before** running population commands. Several population operations use the active `Search` facade, so an engine flag does not safely override a different active driver.

### Manticore

These connection and feature values match [`.env.example`](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/.env.example):

```dotenv
SEARCH_DRIVER=manticore
MANTICORESEARCH_HOST=localhost
MANTICORESEARCH_PORT=9308
MANTICORESEARCH_SCHEME=http
MANTICORESEARCH_USERNAME=
MANTICORESEARCH_PASSWORD=
MANTICORESEARCH_TOKEN=
MANTICORESEARCH_HOSTS=
MANTICORESEARCH_RETRIES=2
MANTICORESEARCH_RETRY_ATTEMPTS=2
MANTICORESEARCH_RETRY_DELAY_MS=100
MANTICORESEARCH_FUZZY_ENABLED=false
MANTICORESEARCH_AUTOCOMPLETE_ENABLED=true
MANTICORESEARCH_AUTOCOMPLETE_MIN_LENGTH=2
MANTICORESEARCH_AUTOCOMPLETE_MAX_RESULTS=10
MANTICORESEARCH_SUGGEST_ENABLED=true
MANTICORESEARCH_SUGGEST_MAX_EDITS=4
```

The application uses HTTP on port **9308**; port **9306** is the separate MySQL-compatible SQL endpoint used by diagnostic examples below. Use `MANTICORESEARCH_SCHEME=https` where TLS is configured. Optional bearer-token authentication takes precedence over username/password. `MANTICORESEARCH_HOSTS` can contain comma-separated endpoints such as `host1:9308,host2:9308`; configuring multiple connections does not itself replicate tables. See the [client factory](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/Search/Support/ManticoreClientFactory.php).

Default table names are configurable through these environment variables:

| Logical index | Variable | Default table |
| --- | --- | --- |
| Releases | `MANTICORESEARCH_INDEX_RELEASES` | `releases_rt` |
| PreDB | `MANTICORESEARCH_INDEX_PREDB` | `predb_rt` |
| Movies | `MANTICORESEARCH_INDEX_MOVIES` | `movies_rt` |
| TV shows | `MANTICORESEARCH_INDEX_TVSHOWS` | `tvshows_rt` |
| Music | `MANTICORESEARCH_INDEX_MUSIC` | `music_rt` |
| Books | `MANTICORESEARCH_INDEX_BOOKS` | `books_rt` |
| Games | `MANTICORESEARCH_INDEX_GAMES` | `games_rt` |
| Console | `MANTICORESEARCH_INDEX_CONSOLE` | `console_rt` |
| Steam | `MANTICORESEARCH_INDEX_STEAM` | `steam_rt` |
| Anime | `MANTICORESEARCH_INDEX_ANIME` | `anime_rt` |

Additional active-driver defaults include `MANTICORESEARCH_MAX_MATCHES=10000`, `MANTICORESEARCH_CACHE_MINUTES=5`, `MANTICORESEARCH_AUTOCOMPLETE_CACHE_MINUTES=10`, `MANTICORESEARCH_FUZZY_MAX_DISTANCE=2`, and `MANTICORESEARCH_FUZZY_LAYOUTS=us`. These defaults are defined in `config/search.php`; not every variable appears in `.env.example`. The sample's older `MANTICORESEARCH_AUTOCOMPLETE_CACHE` spelling belongs to the separate legacy configuration and is not the active driver's cache-duration key.

### Elasticsearch

```dotenv
SEARCH_DRIVER=elasticsearch
ELASTICSEARCH_HOST=localhost
ELASTICSEARCH_PORT=9200
ELASTICSEARCH_SCHEME=http
ELASTICSEARCH_USER=
ELASTICSEARCH_PASS=
ELASTICSEARCH_FUZZY_ENABLED=false
ELASTICSEARCH_AUTOCOMPLETE_ENABLED=true
ELASTICSEARCH_AUTOCOMPLETE_MIN_LENGTH=2
ELASTICSEARCH_AUTOCOMPLETE_MAX_RESULTS=10
ELASTICSEARCH_SUGGEST_ENABLED=true
```

The active configuration additionally reads `ELASTICSEARCH_TIMEOUT` (10 seconds), `ELASTICSEARCH_CONNECT_TIMEOUT` (5 seconds), `ELASTICSEARCH_RETRIES` (2), `ELASTICSEARCH_CACHE_MINUTES` (5), and `ELASTICSEARCH_AUTOCOMPLETE_CACHE_MINUTES` (10). Fuzzy defaults, when enabled, are `ELASTICSEARCH_FUZZY_FUZZINESS=AUTO`, `ELASTICSEARCH_FUZZY_PREFIX_LENGTH=2`, and `ELASTICSEARCH_FUZZY_MAX_EXPANSIONS=50`.

Default index names are `releases`, `predb`, `movies`, `tvshows`, `music`, `books`, `games`, `console`, `steam`, and `anime`. They are defined in `search.drivers.elasticsearch.indexes`; there is no single `ELASTICSEARCH_INDEX` variable. Use `ELASTICSEARCH_USER` and `ELASTICSEARCH_PASS`, not `ELASTICSEARCH_USERNAME`/`ELASTICSEARCH_PASSWORD`. Settings in the older `config/elasticsearch.php` do not automatically configure the active client; see the [service provider](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Providers/SearchServiceProvider.php) and [client factory](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/Search/Support/ElasticsearchClientFactory.php).

**Default distinction:** when fuzzy variables are entirely absent, `config/search.php` defaults both to `true`. A fresh `.env` copied from the current sample sets both to `false`. Set them explicitly to avoid changing behavior accidentally during an upgrade.

## Installation and service configuration

Use the deployment instructions that match the installation rather than mixing native-package and container paths:

- The [native Ubuntu installer](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/README.md#native-bare-metal-installation) targets Manticore **28.4.4** or Elasticsearch **8.19.0**. The [package role](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/infra/ansible/roles/packages/tasks/main.yml) configures signed package repositories and version selection
- The [cloud Compose deployment](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/deploy/cloud/compose.yaml) pins `manticoresearch/manticore:28.4.4`
- The older [`docker-compose.yml.prod-dist`](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/docker-compose.yml.prod-dist) still uses Manticore `latest` and Elasticsearch `8.17.0`. Do not mistake these for the newer deployment pins. Review and pin the intended image before an upgrade
- For Compose installations using profiles, the service profile is `manticore` or `elasticsearch`. The [Makefile](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/Makefile) derives `COMPOSE_PROFILES` from `SEARCH_DRIVER` unless overridden; keep explicit profile settings consistent

[`composer.lock`](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/composer.lock) records the official Manticore PHP client **4.0.1** and Elasticsearch PHP client **8.19.0**. These client versions are distinct from the server versions.

For native Manticore, use the repository's [`config/manticore.conf`](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/manticore.conf) or the appropriate deployment template as a starting point. Dynamic RT tables need a writable `data_dir`. Review listener addresses, file paths, ownership, and resource limits for the host before applying it. Do not expose anonymous search endpoints to the public internet.

The repository config sets `max_open_files=524288`. On package installations, the effective `systemd` `LimitNOFILE` must be at least that high; Docker `ulimits` do not configure a native service. The [Ubuntu package operations guide](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/docs/manticore-ubuntu-package.md) provides the override, live-process checks, and binlog-replay recovery procedure.

## Create and populate Manticore indexes

For an initial setup with `SEARCH_DRIVER=manticore`:

```bash
# Creates missing tables; preserves existing tables and their data
php artisan manticore:create-indexes

# Populate all ten logical indexes from the database
php artisan nntmux:populate --manticore --all

# Inspect schema/settings and check populated data
php artisan manticore:inspect
php artisan nntmux:check-index --manticore --releases
php artisan nntmux:check-index --manticore --predb
```

**Population is a rebuild operation:** Manticore population truncates the selected tables before reading the database. Do not schedule it as an incremental update. Run it with search writers paused and understand that the selected indexes are incomplete until population finishes.

To populate individual indexes, use one or more flags:

```bash
php artisan nntmux:populate --manticore --releases --predb
php artisan nntmux:populate --manticore --movies --tvshows
php artisan nntmux:populate --manticore --music --books --games --console --steam --anime
```

`--count=5000` controls the database chunk size and `--batch-size=5000` controls bulk batches. The ordinary command advertises `--parallel=4`, but the current implementation does not consume that option; use the separate offset command for actual parallel population. See the [population implementation](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxPopulateSearchIndexes.php).

### Parallel release or PreDB population

```bash
php artisan nntmux:offset-populate --manticore --releases --parallel=4 --batch-size=5000 --memory-limit=2G
php artisan nntmux:offset-populate --manticore --predb --parallel=4 --batch-size=5000 --memory-limit=2G
```

The [offset command](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxOffsetPopulate.php) supports only **one** of `--releases` or `--predb` per invocation. It clears the target index before spawning workers; it is not incremental. Its defaults are `--parallel=8`, `--batch-size=10000`, and `--memory-limit=4G` **per worker**. Choose concurrency and memory limits for the server. Pause writers so offset ranges do not shift while workers read the database. `--elastic` selects the Elasticsearch variant, with the same restrictions.

## Create and populate Elasticsearch indexes

With `SEARCH_DRIVER=elasticsearch`:

```bash
# Create only absent indexes, preserving existing data and mappings
php artisan nntmux:create-es-indexes --create-missing

# Populate implemented release/PreDB paths
php artisan nntmux:populate --elastic --releases --predb

# Populate supported secondary metadata paths as needed
php artisan nntmux:populate --elastic --music --books --games --console --steam --anime

php artisan nntmux:check-index --elastic --releases
php artisan nntmux:check-index --elastic --predb
```

**Destructive default:** running `php artisan nntmux:create-es-indexes` **without** `--create-missing` deletes and recreates all ten configured indexes. Use that mode only for a planned maintenance rebuild with backups and a complete repopulation plan. `--create-missing` does not update mappings of an existing index. See the [creation command](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxCreateESIndexes.php).

**Current source limitations:**

- `nntmux:populate` accepts `--elastic --movies`, `--elastic --tvshows`, and `--elastic --all`, but has no `elasticMovies()` or `elasticTvshows()` implementation at the pinned revision. Those selections report unimplemented methods; `--all` can partially populate other indexes before finishing with failure
- `nntmux:create-media-indexes --populate` calls those same missing Elasticsearch population paths; it is not a workaround. Plan an explicit metadata backfill solution before destroying populated movie/TV indexes
- The ordinary Elasticsearch release population currently targets the literal `releases` name. Keep the default name when using it; changing the configured release index alone does not redirect that population path
- Ordinary Elasticsearch release and PreDB population upserts source rows without first clearing all old documents. Secondary metadata population truncates its selected indexes. Use a reviewed rebuild for stale/deleted documents; do not assume every population flag has identical clearing behavior
- The legacy `nntmux:reindex_es` wrapper references `misc/elasticsearch/` scripts that are absent from this revision. Use the current create/populate commands instead

Always review command output and backend document counts. A successful shell exit alone is not proof that every document was indexed.

## Safe schema changes and upgrades

Changes to indexed token settings or incompatible field types require rebuilding affected tables. Manticore's [`ManticoreIndexRegistry`](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/Search/Support/ManticoreIndexRegistry.php) is the canonical schema. It includes the release projection, external IDs, episode/category fields, and media-information fields.

In particular, release `passwordstatus` and `haspreview` must be signed `bigint` attributes. Older unsigned `integer` columns can turn `-1` into a large positive value and hide releases under normal filters. Adding unrelated fields does not repair an incompatible type.

### Manticore maintenance procedure

1. Save `php artisan manticore:inspect --json` output. Back up the database and search storage using a consistent, stopped-daemon backup or supported Manticore backup tooling. Record the server version and deployment configuration
2. Arrange a maintenance window. Stop processing with `php artisan tmux:stop` and pause queue workers, scheduled writers, and other services that update search. Merely terminating Horizon is not a lasting pause if its supervisor restarts it
3. Upgrade the daemon if needed, and confirm connectivity before dropping tables
4. Rebuild only the affected logical table(s), or every table when the upgrade requires it
5. Repopulate every dropped table, inspect compatibility, compare counts, and test representative searches
6. Increment `SEARCH_INDEX_GENERATION`, refresh cached configuration, and restart long-running workers before resuming processing

For a **release-only** schema rebuild:

```bash
php artisan manticore:create-indexes --drop --index=releases
php artisan nntmux:populate --manticore --releases
php artisan manticore:inspect
php artisan nntmux:search-reconcile --all --dry-run
```

For a **complete** schema rebuild:

```bash
# WARNING: drops all ten configured search tables
php artisan manticore:create-indexes --drop
php artisan nntmux:populate --manticore --all
php artisan manticore:inspect
php artisan nntmux:search-reconcile --all --dry-run
```

`--index` uses logical names such as `releases` and `predb`, not physical names such as `releases_rt`. It is repeatable: `--index=releases --index=predb`. Without `--drop`, existing tables are preserved rather than migrated. [`manticore:inspect`](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/InspectManticore.php) checks all configured tables, not only the one just rebuilt, and returns failure if required columns/settings are missing or incompatible.

For the **28.4.4 upgrade**, follow the [dedicated maintenance guide](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/docs/manticore-28-upgrade.md), which calls for rebuilding every configured table. Do not reuse data files written by 28.4.4 with an older daemon. Roll back by stopping the daemon, restoring the pre-upgrade storage backup, and using the exact server version recorded with that backup.

Do not resume normal writers after a failed population or validation. Resolve the failure or restore the compatible backup first.

## PreDB matching and migration

PreDB is a separate index used by release-name matching, not just a release search field. Both drivers return normalized `id`, `title`, `filename`, and `source` hits. Exact creation-time matching checks a case-insensitive full title or filename and verifies the candidate against the current database row. A missing or stale search document therefore matters even when the PreDB database table is populated. See [`Predb::matchPre`](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Models/Predb.php) and [`PredbSearchDocument`](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Support/PredbSearchDocument.php).

### Manticore PreDB

The current schema makes `title` and `filename` searchable text with stored attributes and keeps `source` as a string. Inspect and, if necessary, rebuild only PreDB during a maintenance window:

```bash
php artisan manticore:inspect
php artisan manticore:create-indexes --drop --index=predb
php artisan nntmux:populate --manticore --predb
php artisan nntmux:check-index --manticore --predb
```

The drop command deletes the old PreDB search documents; the database table is the population source. Do not drop unrelated search tables merely to refresh PreDB.

### Elasticsearch PreDB

Exact matching uses lowercased keyword fields `title_exact` and `filename_exact`. The ordinary population path adds these mappings and rewrites every source PreDB document with their values:

```bash
php artisan nntmux:create-es-indexes --create-missing
php artisan nntmux:populate --elastic --predb
php artisan nntmux:check-index --elastic --predb
```

Adding mappings alone does not backfill existing documents. `--create-missing` preserves all existing indexes; do not omit that flag for a PreDB-only migration. If an existing exact field has an incompatible mapping type, investigate and plan the affected-index rebuild rather than deleting every search index.

## Ongoing synchronization and repair

Release creation, relevant updates, and deletion synchronize through application code. The [release observer](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Observers/ReleaseObserver.php) schedules its synchronization after the database transaction commits. Other release-processing and metadata paths also update search. Direct SQL or bulk updates outside these paths can leave indexes stale.

The scheduler is defined in [`routes/console.php`](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/routes/console.php). It already runs `nntmux:search-repair --limit=100` every minute with overlap protection. Run the normal Laravel scheduler for the deployment; do not add the obsolete five-minute index-rebuild cron from older wiki revisions.

```bash
# Inspect due failed release writes without changing the index
php artisan nntmux:search-repair --dry-run --limit=100

# Retry due failed updates/deletes
php artisan nntmux:search-repair --limit=100
```

Repair consumes due unresolved rows in `search_index_failures`; the Manticore release driver records these failures. It is not a full audit of every document or every metadata index. Keep database migrations current so the failure table exists.

### Manticore release diagnostics

```bash
# Compare a specific release ID or GUID with its indexed document
php artisan nntmux:search-diag 12345 --show-fields

# Find candidate database releases by name, then inspect their documents
php artisan nntmux:search-diag --name='Example.Release' --limit=20 --show-fields

# Find missing documents for recently added releases
php artisan nntmux:search-reconcile --since=24h --dry-run

# Repair missing documents in that window
php artisan nntmux:search-reconcile --since=24h --reindex

# Audit all releases and indexed documents without writes
php artisan nntmux:search-reconcile --all --orphans --dry-run

# Repair missing documents and remove indexed IDs absent from the database
php artisan nntmux:search-reconcile --all --orphans --reindex
```

Both `search-diag` and `search-reconcile` require `SEARCH_DRIVER=manticore`. Reconciliation checks presence, not every field of an existing document. `--since` filters by release **adddate**, not last modification time; `--all` removes that time restriction. Defaults are `--since=24h`, `--chunk=1000`, and `--in-batch=500`. Use diagnostics or a controlled repopulation for existing documents with stale fields. See the [diagnostic](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxSearchDiag.php), [reconciliation](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxSearchReconcile.php), and [repair](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxSearchRepair.php) commands.

## Checks and troubleshooting

### Connectivity, schema, and counts

```bash
php artisan manticore:inspect --json
php artisan nntmux:check-index --manticore --releases
php artisan nntmux:check-index --manticore --predb
# Or, for Elasticsearch:
php artisan nntmux:check-index --elastic --releases
php artisan nntmux:check-index --elastic --predb
```

`check-index` supports each logical index flag but checks one selected index per invocation; it has no `--all` flag. Read its reported status/count and errors rather than relying only on its exit code.

For a local, unauthenticated Manticore SQL listener using default table names:

```bash
mysql --protocol=tcp -h 127.0.0.1 -P 9306 -e "SHOW TABLES"
mysql --protocol=tcp -h 127.0.0.1 -P 9306 -e "DESCRIBE releases_rt"
mysql --protocol=tcp -h 127.0.0.1 -P 9306 -e "SELECT COUNT(*) FROM releases_rt"
mysql --protocol=tcp -h 127.0.0.1 -P 9306 -e "SELECT id, searchname FROM releases_rt WHERE MATCH('ubuntu') ORDER BY postdate_ts DESC, id DESC LIMIT 10"
```

For local, unauthenticated Elasticsearch with the default index names:

```bash
curl -fsS 'http://127.0.0.1:9200/_cluster/health?pretty'
curl -fsS 'http://127.0.0.1:9200/_cat/indices?v'
curl -fsS 'http://127.0.0.1:9200/releases/_count?pretty'
curl -fsS 'http://127.0.0.1:9200/predb/_mapping?pretty'
```

Adapt transport, authentication, hostname, and index names to the installation. Never publish credentials in diagnostic output.

### Empty or incomplete results

1. Check the active driver, cached configuration, connection settings, and matching Compose profile
2. Confirm that the configured table/index exists and contains documents; do not query `releases` on Manticore when the application uses `releases_rt`
3. On Manticore, inspect schema compatibility, especially signed status fields. Diagnose a known release and check application logs for failed writes
4. Check release filters such as category, group, age, size, and password status. A document's presence alone does not mean it should pass the current search
5. Reconcile missing Manticore releases or rebuild the affected index only when necessary

### Connection refused or daemon startup failure

Check the actual deployment's service/container logs and listeners. Native examples:

```bash
sudo systemctl status manticore --no-pager
sudo journalctl -u manticore -n 100 --no-pager
# Or:
sudo systemctl status elasticsearch --no-pager
ss -tlnp | grep -E ':9308|:9200'
```

For native Manticore `Too many open files` during binlog replay, follow the [package operations guide](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/docs/manticore-ubuntu-package.md). Verify both the systemd limit and `/proc/<searchd-pid>/limits`. Do not delete binlogs or repeatedly restart a crashing daemon as the first response; preserve logs and consistent backups before recovery.

### Optimization and performance

```bash
# Operates on the configured active driver
php artisan nntmux:populate --optimize
```

This is a maintenance operation, not population. For Manticore it flushes and optimizes configured tables; for Elasticsearch it force-merges and refreshes release and PreDB indexes. Run only when appropriate for the workload, and inspect backend logs for errors. Do not blindly schedule force merges on a busy write-heavy service.

Measure the same queries, filters, offsets, and cache states before and after tuning. Use the [performance guide](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/docs/search-performance.md) and [Manticore relevance fixture](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/tests/Fixtures/Search/manticore-relevance-v1.json) for repeatable checks rather than assuming a generic RAM/thread setting fits every host.

## Replacing older wiki instructions

The following older names are not the current configuration/command interface:

| Older guidance | Current replacement |
| --- | --- |
| `SEARCH_ENGINE` | `SEARCH_DRIVER` |
| `MANTICORE_HOST`, `MANTICORE_PORT`, `MANTICORE_INDEX` | `MANTICORESEARCH_HOST`, `MANTICORESEARCH_PORT`, per-index `MANTICORESEARCH_INDEX_*` variables |
| `ELASTICSEARCH_USERNAME`, `ELASTICSEARCH_PASSWORD`, `ELASTICSEARCH_INDEX` | `ELASTICSEARCH_USER`, `ELASTICSEARCH_PASS`, configured logical index names |
| `nntmux:index-manticore`, `nntmux:index-elasticsearch` | Current create/populate commands above |
| `nntmux:manticore-optimize` | `nntmux:populate --optimize` |
| `--fresh`, `--update`, `--table=releases` on the old index commands | Explicit, documented creation/population/repair workflows |
| A five-minute index-update task in `app/Console/Kernel.php` | Existing synchronization and the scheduler in `routes/console.php` |
| A `searchsynced` field as a health check | Index inspection, release diagnostics, reconciliation, and failed-write repair |
