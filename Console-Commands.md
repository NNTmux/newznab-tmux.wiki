# Console Commands

Run Artisan from the NNTmux project root, using the same PHP installation and application configuration as your deployment. This reference is checked against [NNTmux commit `b105320`](https://github.com/NNTmux/newznab-tmux/tree/b10532027a5f6e9a38e1cb56c004d706f6f94b96); command links below point to the implementation at that revision.

```bash
php artisan list
php artisan help tmux:start
php artisan nntmux:populate --help
```

Tables omit the `php artisan` prefix. `UPPERCASE` denotes a value to replace; `[brackets]` denote optional arguments and are not typed literally. Positional arguments are significant: a group name, GUID, IMDb ID, or video ID is not automatically an option such as `--group` or `--guid`. Use the installed command's `--help` when running a different revision.

> **Operational safety:** Most processing commands write to the database and can contact NNTP or metadata providers. A command is not read-only merely because its name sounds diagnostic. Preview flags differ by command (`--dry-run`, `--test`, or omission of `--delete`/`--execute`). Back up the database and relevant files before resets, deletions, migrations, or index rebuilds. Stop tmux and any other writers during a maintenance rebuild. Do not copy an entire section as a single execution plan.

See [Configuration](Configuration), [Postprocessing](Postprocessing), [Search Engines](Search-Engines), [TV and Movie Processing](TV-Movie-Processing), and [API v2](NNTmux-API-version-2) for the associated workflows.

## Contents

- [Tmux processing engine](#tmux-processing-engine)
- [Update and backfill](#update-and-backfill)
- [Release processing and naming](#release-processing-and-naming)
- [Postprocessing, profiling, and retries](#postprocessing-profiling-and-retries)
- [TV and movie processing](#tv-and-movie-processing)
- [Multiprocessing](#multiprocessing)
- [Search engines](#search-engines)
- [Imports and PreDB](#imports-and-predb)
- [Database and file maintenance](#database-and-file-maintenance)
- [Users, roles, and retention](#users-roles-and-retention)
- [Monitoring and diagnostics](#monitoring-and-diagnostics)
- [Installation and updates](#installation-and-updates)
- [Queues and framework caches](#queues-and-framework-caches)
- [Metadata utilities](#metadata-utilities)
- [Scheduler](#scheduler)

## Tmux processing engine

| Command | Purpose and important options |
|---|---|
| [`tmux:start`][TmuxStart] | Start processing; `--session=NAME`, `--attach`. **`--force` restarts an existing session** through the stop command; it is not a second independent worker set |
| [`tmux:stop`][TmuxStop] | Stop the selected session; `--session=NAME`, `--timeout=5` for worker cleanup, `--force` to skip confirmation |
| [`tmux:attach`][TmuxAttach] | Attach to the configured session, or use `--session=NAME` |
| [`tmux:monitor`][TmuxMonitor] | Run the pane manager; normally started by `tmux:start`. `--reset-collections` changes collection timestamps; `--ready-channel` is an internal startup option |
| [`tmux:health-check`][TmuxHealthCheck] | Check session/monitor health; `--session=NAME`, `--require-session`, `--auto-restart` |

```bash
php artisan tmux:start --attach
php artisan tmux:health-check
php artisan tmux:health-check --session=nntmux --require-session
php artisan tmux:stop --timeout=30
```

Replace `nntmux` if you configured another session name. A normal health check can succeed when processing was intentionally stopped. `--require-session` instead tests whether the exact session exists, without the monitor checks. `--auto-restart` can restore a missing session or dead monitor when processing should be running; a stale heartbeat on a still-live monitor is reported without killing that pane.

The default prefix in [`config/tmux.php`](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/tmux.php) is `Ctrl+A`. Press the prefix, then `d` to detach, `[` for copy/scroll mode, or `n` for the next window. Detaching leaves processing running.

For buffered versus streamed child output, worker limits, and processing modes, see [Postprocessing](Postprocessing) and [Configuration](Configuration). The monitor's yEnc decoder status and `nntmux:yenc-doctor` are covered in [RapidYenc](RapidYenc).

## Update and backfill

| Command | Purpose and argument requirements |
|---|---|
| [`update:binaries [GROUP] [MAX]`][UpdateBinaries] | Download headers for a named group, or all active groups when omitted; optional maximum header count |
| [`update:backfill [MODE] [QUANTITY]`][UpdateBackfill] | `MODE` defaults to `all`; also supports `alph`, `date`, `safe`, or an `alt.binaries.*` group name |
| [`backfill:group GROUP [TYPE] [QUANTITY]`][BackfillGroup] | Group name required; `TYPE` defaults to `1` (interval), or `2` (all) |
| [`group:update-all GROUP_ID`][UpdatePerGroup] | Run the update/backfill/release/postprocessing cycle for a numeric group ID |
| [`group:update-headers GROUP`][UpdateGroupHeaders] | Update one group's article headers; group name required |
| [`groups:update`][GroupsUpdate] | Refresh first/last article numbers for active groups |
| [`articles:get-range MODE GROUP FIRST LAST`][GetArticleRange] | Download a specified article range; `MODE` is `binaries` or `backfill` |
| [`binaries:part-repair GROUP`][PartRepair] | Repair missing parts for a named group |

```bash
php artisan update:binaries
php artisan update:binaries alt.binaries.teevee 100000
php artisan backfill:group alt.binaries.teevee 1 100000
php artisan group:update-headers alt.binaries.movies
php artisan group:update-all 123
php artisan update:backfill date 200000
```

For `update:backfill`, `alph`, `date`, and `safe` require a numeric quantity. `all` is accepted without a quantity; a group can be given with or without one. Review configured retention/backfill targets before downloading a large historical range.

## Release processing and naming

| Command | Purpose and important options |
|---|---|
| [`releases:process [GROUP_ID]`][ProcessReleasesCommand] | Create/process releases for one numeric group ID, or all groups |
| [`releases:fix-names METHOD`][FixReleaseNames] | Method number **3–20 is required**. Names are only updated with `--update`; `--set-status` separately marks rows checked. `--category=other`, `all`, or `predb_id`; `--show` displays details |
| [`releases:fix-names-group TYPE`][ReleasesFixNamesGroup] | `standard` or `predbft`; `--guid-char=CHAR`, `--limit=1000`, `--thread=1`, `--workers=1` |
| [`releases:fix-nzbsplit`][FixNzbSplitNames] | Repair NZBSPLIT-wrapped names and recategorize; preview with `--dry-run`, include already renamed rows with `--include-renamed` |
| [`nntmux:recategorize-releases`][RecategorizeReleases] | Choose `--misc`, `--all`, `--group=`, `--groups=`, `--category=`, or `--categories=`; **`--test` previews without updates** |
| [`nntmux:find-size-mismatches`][FindSizeMismatchedReleases] | Compare release size with file totals; `--threshold=20`, `--limit=100`, `--season-pack`, `--direction=any`/`bigger`/`smaller`. `--rename` changes affected names |

Naming methods come in recent/all pairs: 3/4 NFO, 5/6 filename, 7/8 PAR2, 9/10 media identifiers, 11/12 specialized adult filenames, 13/14 SRR, 15/16 PAR2 hashes, 17/18 MediaInfo movie names, and 19/20 CRC32. PAR2 methods 7/8 use NNTP.

```bash
# Preview candidate name fixes; do not add --set-status to a read-only inspection
php artisan releases:fix-names 3 --show
php artisan releases:fix-nzbsplit --dry-run
php artisan nntmux:recategorize-releases --misc --test
php artisan nntmux:find-size-mismatches --direction=bigger
```

Deletion commands are grouped under [Database and file maintenance](#database-and-file-maintenance).

## Postprocessing, profiling, and retries

The three dispatch commands use **different type names**. They are not interchangeable:

| Work | `update:postprocess TYPE` | `multiprocessing:postprocess TYPE` | `postprocess:guid TYPE CHAR` |
|---|---|---|---|
| Additional/archive/media work | `additional` | `add` | `additional` |
| NFO | `nfo` | `nfo` | `nfo` |
| Movies | `movies` | `mov` | `movie` |
| TV | `tv` | `tv` | `tv` |
| Anime | `anime` | `ani` | `anime` |
| Books | `book` | `boo` | `books` |
| Music | `music` | `mus` | `music` |
| Console games | `console` | `con` | `console` |
| PC games | `games` | `gam` | `games` |
| Books + music + console + games | `amazon` | `ama` | No combined type |
| All direct processing types | `all` | No `all` type | No `all` type |

| Command | Purpose and important options |
|---|---|
| [`update:postprocess TYPE [ECHO]`][UpdatePostProcess] | Direct entry point. `TYPE` is required; TV without a GUID bucket delegates to multiprocessing, including the TV stage of `all`. Optional echo argument is declared but is not read by this command |
| [`multiprocessing:postprocess TYPE [RENAMED]`][ProcessPostProcess] | Fan out workers; for `mov`/`tv`, `RENAMED` is `true` or `false` (default `false`) |
| [`postprocess:guid TYPE CHAR [RENAMED]`][PostProcessGuid] | Process a GUID bucket, **one lowercase character `a`–`f` or `0`–`9`, not a whole GUID**. Additional processing supports `--worker`, `--max-batches=4`, `--profile` |
| [`releases:additional [GUID]`][ProcessAdditionalGuid] | Process one release regardless of previous status; alternatively supply `--id=ID`. `--reset` resets key flags, `--no-progress` suppresses status, `--profile` reports timings/network/persistence |
| [`releases:fetch-samples --category=ID`][FetchSamples] | Exact category ID or comma-separated IDs required (parent IDs do not expand to subcategories); processes `jpgstatus=0` through additional processing **with reset**. `--limit=0`, `--chunk=500`, `--dry-run`, `--show-output` |
| [`nntmux:additional-diagnose`][AdditionalProcessingDiagnose] | Inspect backlog, claims, capacity, indexes, and temporary paths; `--json` for machine-readable results |
| [`releases:retry-archive-inspection`][RetryArchiveInspection] | Requeue eligible unreadable archives for one more additional-processing pass; `--limit=0`, `--dry-run` |
| [`books:requeue-failed`][RequeueFailedBooks] | Reset unmatched/exhausted book lookups and normalize eligible obfuscated names; `--dry-run`, `--limit=0`, `--only-obfuscated`, `--normalize-obfuscated-all` |

```bash
php artisan nntmux:additional-diagnose --json
php artisan update:postprocess movies
php artisan multiprocessing:postprocess boo
php artisan multiprocessing:postprocess tv true
php artisan postprocess:guid additional a --worker --max-batches=4 --profile
php artisan releases:additional --id=123 --profile
php artisan releases:retry-archive-inspection --dry-run --limit=100
php artisan books:requeue-failed --dry-run --limit=100
php artisan releases:fetch-samples --category=2040 --dry-run --limit=20
```

`postprocess:guid ... --profile` emits a JSON performance record per additional batch; profiling still **runs processing**. The direct one-release command reports stage, network, and persistence metrics. In worker mode, the additional GUID command drains bounded batches, stops when no claims remain or its deadline is reached, and avoids retrying the same release within that worker run.

Archive retry only selects rows with `passwordstatus=-1`, `haspreview=0`, `nzbstatus=1`, and no previous archive-retry timestamp. It marks them for later processing; it does not download/inspect them immediately. Book requeue similarly resets failed/exhausted lookup state; `--normalize-obfuscated-all` broadens name normalization beyond failed rows. See [Postprocessing](Postprocessing) for the pipeline and runtime settings.

## TV and movie processing

| Command | Purpose and important options |
|---|---|
| [`tv:reprocess GUID`][ReprocessTvRelease] | Rematch one release; `--reset` first clears existing show/episode IDs, `--debug` gives details |
| [`tv:reprocess-unmatched`][ReprocessUnmatchedTvReleases] | Retry releases with `videos_id=0`; `--limit=0`, `--dry-run`, `--debug`, `--sleep=0` (milliseconds) |
| [`tv:reprocess-missing-episodes`][ReprocessMissingEpisodes] | Retry matched shows lacking episode IDs; `--video-id=ID`, plus the same limit/dry-run/debug/sleep options |
| [`postprocess:tv-pipeline CHAR [RENAMED]`][PostProcessTvPipeline] | GUID first-character bucket required; `--mode=pipeline`, `parallel`, or `laravel` |
| [`nntmux:reset-tv-show VIDEO_ID`][NntmuxResetTvShowPostProcessing] | **Reset** all releases belonging to a local `videos.id`; preview with `--dry-run` |
| [`nntmux:fetch-movie IMDB_ID`][FetchMovieByImdb] | Fetch/update movie metadata; accepts an IMDb ID with or without the `tt` prefix |
| [`movie:reverify-matches`][MovieReverifyMatches] | Recheck existing IMDb matches against release title/year; `--dry-run`, `--limit=N` |

```bash
php artisan tv:reprocess-unmatched --dry-run --limit=100
php artisan tv:reprocess-missing-episodes --video-id=12345 --dry-run
php artisan nntmux:reset-tv-show 12345 --dry-run
php artisan postprocess:tv-pipeline a --mode=pipeline
php artisan nntmux:fetch-movie tt1234567
php artisan movie:reverify-matches --dry-run --limit=100
```

A local `videos.id` is different from a TVDB, TMDB, or TVMaze provider ID. Consult [TV and Movie Processing](TV-Movie-Processing) before broad rematching. The former `nntmux:process-adult` example is not a command implemented in this revision.

## Multiprocessing

Tmux invokes these entry points as part of its orchestration. Avoid starting a second manual processing run over the same work unintentionally.

| Command | Purpose |
|---|---|
| [`multiprocessing:binaries [MAX]`][ProcessBinaries] | New headers for active groups; `MAX` defaults to `0` (no limit per group) |
| [`multiprocessing:backfill [LIMIT]`][ProcessBackfill] | Backfill-enabled groups; optional article-count limit |
| [`multiprocessing:releases`][ProcessReleasesMulti] | Release creation, unwanted-release removal, and categorization |
| [`multiprocessing:postprocess TYPE [RENAMED]`][ProcessPostProcess] | See the type mapping above; type is mandatory |
| [`multiprocessing:fixrelnames TYPE`][ProcessFixRelNames] | Type must be `standard` or `predbft` |
| [`multiprocessing:safe TYPE`][ProcessSafe] | Type must be `binaries` or `backfill` |
| [`multiprocessing:update-per-group`][ProcessUpdatePerGroup] | Header download, backfill, releases, and postprocessing per group |

## Search engines

Use [Search Engines](Search-Engines) for driver configuration, schema compatibility, rebuild procedures, and failure recovery. Select the intended engine explicitly for population/check commands and keep `SEARCH_DRIVER` aligned with the engine you are maintaining; some operations use the active `Search` facade internally.

### Inspect and repair

| Command | Purpose and important options |
|---|---|
| [`manticore:inspect`][InspectManticore] | Report Manticore version/schema compatibility; `--json` |
| [`nntmux:check-index --manticore --releases`][NntmuxCheckIndex] | Engine **and** one index flag required. Replace `--manticore` with `--elastic` for Elasticsearch |
| [`nntmux:search-diag ID_OR_GUID...`][NntmuxSearchDiag] | **Manticore only.** Compare database rows with indexed documents; alternatively `--name=TEXT`, with `--limit=20` and `--show-fields` |
| [`nntmux:search-reconcile`][NntmuxSearchReconcile] | **Manticore only.** Report missing documents, default `--since=24h`; `--all`, `--chunk=1000`, `--in-batch=500`, `--orphans`, `--dry-run` |
| [`nntmux:search-repair`][NntmuxSearchRepair] | Retry due rows in `search_index_failures`; `--limit=100`, `--dry-run`. Replays update **and delete** operations |
| [`nntmux:index-logs`][IndexLogs] | Tail application logs into the Manticore admin-log search index; repeatable `--file=PATH` relative to `storage/logs`. **`--reset` drops the log index and reindexes from the start** |

```bash
php artisan manticore:inspect --json
php artisan nntmux:check-index --manticore --releases
php artisan nntmux:search-diag --name="Example.Release" --limit=5 --show-fields
php artisan nntmux:search-reconcile --since=7d --orphans --dry-run
php artisan nntmux:search-repair --dry-run --limit=100
```

`search-reconcile` does not write unless `--reindex` is supplied. Combining `--reindex --orphans` also **deletes index documents with no corresponding database release**; `--dry-run` suppresses both actions. Its `--since` window scopes the release-row scan; orphan detection scans indexed IDs independently. `search-repair` writes by default and is scheduled every minute.

### Create, populate, or rebuild

| Command | Purpose and risk |
|---|---|
| [`manticore:create-indexes`][CreateManticoreIndexes] | Create configured tables; existing ones remain. Repeat `--index=LOGICAL_NAME` to limit selection. **`--drop` drops/recreates selected tables; without `--index`, all registered tables are selected** |
| [`nntmux:create-es-indexes --create-missing`][NntmuxCreateESIndexes] | Create missing Elasticsearch indexes while preserving existing ones. **Omitting `--create-missing` deletes/recreates existing indexes** |
| [`nntmux:create-media-indexes`][CreateMediaIndexes] | Create movie/TV indexes for the active driver. **`--drop` deletes existing indexes**; `--populate` invokes population afterward, subject to the Elasticsearch limitation below |
| [`nntmux:populate --manticore --releases`][NntmuxPopulateSearchIndexes] | Populate selected indexes; engine and one or more index flags (or `--all`) required. `--count=5000`, `--batch-size=5000`; see rebuild warning below |
| [`nntmux:offset-populate --manticore --releases`][NntmuxOffsetPopulate] | **Clears the target index** before parallel population. `--elastic` also supported; only `--releases` or `--predb`. `--parallel=8`, `--batch-size=10000`, `--memory-limit=4G` per worker |
| [`nntmux:offset-worker`][NntmuxOffsetWorker] | Internal offset population worker; engine/index flags required, plus `--offset`, `--limit`, `--worker-id`, `--batch-size`, `--memory-limit` |
| [`nntmux:update-releases-index`][UpdateReleasesIndexSchema] | Manticore release-schema/media-ID maintenance; `--add-fields`, `--update-media-ids`, `--batch-size=5000`, `--movies-only`, `--tv-only`, `--missing-only`, `--force` |
| [`nntmux:update-releases-index-es`][UpdateReleasesIndexSchemaES] | Elasticsearch counterpart; default batch size 1000. **`--recreate-index` deletes existing index data** |

Population/check flags are `--releases`, `--predb`, `--movies`, `--tvshows`, `--music`, `--books`, `--games`, `--console`, `--steam`, and `--anime`. `nntmux:check-index` checks one selected index, not every supplied flag; it has no `--all` option. Manticore table creation uses logical names such as `--index=releases`, not physical names such as `releases_rt`.

> **Population is not always additive.** All Manticore population targets are truncated before loading. Elasticsearch secondary targets (music, books, games, console, Steam, anime) are also truncated. Elasticsearch release/PreDB population bulk-indexes rows without first truncating those targets. Allow for unavailable or incomplete search results during rebuilds, and verify counts afterward. The normal population command declares `--parallel`, but its current implementation does not use that option to launch parallel workers; use the explicit offset-population command when appropriate.

> **Revision-specific limitations:** Although the population signature advertises movie/TV flags for both engines, `elasticMovies()` and `elasticTvshows()` are absent at this revision. `--elastic --movies`, `--elastic --tvshows`, and `--elastic --all` therefore cannot complete successfully. The legacy [`nntmux:reindex_es`][NntmuxESReindex] delegates to `misc/elasticsearch/*.php` files absent from this tree; use the maintained creation/population commands for supported targets instead.

Non-dropping creation examples:

```bash
php artisan manticore:create-indexes --index=releases --index=predb
php artisan nntmux:create-es-indexes --create-missing
```

Run only the line for your intended engine. For an approved rebuild, inspect `--help`, choose the narrowest targets, pause writers, create/repair the schema, populate, and verify before resuming. Avoid unscoped `--drop` as a routine troubleshooting step.

## Imports and PreDB

| Command | Purpose and important options |
|---|---|
| [`nntmux:import-nzbs --folder=PATH`][ImportNzbs] | Import NZBs; `--filename` is a boolean flag, `--source=TEXT` sets the source. **`--delete` and `--delete-failed` remove input files** |
| [`nntmux:import-nfos --folder=PATH`][ImportNfos] | Import paired NFOs for previously imported NZB releases. **`--delete` / `--delete-failed` remove input files** |
| [`predb:check [LIMIT]`][PredbCheck] | Match releases to PreDB; optional maximum number of releases |
| [`match:prefiles [LIMIT]`][MatchPrefiles] | Match release filenames to PreDB filenames; default `full`, or a number; `--show` displays changes |
| [`irc:scrape`][IrcScraperCommand] | Long-running IRC PRE scraper; `--debug` includes sent/received socket messages |

```bash
php artisan nntmux:import-nzbs --folder=/path/to/nzbs
php artisan nntmux:import-nfos --folder=/path/to/nfos
php artisan predb:check 1000
php artisan match:prefiles 1000 --show
```

The import option is `--folder`, not `--path`. Review [IRC Pre-Channels](IRC-Pre-Channels) for IRC setup and [Configuration](Configuration) for import paths. Avoid publishing raw IRC debug output without reviewing it for private information.

## Database and file maintenance

### Inspect, optimize, or reset processing state

| Command | Purpose and risk |
|---|---|
| [`nntmux:optimize-tables`][NntmuxOptimizeTables] | Check/optimize database tables; repeatable `--table=NAME`. Optimization can be expensive and lock/rebuild tables |
| [`releases:optimize-preflight`][ReleasesOptimizePreflight] | Read-only identifier, volume, storage, and migration-preflight report; `--json` |
| [`releases:normalize-guids`][ReleasesNormalizeGuids] | Resync derived `leftguid`; reports incompatible/duplicate GUIDs without rewriting published GUIDs or NZB paths. Preview with `--dry-run`; `--chunk=1000` |
| [`cbp:optimize-storage`][OptimizeCbpStorage] | Audit collections/binaries/parts by default. **`--execute` changes schema/storage and reconciles data**; `--batch=N` bounds reconciliation batches. Stop processing and verify a backup first |
| [`nntmux:resetpp`][NntmuxResetPostProcessing] | **Broad processing-state reset.** Omit `--category` to reset all, or repeat/comma-separate category names. No dry-run flag |
| [`nntmux:reset-tv-show VIDEO_ID`][NntmuxResetTvShowPostProcessing] | **Reset** one show's release associations/status; `--dry-run` first |

```bash
php artisan releases:optimize-preflight --json
php artisan releases:normalize-guids --dry-run
php artisan cbp:optimize-storage
php artisan nntmux:resetpp --help
```

`resetpp` categories are names: `music`, `console`, `movie`, `game`, `tv`, `adult`, `book`, or `misc`, not numeric category IDs. For example, `--category=tv --category=movie` selects those resets. The implementation restricts general resets to the `local` application environment, with a `misc` exception; do not change a production environment setting merely to bypass that guard. The accepted `adult` branch currently performs no category-specific reset.

### Destructive cleanup

| Command | Scope and safety behavior |
|---|---|
| [`nntmux:delete-releases`][DeleteReleases] | **Deletes selected releases.** Filter by `--group`, `--group-like`, `--poster`, `--poster-like`, `--name`, `--name-like`, `--search`, `--search-like`, `--category`, `--guid`, size/age/parts/completion, or legacy criteria. Use `--dry-run` first; `--force` skips confirmation |
| [`releases:remove-crap`][RemoveCrapReleases] | Preview by default; **`--delete` applies removal**. `--type`, `--time=full`, `--blacklist-id` |
| [`nntmux:remove-bad`][NntmuxRemoveBadReleases] | Updates password/archive statuses and **removes bad releases**; no dry-run option |
| [`nntmux:nzbclean`][CleanNZB] | Select `--notindb`, `--notondisk`, or `--temps`; preview by default. **`--delete` applies file/release deletion**. `--temp-age-hours=24`, `--chunksize=25000` |
| [`nntmux:reset-truncate`][NntmuxResetTruncate] | **Immediate destructive reset:** resets all groups, truncates parts/missed parts/binaries/collections, deletes releases with `nzbstatus=0`. No dry-run or confirmation prompt |
| [`nntmux:resetdb`][NntmuxResetDb] | **Destructive database/content reset:** removes releases, metadata, NZBs, images/previews/samples and resets groups/search data while retaining settings. Local environment only; prompts for confirmation |
| `clean:directories` | **Deletes aged temporary files** using [`config/laravel-directory-cleanup.php`](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/laravel-directory-cleanup.php); supplied by the directory-cleanup package. Current configured age is four hours for extraction directories |

Preview examples:

```bash
php artisan nntmux:delete-releases --group=alt.binaries.example --hours-old=720 --dry-run
php artisan releases:remove-crap
php artisan nntmux:nzbclean --notondisk
php artisan nntmux:nzbclean --temps --temp-age-hours=48
```

Do not substitute a reset command for a targeted repair. There is no universal rollback for deleted NZBs, media artifacts, or truncated article tables.

## Users, roles, and retention

| Command | Purpose and important options |
|---|---|
| [`nntmux:delete-unverified-users`][NntmuxDeleteUnVerifiedUsers] | **Deletes eligible unverified users** according to the model's retention rules; no preview flag |
| [`nntmux:purge-deleted-accounts`][NntmuxPurgeDeletedAccounts] | Dispatches a queued job to **permanently purge accounts soft-deleted at least six months ago**; dispatch success is not job completion |
| [`gdpr:purge-expired-exports`][GdprPurgeExpiredExports] | **Deletes expired export files** while retaining the request audit record |
| [`nntmux:update-expired-roles`][NntmuxUpdateExpiredRoles] | Apply expired-role handling |
| [`nntmux:disable-expired-promotions`][DisableExpiredPromotions] | Disable ended role promotions |
| [`nntmux:disable-expired-registration-periods`][DisableExpiredRegistrationPeriods] | Disable/complete ended registration periods |
| [`nntmux:backfill-user-activity-stats`][BackfillUserActivityStats] | `--type=daily --days=30` or `--type=hourly --hours=24`; **`--force` overwrites existing buckets**. Daily stats come from retained hourly aggregates; hourly stats require raw logs |
| [`role:manage ACTION [USER]`][ManageRoleStacking] | `ACTION`: `list-pending`, `cancel-pending`, `history`, or `activate-pending`; username/ID or `--all`. Cancel/activate actions change role state |

```bash
php artisan role:manage list-pending 123
php artisan role:manage history 123
```

Spatie permission commands are dependency-provided. Use `php artisan list permission` and each command's `--help` for the installed signatures rather than assuming NNTmux-specific user-role arguments.

## Monitoring and diagnostics

| Command | Purpose and important options |
|---|---|
| [`nntmux:yenc-doctor`][YencDoctorCommand] | Diagnose decoder configuration/native RapidYenc availability; `--json` |
| [`redis:monitor`][RedisMonitor] | Redis dashboard; `--connection=default`, `--refresh=30`, `--once` |
| [`captcha:status`][CaptchaStatus] | Inspect CAPTCHA configuration |
| [`nntmux:test-categorization`][TestCategorization] | Test a `--release=NAME` and/or `--poster=NAME`; `--compare`, `--list-categorizers` |
| [`nntmux:check-service-health`][CheckServiceHealth] | Probe enabled endpoints, **create/resolve incidents**, and recalculate uptime; `--days=30` |
| [`nntmux:check-service-uptime`][CheckServiceUptime] | **Recalculate stored uptime** from incident history; `--days=30` |
| [`nntmux:collect-stats`][CollectStats] | Collect and store site statistics |
| [`metrics:collect`][CollectSystemMetrics] | Store CPU/RAM metrics; **`--cleanup` deletes old metrics** |
| [`admin:warm-dashboard`][WarmAdminDashboard] | Rebuild/cache the admin dashboard snapshot |
| [`monitoring:export-metrics`][ExportMonitoringMetrics] | Push application metrics to Pushgateway; `--print` outputs them instead of pushing |
| [`monitoring:install`][InstallMonitoring] | Host prerequisite detection and installer instructions by default. **`--run` executes the installer with sudo**; `--web-server=nginx` or `apache`. **`--sail` writes monitoring configuration and generates/retains a Grafana JWT keypair** |
| [`cloudflare:reload`][CloudflareReload] | Fetch/validate and update the trusted Cloudflare IP manifest; `--dry-run` avoids updating stored ranges |
| [`mail:preview`][MailPreview] | Render mailable examples as local HTML; `--out=PATH`, default `storage/app/mail-previews` |

```bash
php artisan nntmux:yenc-doctor --json
php artisan redis:monitor --once
php artisan cloudflare:reload --dry-run
php artisan monitoring:export-metrics --print
```

Health/uptime commands are not read-only status checks. Monitoring installation changes the host or Sail configuration, and is separate from printing metrics. See the [monitoring deployment guide](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/docker/monitoring/README.md). `cloudflare:view` is not implemented in this revision.

## Installation and updates

| Command | Purpose and risk |
|---|---|
| [`nntmux:deploy-init`][DeployInitialize] | Initialize an **empty** deployment database: migrations/seeds, administrator, search tables, installation marker. Requires a valid supplied `APP_KEY`, configured administrator, and writable storage. Refuses existing tables/views or installation marker and preserves the supplied key |
| [`nntmux:install`][InstallNntmux] | **Destructive fresh installer:** runs `migrate:fresh --seed` and generates a new application key. `--yes` skips confirmation prompts. Never use as a routine upgrade command |
| [`nntmux:all`][UpdateNNTmux] | Orchestrated update: maintenance mode, stop tmux, Git/dependencies/database/frontend/cache work. `--skip-git`, `--skip-composer`, `--skip-npm`, `--skip-db`, `--git-lock-timeout=10`, `--force` |
| [`nntmux:git`][UpdateNNTmuxGit] | Update repository checkout; `--branch=NAME`, `--no-stash`, `--git-lock-timeout=10`, `--force`. Review local changes and branch before use |
| [`nntmux:composer`][UpdateNNTmuxComposer] | Update Composer dependencies; `--no-dev`, `--optimize`, `--prefer-dist` |
| [`nntmux:db`][UpdateNNTmuxDB] | Run migrations; `--check` inspects status. **`--seed` reruns seeders; `--rollback=N` reverses migrations and may discard data** |
| `migrate:status` | Framework migration status |
| `migrate` | Apply framework database migrations; back up and plan maintenance first |

```bash
# Inspect migration state without applying migrations
php artisan nntmux:db --check
php artisan migrate:status
```

A successful `nntmux:all` restores the previous maintenance state and restarts tmux if it was running. On failure it does not restart tmux automatically; inspect the failure and verify the deployment before resuming. `nntmux:deploy-init` is for an empty, preconfigured deployment, not an upgrade or a retry against a partly populated failed initialization. Follow [Ubuntu Installation](Ubuntu-Install-guide) and [Maintenance Mode](Maintenance-mode) for deployment context.

## Queues and framework caches

These commands come from Laravel or installed packages rather than `app/Console/Commands`. The installed command list/help is authoritative:

```bash
php artisan list queue
php artisan list horizon
php artisan list pulse
```

| Commands | Purpose and cautions |
|---|---|
| `queue:work`, `queue:listen` | Run queue processing; use the intended connection/queue options |
| `queue:failed`, `queue:retry ID`, `queue:retry all` | Inspect/retry failed jobs; retries may repeat external side effects |
| `queue:restart` | Ask long-running workers to restart after the current job; a process manager must bring them back |
| `queue:flush`, `queue:clear` | **Destructive:** discard failed-job records or pending jobs respectively; inspect `--help` and select the intended connection/queue |
| `horizon`, `horizon:status`, `horizon:pause`, `horizon:continue`, `horizon:terminate` | Horizon supervisor lifecycle. Termination relies on the process manager for restart |
| `horizon:snapshot` | Store queue metrics |
| `horizon:clear` | **Destructive:** discard queued jobs; inspect queue/connection options first |
| `pulse:check`, `pulse:work`, `pulse:restart` | Pulse sampling/ingestion and worker restart |
| `pulse:clear` | **Destructive:** clear Pulse data |
| `cache:clear`, `cache:forget KEY` | Invalidate all application cache or one key; a full clear can disrupt cache-backed coordination |
| `config:cache`, `config:clear` | Build/remove cached configuration; rebuild after changing environment configuration |
| `route:cache`, `route:clear` | Build/remove route cache; refresh after route changes, including API changes |
| `view:cache`, `view:clear` | Compile/clear Blade views |
| `optimize`, `optimize:clear` | Build/clear framework optimization caches; inspect impact before running on a live site |

See [Laravel Horizon](Laravel-Horizon), [Email Queue](Email-queue), and [Configuration](Configuration). Package versions are pinned in [`composer.lock`](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/composer.lock). Do not confuse Laravel queued jobs with tmux's direct multiprocessing children.

## Metadata utilities

| Command | Purpose and important options |
|---|---|
| [`anime:refresh`][RefreshAnimeData] | Refresh AniList matches for anime releases; `--limit=0`, `--chunk=100`, `--missing-only`, `--retry-failed`, `--force` |
| [`anime:migrate-covers`][MigrateAnimeCovers] | Rename cover files from the legacy naming format; `--dry-run` |
| [`nntmux:populate-anidb`][NntmuxPopulateAniDB] | Legacy command name for AniList population; **`--info` is required by the handler**. The declared `--anilistid` is a boolean flag, so `--anilistid=NUMBER` is not valid syntax and this revision cannot select a numeric ID through that option |
| [`nntmux:populate-steam-apps`][NntmuxPopulateSteamApps] | Refresh the local Steam application catalogue |
| [`steam:lookup TITLE`][SteamLookupGame] | Look up a title on Steam; `--details`, `--json` |
| [`steam:search QUERY`][SteamSearchGames] | Search the local Steam catalogue; `--limit=10` |

```bash
php artisan anime:migrate-covers --dry-run
php artisan steam:search "Example Game" --limit=5
```

## Scheduler

Run Laravel's scheduler in addition to the appropriate tmux/queue workers. For a host installation, adapt this cron entry to the deployment directory and service user:

```cron
* * * * * cd /var/www/nntmux && php artisan schedule:run >> /dev/null 2>&1
```

For a container deployment, use its configured scheduler service instead of adding a duplicate host schedule. Inspect the installed schedule with:

```bash
php artisan schedule:list
```

The source of truth is [`routes/console.php`](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/routes/console.php). Notable current tasks include:

- Every minute: service health, due search-index repairs; monitoring metric export and log indexing when their configuration gates are enabled
- Every five minutes: registration-period expiry and system metrics
- Every fifteen minutes: site statistics and admin dashboard cache warming
- Every thirty minutes: `tmux:health-check --auto-restart`
- Hourly: extraction-directory cleanup, bad-release cleanup, stale cache tags, and old API request/download-log cleanup
- Daily/twice daily: role/promotion expiry, unverified-user cleanup, trusted Cloudflare ranges, and GDPR export retention; additional account-retention jobs are configuration-dependent

Enabling the scheduler therefore enables maintenance and deletion work as well as reporting. Review retention settings before enabling it, and do not infer that an Artisan command completed successfully just because cron ran. The [API v2](NNTmux-API-version-2) page covers client-facing behavior; the scheduler owns related server-side request-log cleanup.

<!-- Implementation links are pinned to the documented source revision. -->

[TmuxStart]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/TmuxStart.php
[TmuxStop]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/TmuxStop.php
[TmuxAttach]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/TmuxAttach.php
[TmuxMonitor]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/TmuxMonitor.php
[TmuxHealthCheck]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/TmuxHealthCheck.php
[UpdateBinaries]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/UpdateBinaries.php
[UpdateBackfill]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/UpdateBackfill.php
[BackfillGroup]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/BackfillGroup.php
[UpdatePerGroup]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/UpdatePerGroup.php
[UpdateGroupHeaders]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/UpdateGroupHeaders.php
[GroupsUpdate]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/GroupsUpdate.php
[GetArticleRange]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/GetArticleRange.php
[PartRepair]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/PartRepair.php
[ProcessReleasesCommand]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ProcessReleasesCommand.php
[FixReleaseNames]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/FixReleaseNames.php
[ReleasesFixNamesGroup]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ReleasesFixNamesGroup.php
[FixNzbSplitNames]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/FixNzbSplitNames.php
[RecategorizeReleases]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/RecategorizeReleases.php
[FindSizeMismatchedReleases]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/FindSizeMismatchedReleases.php
[UpdatePostProcess]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/UpdatePostProcess.php
[ProcessPostProcess]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ProcessPostProcess.php
[PostProcessGuid]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/PostProcessGuid.php
[ProcessAdditionalGuid]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ProcessAdditionalGuid.php
[FetchSamples]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/FetchSamples.php
[AdditionalProcessingDiagnose]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/AdditionalProcessingDiagnose.php
[RetryArchiveInspection]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/RetryArchiveInspection.php
[RequeueFailedBooks]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/RequeueFailedBooks.php
[ReprocessTvRelease]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ReprocessTvRelease.php
[ReprocessUnmatchedTvReleases]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ReprocessUnmatchedTvReleases.php
[ReprocessMissingEpisodes]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ReprocessMissingEpisodes.php
[PostProcessTvPipeline]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/PostProcessTvPipeline.php
[NntmuxResetTvShowPostProcessing]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxResetTvShowPostProcessing.php
[FetchMovieByImdb]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/FetchMovieByImdb.php
[MovieReverifyMatches]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/MovieReverifyMatches.php
[ProcessBinaries]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ProcessBinaries.php
[ProcessBackfill]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ProcessBackfill.php
[ProcessReleasesMulti]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ProcessReleasesMulti.php
[ProcessFixRelNames]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ProcessFixRelNames.php
[ProcessSafe]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ProcessSafe.php
[ProcessUpdatePerGroup]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ProcessUpdatePerGroup.php
[InspectManticore]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/InspectManticore.php
[NntmuxCheckIndex]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxCheckIndex.php
[NntmuxSearchDiag]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxSearchDiag.php
[NntmuxSearchReconcile]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxSearchReconcile.php
[NntmuxSearchRepair]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxSearchRepair.php
[IndexLogs]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/IndexLogs.php
[CreateManticoreIndexes]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/CreateManticoreIndexes.php
[NntmuxCreateESIndexes]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxCreateESIndexes.php
[CreateMediaIndexes]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/CreateMediaIndexes.php
[NntmuxPopulateSearchIndexes]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxPopulateSearchIndexes.php
[NntmuxOffsetPopulate]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxOffsetPopulate.php
[NntmuxOffsetWorker]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxOffsetWorker.php
[UpdateReleasesIndexSchema]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/UpdateReleasesIndexSchema.php
[UpdateReleasesIndexSchemaES]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/UpdateReleasesIndexSchemaES.php
[NntmuxESReindex]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxESReindex.php
[ImportNzbs]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ImportNzbs.php
[ImportNfos]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ImportNfos.php
[PredbCheck]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/PredbCheck.php
[MatchPrefiles]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/MatchPrefiles.php
[IrcScraperCommand]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/IrcScraperCommand.php
[NntmuxOptimizeTables]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxOptimizeTables.php
[ReleasesOptimizePreflight]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ReleasesOptimizePreflight.php
[ReleasesNormalizeGuids]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ReleasesNormalizeGuids.php
[OptimizeCbpStorage]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/OptimizeCbpStorage.php
[NntmuxResetPostProcessing]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxResetPostProcessing.php
[DeleteReleases]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/DeleteReleases.php
[RemoveCrapReleases]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/RemoveCrapReleases.php
[NntmuxRemoveBadReleases]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxRemoveBadReleases.php
[CleanNZB]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/CleanNZB.php
[NntmuxResetTruncate]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxResetTruncate.php
[NntmuxResetDb]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxResetDb.php
[NntmuxDeleteUnVerifiedUsers]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxDeleteUnVerifiedUsers.php
[NntmuxPurgeDeletedAccounts]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxPurgeDeletedAccounts.php
[GdprPurgeExpiredExports]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/GdprPurgeExpiredExports.php
[NntmuxUpdateExpiredRoles]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxUpdateExpiredRoles.php
[DisableExpiredPromotions]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/DisableExpiredPromotions.php
[DisableExpiredRegistrationPeriods]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/DisableExpiredRegistrationPeriods.php
[BackfillUserActivityStats]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/BackfillUserActivityStats.php
[ManageRoleStacking]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ManageRoleStacking.php
[YencDoctorCommand]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/YencDoctorCommand.php
[RedisMonitor]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/RedisMonitor.php
[CaptchaStatus]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/CaptchaStatus.php
[TestCategorization]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/TestCategorization.php
[CheckServiceHealth]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/CheckServiceHealth.php
[CheckServiceUptime]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/CheckServiceUptime.php
[CollectStats]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/CollectStats.php
[CollectSystemMetrics]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/CollectSystemMetrics.php
[WarmAdminDashboard]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/WarmAdminDashboard.php
[ExportMonitoringMetrics]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ExportMonitoringMetrics.php
[InstallMonitoring]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/InstallMonitoring.php
[CloudflareReload]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/CloudflareReload.php
[MailPreview]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/MailPreview.php
[DeployInitialize]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/DeployInitialize.php
[InstallNntmux]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/InstallNntmux.php
[UpdateNNTmux]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/UpdateNNTmux.php
[UpdateNNTmuxGit]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/UpdateNNTmuxGit.php
[UpdateNNTmuxComposer]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/UpdateNNTmuxComposer.php
[UpdateNNTmuxDB]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/UpdateNNTmuxDB.php
[RefreshAnimeData]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/RefreshAnimeData.php
[MigrateAnimeCovers]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/MigrateAnimeCovers.php
[NntmuxPopulateAniDB]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxPopulateAniDB.php
[NntmuxPopulateSteamApps]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxPopulateSteamApps.php
[SteamLookupGame]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/SteamLookupGame.php
[SteamSearchGames]: https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/SteamSearchGames.php
