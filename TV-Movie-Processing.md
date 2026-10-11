# TV & Movie Processing

NNTmux matches release names to local metadata and external providers. TV and movies use different lookup paths; enabling one provider does not make it the first source for both.

This page describes `master` at [b105320](https://github.com/NNTmux/newznab-tmux/tree/b10532027a5f6e9a38e1cb56c004d706f6f94b96). For the full processing flow, books/music, and worker configuration, see [Postprocessing](Postprocessing).

## Configuration

### Processing settings

Use **Admin → Settings → Metadata** (`/admin/settings/metadata`):

| Setting | Purpose | Default |
| --- | --- | --- |
| `tv_lookup` | TV lookup mode | `1` |
| `movie_lookup` (Process Movies) | Movie lookup mode | `1` |
| `max_tv_processed` | TV batch limit | `75` |
| `max_movies_processed` | Movie batch limit | `100` |
| `movie_language` | Movie metadata language | `en` |

Lookup modes are `0` = disabled, `1` = all eligible releases, and `2` = renamed eligible releases only. “All” does not mean that already matched or failed releases are automatically reset.

These values are stored in the typed `metadata_configurations` table. Names such as `lookuptv`, `lookupimdb`, and `maximdbprocessed` belong to older configuration layouts; do not create those keys as a way to configure this version.

For tmux processing, the **TV, Anime and Movie Panes** setting (`post_non_mode`) under `/admin/settings/tmux` must also be enabled. The per-media lookup setting still applies. Configure worker concurrency under `/admin/settings/post-processing` rather than treating API credentials as worker settings.

Sources: [settings catalog](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Support/Configuration/SettingsPageCatalog.php#L20-L34), [metadata defaults](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Support/Configuration/MetadataConfigurationData.php#L12-L52), [lookup modes](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Enums/LookupMode.php#L7-L19), [pane prerequisites](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Support/Configuration/SettingsPageCatalog.php#L213-L225).

### Provider credentials

Use the exact `.env` names below. Values shown are placeholders, not working credentials.

```dotenv
TMDB_APIKEY=your_tmdb_key
TVDB_APIKEY=your_tvdb_key
TVDB_PIN=your_tvdb_pin
TRAKTTV_APIKEY=your_trakt_client_id
OMDB_APIKEY=your_omdb_key
FANARTTV_APIKEY=your_fanart_key
```

| Provider | Laravel configuration | Notes |
| --- | --- | --- |
| TMDB | `tmdb.api_key` | TV and movie metadata |
| TVDB | `tvdb.api_key`, `tvdb.user_pin` | This integration checks for an API key and a non-null PIN; otherwise it operates in local mode |
| TVMaze | No API-key setting in this integration | Public TV lookup client |
| Trakt | `nntmux_api.trakttv_api_key` | Public metadata uses the application client ID; OAuth tokens and a client secret are not required |
| OMDb | `nntmux_api.omdb_api_key` | Movie search and enrichment |
| Fanart.tv | `nntmux_api.fanarttv_api_key` | Artwork enrichment |

`TMDB_API_KEY`, `TVDB_API_KEY`, `TRAKT_CLIENT_ID`, `TRAKT_CLIENT_SECRET`, and `OMDB_API_KEY` are not the names read by these integrations.

Optional IMDb sources use `IMDB_SCRAPER_ENABLED=true` and `IMDBAPI_DEV_ENABLED=true`. IMDb scraping has a WAF backoff controlled by `IMDB_SCRAPER_BLOCK_BACKOFF_MINUTES` (default `60`). These are separate switches: disabling HTML scraping does not itself disable the by-ID imdbapi.dev fallback. Provider availability and successful authentication are separate checks; a populated key is not proof that it works.

If Laravel configuration is cached, rebuild it after changing `.env` using your deployment's normal workflow (`php artisan config:cache`), and restart long-lived processes as needed. Never paste credentials or full configuration dumps into an issue.

Sources: [TMDB configuration](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/tmdb.php#L8-L29), [TVDB configuration](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/tvdb.php#L3-L9), [other provider configuration](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/nntmux_api.php#L3-L19), [source availability checks](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Support/MetadataSources.php#L54-L77), [TVDB local-mode fallback](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/TvProcessing/Providers/TvdbProvider.php#L518-L535), [TVMaze client](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/TvProcessing/Providers/TvMazeProvider.php#L18-L42), [Trakt metadata authentication](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/TraktService.php#L15-L58).

## TV processing

### Matching and provider order

The release's `searchname` is parsed for the series name, season/episode or airdate. NNTmux tries local data first, then external providers in this order:

1. Local database
2. TVDB
3. TVMaze
4. TMDB
5. Trakt

The regular `TvProcessor` and the Laravel reprocessing pipeline both use that provider order. The Laravel pipeline parses first and stops further lookup after a match. Trakt is a metadata fallback here, not a requirement to sync a user's Trakt account.

Show metadata is stored in `videos`, episode metadata in `tv_episodes`, and the release links are `videos_id` and `tv_episodes_id`. Providers reuse locally stored episodes and can fetch missing episode data. A matched full-season release can legitimately have `tv_episodes_id = 0`; it is not necessarily a failed episode lookup.

Sources: [regular provider order](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/TvProcessor.php#L179-L192), [Laravel pipeline construction](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/TvProcessing/TvProcessingPipeline.php#L282-L294), [priority sorting](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/TvProcessing/TvProcessingPipeline.php#L52-L61), [full-season and episode handling](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/TvProcessing/Pipes/TvdbPipe.php#L136-L188).

### Regular processing commands

Run commands from the NNTmux application directory. Choose one processing route; do not start duplicate manual workers over active tmux work without planning for the extra load.

```bash
# TV processing entry point using the configured lookup mode
php artisan update:postprocess tv

# Multiprocess TV dispatch
php artisan multiprocessing:postprocess tv

# Process only the GUID bucket beginning with a
php artisan postprocess:guid tv a

# Explicit Laravel pipeline for that GUID bucket
php artisan postprocess:tv-pipeline a --mode=laravel
```

`update:postprocess tv` delegates to multiprocessing when no bucket is supplied. Use a GUID-bucket command for a single bucket worker.

A GUID bucket is one lowercase character `a`–`f` or `0`–`9`, not a full release GUID. `postprocess:tv-pipeline` requires that bucket and accepts `--mode=pipeline` (default), `--mode=parallel`, or `--mode=laravel`. The first two select `TvProcessor`; `laravel` selects `TvProcessingPipeline`. Omit the optional positional `renamed` argument to use the configured lookup mode; the underlying TV processors interpret numeric modes `0`, `1`, and `2`.

Sources: [entry-point command](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/UpdatePostProcess.php#L20-L85), [TV dispatch behavior](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/PostProcessService.php#L209-L225), [multiprocess command](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ProcessPostProcess.php#L17-L68), [GUID command](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/PostProcessGuid.php#L25-L75), [pipeline modes](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/PostProcessTvPipeline.php#L19-L60).

### Targeted reprocessing

These commands write metadata or release associations unless `--dry-run` is specified. Start with a small preview or a single release.

| Command | Arguments/options | Selection and effect |
| --- | --- | --- |
| `tv:reprocess GUID` | `--reset`, `--debug` | One full release GUID; `--reset` clears its show/episode association before lookup |
| `tv:reprocess-unmatched` | `--limit=0`, `--dry-run`, `--debug`, `--sleep=0` | TV-category releases with `videos_id = 0` |
| `tv:reprocess-missing-episodes` | `--limit=0`, `--video-id=ID`, `--dry-run`, `--debug`, `--sleep=0` | TV-category releases with `videos_id > 0` and `tv_episodes_id = 0` |
| `nntmux:reset-tv-show VIDEO_ID` | `--dry-run` | Clears `videos_id` and `tv_episodes_id` for TV releases linked to that local show, then updates their search entries |

For the batch reprocessing commands, `--limit=0` means unlimited and `--sleep` is milliseconds between releases. The single-release GUID and reset-show video ID are positional arguments, not `--guid` or `--videos_id` options.

```bash
# Preview a bounded unmatched batch, then process it
php artisan tv:reprocess-unmatched --dry-run --limit=100
php artisan tv:reprocess-unmatched --limit=100 --sleep=250

# Preview missing episodes for one local show, then process
php artisan tv:reprocess-missing-episodes --video-id=12345 --dry-run --limit=100
php artisan tv:reprocess-missing-episodes --video-id=12345 --limit=100 --sleep=250

# Inspect parsed information while reprocessing one release
php artisan tv:reprocess REPLACE_WITH_FULL_GUID --debug
```

`--debug` is diagnostic output, not a dry run. Review the final association in the command output. Missing-episode batches can include full-season releases; those may correctly remain without an individual episode ID.

If a complete association reset is intentional:

```bash
php artisan nntmux:reset-tv-show 12345 --dry-run
# After reviewing the count and taking an appropriate backup:
php artisan nntmux:reset-tv-show 12345
php artisan update:postprocess tv
```

Resetting a show only clears release associations. It does not delete the `videos` row, clear the episode database, or guarantee fresh external metadata; local matching may select the same show again.

Sources: [single-release reprocessing](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ReprocessTvRelease.php#L19-L82), [unmatched selection](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ReprocessUnmatchedTvReleases.php#L20-L57), [missing-episode selection](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ReprocessMissingEpisodes.php#L24-L70), [reset-show implementation](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxResetTvShowPostProcessing.php#L21-L83).

## Movie processing

### Identification and enrichment are different steps

To identify a release's IMDb ID, `MovieService` tries:

1. Local movie database
2. IMDb title search, when scraping is enabled
3. OMDb
4. Trakt
5. TMDB

Once an IMDb ID is known, `updateMovieInfo()` fetches data from TMDB, IMDb, Trakt, and OMDb and combines the available fields. Artwork has its own fallback order: Fanart.tv, TMDB, IMDb, OMDb, then iTunes. Consequently, “TMDB first for every movie lookup” is not an accurate description.

For IMDb metadata by ID, the scraper can fall back to imdbapi.dev when enabled. That fallback is not an extra title-search stage in the list above.

Sources: [movie identification order](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/MovieService.php#L1079-L1097), [metadata/artwork enrichment](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/MovieService.php#L331-L458), [IMDb by-ID fallback](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/ImdbScraper.php#L123-L189).

### Movie commands

```bash
# Single-process movie batch; note plural movies here
php artisan update:postprocess movies

# Multiprocess movie dispatch
php artisan multiprocessing:postprocess mov

# One GUID bucket; note singular movie here
php artisan postprocess:guid movie a

# Fetch/update local metadata for a known IMDb ID
php artisan nntmux:fetch-movie tt1234567
```

`nntmux:fetch-movie` accepts an IMDb ID with or without `tt` as a positional argument. It clears selected per-movie caches and updates the local movie metadata; it does not take a release GUID or rematch every failed release. It has no `--dry-run` option.

Sources: [command type mappings](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/UpdatePostProcess.php#L20-L85), [fetch-movie behavior](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/FetchMovieByImdb.php#L18-L59).

### Check suspicious existing movie matches

```bash
# Preview comparisons against local movie metadata
php artisan movie:reverify-matches --dry-run --limit=100

# After reviewing the results, reset associations judged mismatched
php artisan movie:reverify-matches --limit=100
php artisan update:postprocess movies
```

The command compares the release's parsed title/year with its local movie metadata. Without `--dry-run`, it sets `imdbid` and `movieinfo_id` to `NULL` for detected mismatches and synchronizes the search index. Unparseable names are skipped. A missing local movie row is not flagged as a mismatch, so zero mismatches is not proof of complete metadata coverage. This is not a refresh of every external provider or a requeue of all failed movie lookups.

Sources: [reverify command](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/MovieReverifyMatches.php#L15-L86), [local verification](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/MovieService.php#L1513-L1543).

## Troubleshooting safely

1. Check the metadata lookup mode and, for tmux, the relevant pane setting. Confirm the release has the expected category and a readable `searchname`.
2. Review provider-availability messages and API errors in your configured Laravel logs. Missing credentials, authentication failures, no match, and rate limits are different failures.
3. Inspect one release before resetting a whole category. Use the targeted commands above; an ordinary processing batch does not necessarily select already attempted failures.
4. Reduce batch size/concurrency if provider errors or throttling appear. Do not assume a universal request limit or repeatedly clear cooldown caches. The Trakt client already implements throttling and 429 handling, and IMDb scraping maintains a WAF backoff.
5. Recheck associations and search results after the operation. A command completing does not prove every release matched.

### Read-only inspection

Replace the example GUID or video ID before running these queries against your database:

```sql
SELECT id, guid, searchname, categories_id, isrenamed,
       videos_id, tv_episodes_id, imdbid, movieinfo_id
FROM releases
WHERE guid = 'REPLACE_WITH_FULL_GUID';

SELECT id, title, tmdb, tvdb, tvmaze, trakt
FROM videos
WHERE title LIKE '%Show Name%';

SELECT series AS season, COUNT(*) AS episodes
FROM tv_episodes
WHERE videos_id = 12345
GROUP BY series
ORDER BY series;
```

For movies, `imdbid IS NULL` and the legacy values `'0'`, `'0000000'`, and `'00000000'` mean pending lookup. An empty string means lookup was attempted and failed, so it is not selected by ordinary movie processing. Do not count all of these as the same backlog state.

For TV, `videos_id = 0` means no show association; negative `tv_episodes_id` values are also used as provider-stage markers in the regular processor. `videos_id > 0` with `tv_episodes_id = 0` can mean an episode needs another lookup or a valid full-season match. Use a targeted preview to understand the affected rows.

Avoid blanket SQL updates or deleting cached show/episode data as a first troubleshooting step. `nntmux:resetpp` has no dry-run option and its TV/movie reset paths are restricted to the local application environment; do not change `APP_ENV` to bypass that restriction on a production installation.

Sources: [movie pending/failed states](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Extensions/helper/helpers.php#L237-L265), [movie batch eligibility](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/MovieService.php#L1043-L1069), [TV stage selection](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/TvProcessor.php#L184-L232), [broad-reset restrictions](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxResetPostProcessing.php#L33-L63), [Trakt request handling](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/TraktService.php#L61-L162).
