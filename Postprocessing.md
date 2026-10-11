# Postprocessing

Verified against [`master` at `b10532027a5f6e9a38e1cb56c004d706f6f94b96`](https://github.com/NNTmux/newznab-tmux/commit/b10532027a5f6e9a38e1cb56c004d706f6f94b96), 11 October 2026. This page describes merged code at that revision.

Postprocessing enriches releases with file lists, NFOs, password status, previews, media information and metadata. Tmux launches bounded Artisan subprocesses for this work. Laravel queue workers/Horizon serve other queued jobs; restarting Horizon or retrying failed Laravel jobs does not drain the additional-processing backlog. See [Laravel Horizon](Laravel-Horizon), [TV & Movie Processing](TV-Movie-Processing), and [Console Commands](Console-Commands).

## Choose the right command

Run commands from the application root as the normal application/processing user. The type names differ between command families:

| Work | Multiprocessing | Direct batch command | One GUID bucket |
|---|---|---|---|
| Additional archives/media | `multiprocessing:postprocess add` | `update:postprocess additional` | `postprocess:guid additional a` |
| NFO | `multiprocessing:postprocess nfo` | `update:postprocess nfo` | `postprocess:guid nfo a` |
| Movies | `multiprocessing:postprocess mov` | `update:postprocess movies` | `postprocess:guid movie a` |
| TV | `multiprocessing:postprocess tv` | `update:postprocess tv` | `postprocess:tv-pipeline a` |
| Anime | `multiprocessing:postprocess ani` | `update:postprocess anime` | `postprocess:guid anime a` |
| Books | `multiprocessing:postprocess boo` | `update:postprocess book` | `postprocess:guid books a` |
| Music | `multiprocessing:postprocess mus` | `update:postprocess music` | `postprocess:guid music a` |
| Console games | `multiprocessing:postprocess con` | `update:postprocess console` | `postprocess:guid console a` |
| PC games | `multiprocessing:postprocess gam` | `update:postprocess games` | `postprocess:guid games a` |
| Books/music/console/games together | `multiprocessing:postprocess ama` | `update:postprocess amazon` | Use the individual types above |

Prefix these commands with `php artisan`. The historical names `ama` and `amazon` select a group of processors; they do not mean every lookup uses Amazon. `update:postprocess all` runs all processing types. Most direct batch commands run their processor in the calling process, but `update:postprocess tv` (and the TV stage of `all`) dispatches multiprocessing when no GUID bucket is supplied. Calling `multiprocessing:postprocess`, `update:postprocess` or `postprocess:guid` without its required arguments is not a valid example.

A bucket is one lowercase hexadecimal character (`0`–`9`, `a`–`f`), not a full GUID. To run additional processing for one release, use the positional full GUID or `--id`:

```bash
php artisan releases:additional FULL_RELEASE_GUID --profile
php artisan releases:additional --id=12345 --profile
```

These commands perform real downloads and database/file updates. They can rename releases, discover passworded content, and delete broken releases. They are not diagnostics or dry runs. The single-release path bypasses the normal candidate/claim selection; avoid processing the same release concurrently with tmux workers.

Sources: [command aliases](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ProcessPostProcess.php), [direct batches](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/UpdatePostProcess.php), [bucket worker](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/PostProcessGuid.php), [single-release command](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ProcessAdditionalGuid.php).

## Configuration and tmux controls

Processing settings live in typed database configuration, exposed through the admin pages. They are not all `.env` variables, and legacy instructions to edit rows such as `postthreads` in a generic `settings` table are outdated.

- `/admin/settings/post-processing`: thread counts, batch sizes, timeouts, file/media processing flags and size limits
- `/admin/settings/metadata`: per-media lookup modes and batch limits
- `/admin/settings/tmux`: enabled panes, timers and layout

On the tmux page, `post_mode` is `0` disabled, `1` additional, `2` NFO, or `3` both. With both enabled, the additional and NFO commands run in the same pane's batch. The “TV, Anime and Movie Panes” setting (`post_non_mode`, also shown on the Post Processing page) and “Book, Music, Console and Game Panes” setting (`post_amazon_mode`) control those pane groups. Each metadata processor must also be enabled in its lookup settings.

Important Post Processing fields and fresh-install defaults:

| Field | Default | Use |
|---|---:|---|
| `post_threads` | 1 | Additional-processing concurrency |
| `nfo_threads` | 1 | NFO concurrency; account for parallel NNTP connections |
| `post_threads_non` | 1 | TV/anime/movie worker concurrency |
| `post_threads_amazon` | 1 | Books/music/console/games worker concurrency |
| `max_additional_processed` | 25 | Releases claimed per additional batch |
| `max_parts_processed` | 3 | Initial archive articles selected per candidate |
| `segments_to_download` | 2 | Articles selected for an ordinary posted sample |
| `timeout_seconds` | 60 | Archive-command timeout wrapper, when `TIMEOUT_PATH` is configured |
| `release_timeout_seconds` | 120 | Per-release elapsed-time checks between processing stages |
| `max_timeout_count` | 3 | Cumulative release-timeout count at which the release is deleted |
| `process_jpg` | Disabled | Posted/extracted sample pictures |
| `process_thumbnails` | Disabled | Video-derived thumbnail previews and new media-source fallbacks |
| `process_videos` | Disabled | Video sample clips |
| `save_audio_preview` | Disabled | Audio sample previews |
| `lookup_nfo` | Enabled | NFO processing |
| `min_size_to_post_process` | 1 MiB | Exclusive lower bound; 0 disables it |
| `max_size_to_post_process` | 100 GiB | Exclusive upper bound; 0 disables it |

Existing installations retain migrated/custom values. `inner_file_blacklist` defaults to `/setup.exe|password.url/i`; a matching inner filename can classify a release as passworded/suspicious. `extract_using_rar_info` is the current database extraction control used by additional processing.

Use the admin UI to change these values. Restart active processing workers after post-processing changes; layout changes require a tmux restart. The tmux monitor reloads its own configuration on the next cycle. For `.env` changes, refresh Laravel's configuration cache and restart affected long-lived processes using your deployment's service manager.

Sources: [admin route domains](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/routes/web.php#L290-L292), [settings fields and restart guidance](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Support/Configuration/SettingsPageCatalog.php), [defaults](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Support/Configuration/PostProcessingConfigurationData.php), [tmux launch logic](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/Tmux/TmuxTaskRunner.php#L585-L780).

## Additional-processing selection and worker lifecycle

A normal additional-processing candidate must have:

- `passwordstatus = -1`, `haspreview = -1`, and `nzbstatus = 1`
- A category with `disablepreview = 0`
- Size within the configured exclusive bounds
- No future `archive_retry_at` delay
- No active claim, or a claim old enough to be recovered

Workers use the same candidate predicate as the dispatcher, so merely counting `passwordstatus = -1` is not a useful backlog measurement. Work is split by the first GUID character. Hot buckets may have multiple workers; `post_threads` still caps concurrency in that invocation.

Claim fields are `additional_pp_claimed_at` and `additional_pp_claim_token`. MySQL/MariaDB workers claim bounded batches using release-row locks with `SKIP LOCKED`. Claims normally clear after each release. Stale claims become eligible after `max(300, 2 × release_timeout_seconds)` seconds. This recovery does not prove the original worker has stopped: oversized/slow batches can outlive the claim TTL and allow work to be reclaimed. Check the diagnostic warning before raising concurrency or batch size.

Additional workers stream output even when `STREAM_FORK_OUTPUT=false`. For other processors, set `STREAM_FORK_OUTPUT=true` for live child output; otherwise output can remain buffered until a batch finishes.

The multiprocessing additional runner normally lets each worker process at most four claim batches, excluding already-claimed IDs from later batches in that worker. The bucket command exposes this explicitly:

```bash
php artisan postprocess:guid additional a --worker --max-batches=4 --profile
```

`NN_MULTIPROCESSING_MAX_CHILD_TIME` defaults to 1800 seconds. `NN_CONCURRENCY_TIMEOUT`, when set, overrides the subprocess-pool timeout. The bucket worker's own between-batch deadline is based on `NN_MULTIPROCESSING_MAX_CHILD_TIME` minus 30 seconds. These controls are distinct from per-release and external-tool timeouts.

Workers isolate temporary directories beneath `TEMP_UNRAR_PATH` (default `storage/tmp/unrar/`). The runner preflights bucket directories and prunes stale worker directories; it does not make an unwritable path usable. Run as the intended processing user and keep enough space for temporary files.

Sources: [selection and claims](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/AdditionalProcessing/AdditionalCandidateQuery.php), [worker allocation](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/Runners/PostProcessRunner.php#L219-L354), [subprocess lifecycle](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/Runners/BaseRunner.php), [bucket limits](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/PostProcessGuid.php#L89-L117).

## Archive and password inspection

RAR and ZIP processing can list files and extract downloaded content. The code samples selected articles; it does not download, repair or verify every byte of a release. Missing articles, unsupported archive structures and insufficient downloaded data can all prevent a useful file list.

For unclassified files with obfuscated names, the planner tries the first article of up to `NN_ARCHIVE_PROBE_FILES=3` files, largest first, stopping at the first archive signature. Each entry must represent one NZB file. Setting the cap to 0 disables multi-file probing, but the existing lone-file probe remains. A lone-file probe containing only PAR2 data can cause that release to be deleted; seeing a PAR2 file in a multi-file release does not by itself trigger that deletion.

7z is **listing-only** at this revision. Named `.7z`/`.7z.001` sets can use the highest matching volume's final article to recover the end header, checked against its CRC. Obfuscated probes use their own file's tail. No 7z extractor is registered, and reconstructed 7z listings are not fed into NFO/image extraction. Incomplete or unsupported headers may still be unreadable. There is no active `SEVENZIP_PATH` configuration or external 7z-listing fallback in this pinned revision.

Password checks use `CHECK_PASSWORDED_RARS=true` together with a nonempty `UNRAR_PATH`. File-list encryption flags and the inner-file blacklist also affect classification. A missing file list must not be interpreted as proof that an archive is unencrypted, and successful partial inspection is not full archive verification.

Relevant executable/storage variables:

```env
UNRAR_PATH=/usr/bin/unrar
UNZIP_PATH=/usr/bin/unzip
FFMPEG_PATH=/usr/bin/ffmpeg
FFPROBE_PATH=/usr/bin/ffprobe
MEDIAINFO_PATH=/usr/bin/mediainfo
TIMEOUT_PATH=/usr/bin/timeout
CHECK_PASSWORDED_RARS=false
FETCH_LAST_FILE=true
# Defaults when omitted: storage/tmp/unrar/, storage/nzb, storage/covers
# TEMP_UNRAR_PATH=/your/writable/temp/path/
# PATH_TO_NZBS=/your/nzb/path
# COVERS_PATH=/your/covers/path
```

These paths configure the application; they do not install binaries. Thumbnail/video/audio-preview flags are disabled if `FFMPEG_PATH` is empty. MediaInfo processing follows the configured MediaInfo path. Verify the binaries are executable by the processing user.

Sources: [planner/probes](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/AdditionalProcessing/AdditionalWorkPlanner.php), [archive service](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/AdditionalProcessing/ArchiveExtractionService.php), [processing and deletion branches](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/AdditionalProcessing/ReleaseProcessor.php), [effective configuration](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/AdditionalProcessing/Config/ProcessingConfiguration.php).

## Previews, PAR2 mapping and image selection

The current pipeline can recover obfuscated source names before downloads, then use extra sources when regular downloads did not produce a thumbnail:

1. Read a small PAR2 index to recover real filenames hidden by obfuscation, then re-plan samples, archives, images and main videos
2. Map files only where size matching is unique in both directions, or verify ambiguous candidates using their first 16 KiB hash or matching yEnc name/size
3. Try a sample stored uncompressed inside a downloaded RAR/ZIP volume
4. Try the beginning of a separately posted main video, then a stored main video inside an archive
5. If explicitly enabled, try middle chunks for containers that support resuming there

PAR2 is used here for identification, not parity repair. Equal-size volumes may remain unmapped when verification is exhausted. Archive slicing applies to unencrypted, stored/uncompressed video entries from the archive itself, not arbitrary compressed or nested media. Main-video fallback is for thumbnail generation; it does not create a video sample clip from a feature's opening.

Thumbnails compare candidate frames and reject those with insufficient brightness variation (blank/flat frames). Normal-brightness frames rank ahead of very dark or bright frames; a detailed dark/bright frame can still be selected when no preferred candidate is available. Frame positions are estimated from the downloaded portion, with a retry from the beginning when the first selection produces no usable frame. Posted image selection prioritizes screenshots/contact sheets, then front covers/posters, then ordinary images, with disc labels/backs/proofs/banners last. Up to three candidates are tried. JPEG, PNG and WebP images must pass completeness and minimum-size checks; images smaller than 150 pixels on either edge are rejected. Missing previews can therefore mean the available content was unusable, not a stopped worker.

The following `.env` variables are supported; values shown are defaults:

| Variable | Default | Purpose |
|---|---:|---|
| `NN_PAR2_MEDIA_MAPPING` | `true` | Recover names from PAR2 indexes |
| `NN_PAR2_INDEX_MAX_SEGMENTS` | `2` | Articles per PAR2 index candidate |
| `NN_PAR2_VERIFY_FILES` | `2` | Maximum ambiguous-file verification attempts |
| `NN_MEDIA_ARCHIVE_SLICING` | `true` | Reuse stored video bytes from archive volumes |
| `NN_MEDIA_MAIN_VIDEO_FALLBACK` | `true` | Main-video thumbnail fallback |
| `NN_MEDIA_MID_SOURCES` | `false` | Optional middle-chunk fallback |
| `NN_MEDIA_MAX_BYTES` | `16777216` | Shared extra preview-source/PAR2 byte budget per release (16 MiB) |
| `NN_MEDIA_SAMPLE_MAX_BYTES` | `8388608` | Video head target, 8 MiB |
| `NN_MEDIA_MID_BYTES` | `3145728` | Middle chunk target, 3 MiB |
| `NN_MEDIA_MAIN_VIDEO_MIN_BYTES` | `104857600` | Main-video threshold, 100 MiB |
| `NN_MEDIA_IMAGE_MAX_BYTES` | `8388608` | Posted-size selection limit/article estimate for images, 8 MiB |
| `NN_MEDIA_STAGE_MAX_SECONDS` | `30` | Extra media-source stage time budget |
| `NN_MEDIA_FFMPEG_TIMEOUT` | `30` | Per-FFmpeg/FFprobe call timeout |
| `NN_THUMBNAIL_FRAME_ATTEMPTS` | `4` | Candidate frames, clamped to 1–10 |
| `NN_THUMBNAIL_MIN_STDDEV` | `12` | Minimum brightness variation |
| `NN_THUMBNAIL_MIN_LUMA` | `24` | Lower end of the preferred mean-brightness range |
| `NN_THUMBNAIL_MAX_LUMA` | `232` | Upper end of the preferred mean-brightness range |

These budgets govern the new preview-source work, not the total NNTP traffic for archive/NFO/sample processing. Byte checks use article-size estimates before a download and charge the received data afterward; an article may exceed the remaining estimate. Time limits are checked between operations, with separate external-tool timeouts. They are not strict whole-release transfer or wall-clock guarantees. `process_thumbnails` must be enabled for the extra media-source stage. Start with defaults and compare real artifact yield and bytes downloaded before increasing limits.

Sources: [environment defaults](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/nntmux.php#L19-L57), [PAR2 resolver](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/AdditionalProcessing/Media/MediaSourceResolver.php), [file mapping](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/AdditionalProcessing/Media/Par2FileMapper.php), [media-source ordering](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/AdditionalProcessing/Media/MediaSourceStage.php), [frame selection](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/AdditionalProcessing/Media/ThumbnailFrameSelector.php), [frame scoring](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/AdditionalProcessing/Media/FrameQualityScorer.php), [image validation](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/AdditionalProcessing/Media/ImageInspector.php), [article budget checks](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/AdditionalProcessing/Media/MediaArticleFetcher.php).

## Retry an unreadable archive

When an archive was detected but no file list was stored, no password was detected, and no thumbnail was produced, finalization can queue one delayed retry. It keeps password status unknown and sets `haspreview = -1` and `archive_retry_at` to the due time. `NN_ARCHIVE_RETRY_DELAY` defaults to `86400` seconds (one day). A second failure is left processed-but-unknown instead of entering an endless automatic loop.

For older eligible failures, first inspect a bounded dry run:

```bash
php artisan releases:retry-archive-inspection --dry-run --limit=100
```

After checking the scope, this queues up to 100 eligible releases for an immediate further pass:

```bash
php artisan releases:retry-archive-inspection --limit=100
```

The command only selects `passwordstatus = -1`, `haspreview = 0`, `nzbstatus = 1`, and `archive_retry_at IS NULL`. It sets `archive_retry_at` to now and `haspreview` to -1. It does not process the releases immediately; ordinary additional workers still apply category, size and claim filters. The retry timestamp is retained, so the same command will not repeatedly enqueue exhausted retries. `--limit=0` means unlimited.

To deliberately reset and reprocess one release, stop overlapping processing first, then use:

```bash
php artisan releases:additional FULL_RELEASE_GUID --reset --profile
```

`--reset` changes password/preview/NFO/JPG/video flags and clears `archive_retry_at`. It does not reset `pp_timeout_count`. Repeated resets can re-expose timeout-prone releases to deletion, so this is a targeted recovery action, not a routine scheduling recipe.

For a bounded sample-picture backfill, preview the exact category selection first:

```bash
php artisan releases:fetch-samples --category=2040 --limit=20 --dry-run
```

Removing `--dry-run` invokes `releases:additional --reset` on each selected release. This is a full additional-processing rerun, not an image-only operation. It selects exact category IDs with `jpgstatus = 0`; `--limit=0` means all matches. Use your own category IDs and review the broader reset/deletion effects before running it.

Sources: [finalization and timeout handling](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/AdditionalProcessing/ReleaseFileManager.php#L220-L344), [archive retry command](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/RetryArchiveInspection.php), [single-release reset](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/ProcessAdditionalGuid.php#L15-L112), [sample backfill](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/FetchSamples.php).

## Books, audiobooks and music

Metadata settings use `book_lookup` and `music_lookup` (`0` disabled, `1` all, `2` renamed releases only), with `max_books_processed` and `max_music_processed` batch limits. Fresh defaults are 300 books, 150 music releases and `amazon_sleep_milliseconds=1000` for provider pacing. Tmux also needs the metadata pane group enabled.

Books and audiobooks first try a local exact ISBN match, then local title matching. External fallback order is ISBNdb (when `ISBNDB_API_KEY` is set), Google Books (`GOOGLE_BOOKS_API_KEY` is optional), Open Library, then iTunes. Audiobooks in the music audiobook category are handled by the book service.

Book outcomes distinguish no match from temporary failure:

- Positive `bookinfo_id`: matched metadata
- `bookinfo_id = -2`: a parsed lookup found no match, or the title could not be parsed; external no-match results are negatively cached for one day
- `bookinfo_id IS NULL` with `book_lookup_retry_at`: temporary/provider failure; retry delays are at least 5 minutes, 15 minutes, 1 hour and 6 hours, respecting a longer provider retry delay
- `bookinfo_id = -3`: five temporary failures exhausted the retry budget

Normal selection respects the retry time and attempts, and also includes eligible name-normalization work. To recover failed books, first preview a bounded selection:

```bash
php artisan books:requeue-failed --dry-run --limit=100
```

After review, remove `--dry-run` to reset selected `-2`/`-3` rows to pending and clear their attempts/retry timestamp, then let tmux process them or run `php artisan update:postprocess book`. The command can also normalize readable names hidden in obfuscated subjects. `--limit` bounds rows inspected, not the number ultimately requeued. `--only-obfuscated` restricts changes to normalizable subjects; `--normalize-obfuscated-all` expands name-normalization scope beyond failed rows. Review a dry run before using that broader option. Requeueing does not clear the one-day negative cache.

Music matching tries local metadata, then iTunes album lookup with a track-lookup fallback. Ordinary music work selects `musicinfo_id IS NULL`; unsuccessful lookup or parsing can store `-2`. Music does not have the book processor's five-attempt delayed-retry mechanism. Do not apply book-specific SQL or retry assumptions to music.

Ordinary book/music/movie/TV invocations of the broad `nntmux:resetpp` command are restricted to `APP_ENV=local` (the command has a separate legacy `misc` exception). Do not change a production environment to `local` to bypass that safeguard; use the narrower supported recovery commands for the affected media type.

Sources: [metadata defaults](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Support/Configuration/MetadataConfigurationData.php), [book lookups/outcomes](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/BookService.php#L491-L573), [book provider fallbacks](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/BookService.php#L812-L956), [book retry selection](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/BookProcessingCandidateQuery.php), [requeue command](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/RequeueFailedBooks.php), [music processing](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/MusicService.php#L475-L553), [reset safeguard](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxResetPostProcessing.php#L58-L63).

## Diagnose before changing limits

These commands inspect state without running additional processing:

```bash
php artisan tmux:health-check
php artisan nntmux:additional-diagnose
php artisan nntmux:additional-diagnose --json
php artisan migrate:status
```

`nntmux:additional-diagnose` reports eligible backlog/available work, active and stale claims, concurrency × batch-size capacity, claim TTL, the required claim-queue index and temporary-path writability. It warns about missing indexes, stale claims, claim TTL shorter than estimated batch lifetime, unwritable temp paths and oversized capacity. It returns success even when warnings are present, so read `warnings` in JSON rather than treating exit code 0 as a clean bill of health. Some diagnostic keys still use legacy labels (`postthreads`, `maxaddprocessed`); change the corresponding typed admin fields, not old settings rows.

For an authorized targeted run, `releases:additional ... --profile` reports outcome, artifact creation, files added, stage durations, download/cache/byte metrics and persistence/search metrics. `postprocess:guid additional a --worker --profile` emits one JSON performance record per claimed batch.

Interpret outcomes carefully:

- `completed`: processing created useful artifacts
- `no-useful-artifacts`: work completed without a new useful artifact; this is still a successful command outcome
- `passworded`: password protection was classified; also a successful command outcome
- `group-unavailable`, `temporary-workspace-unavailable`, `timed-out`, `not-found`, `failed`: investigate the reason and logs
- `deleted-broken-nzb`, `deleted-par2-only`, `deleted-after-timeout`: the processor deleted the release

A release timeout increments `pp_timeout_count`. Below `max_timeout_count`, the release is marked processed and skipped by ordinary candidate selection; at the threshold it is deleted. It does not automatically retry three times just because the default threshold is 3.

Check `storage/logs/` for “Additional postprocessing run finished” summaries and per-release errors. A high processed count with low artifact yield is different from a stalled queue. Diagnose missing articles, unsupported inputs, disabled thumbnail flags, missing binaries, size/category gates and writable paths before increasing threads or retrying a large backlog.

Sources: [diagnostic report/warnings](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/AdditionalProcessing/AdditionalProcessingDiagnostics.php), [diagnostic command exit behavior](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/AdditionalProcessingDiagnose.php), [structured outcomes](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/AdditionalProcessing/Enums/ProcessingOutcome.php), [batch logging](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Services/AdditionalProcessing/AdditionalProcessingOrchestrator.php).
